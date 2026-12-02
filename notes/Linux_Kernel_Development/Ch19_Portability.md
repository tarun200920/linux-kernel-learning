# Chapter 19 [Portability]

## **Summary**

- Portability = how easily code moves from one architecture to another.
- Linux is highly portable, but not by accident: it needs constant discipline in how code is written.
- This chapter covers writing portable core kernel code and portable drivers.

### Portable Operating Systems

- **Q: What are the two opposite design philosophies?**
	- A trade-off between portability and raw optimization.
	- **Highly portable (Minix, NetBSD):** Minimal assembly, abstract interfaces, little machine specific code. New ports can need only a few hundred unique lines.
	  Cost: cannot hand tune for architecture specific features.
	- **Highly optimized (MS DOS, Windows 95):** Written around one architecture, heavy assembly. Porting means rewriting the kernel.
	  Cost: unmaintainable elsewhere.

- **Q: Where does Linux sit?**
	- In the middle, deliberately.
	- Portable _and_ optimized: generic interfaces plus per architecture implementations under `arch/`.
	- **Analogy:** A car with a standard dashboard (same pedals and steering everywhere) but a different engine bolted in per model. Drivers do not care which engine is underneath.

### History of Portability in Linux

- Started i386 only. Portability was added later by rewriting code properly rather than patching it.
- Growth timeline:
	- 1.2 added Alpha, MIPS, SPARC.
	- 2.0 added 68k, PowerPC.
	- 2.2 added ARM, S/390, UltraSPARC.
	- 2.4 reached 15 architectures.
	- 2.6 reached 21.
- Key point: 21 _architectures_, but far more actual machines, since ARM and PowerPC each cover many chips and boards.

- **Q: Why rewrite instead of patch when adding portability?**
	- Kernel culture: if it is worth doing, it is done right.
	- More work upfront, but a cleaner base makes every future port easier.


### Word Size and Data Types

- A **word** is how much data a machine processes at one time (the native chunk size).
- **Analogy:** The shovel size. A 64 bit CPU lifts 8 bytes per scoop, a 32 bit CPU lifts 4.
- "64 bit chip" refers to its word size (8 bytes).

- **Q: What is sized to the word size on a given machine?**
	- Almost all the core plumbing.
		- General purpose registers (GPRs) = word size.
		- Pointers = word size.
		- C `long` = word size (always, by design in Linux).
		- Memory bus is at least as wide as a word; virtual address space usually equals word size (physical can be smaller).

- **Q: Where does int fit in?**
	- `int` can be smaller than the word size.
		- Example: Alpha has 64 bit registers, pointers and `long`, but `int` stays 32 bits.

- **Q: How does the kernel expose the word size in code?**
	- Each architecture defines `BITS_PER_LONG` in `<asm/types.h>` as the length of C `long`.

- Word size summary of Table 19.1 (book era, 21 architectures):

	| Group | Architectures |
	| --- | --- |
	| 32 bit only | arm, avr, blackfin, cris, frv, h8300, m32r, m68k, m68knommu, sh, xtensa |
	| 64 bit only | alpha, ia64 |
	| 32 and 64 bit | mips, parisc, powerpc, s390, sparc, um, x86 |


- **Q: Why were separate 32 and 64 bit trees merged?**
	- They were duplicated effort.
	- Early 2.6 had split trees like `i386` and `x86-64`, `mips` and `mips64`, `ppc` and `ppc64`.
	- These were unified into single directories under `arch/` supporting both widths from one codebase.

- **Q: Why is C's vague type sizing both good and bad?**
	- Flexibility versus uncertainty.
	- **Pro:** Types adapt to the machine's natural width, so `long` is always the fastest native size.
	- **Con:** You cannot assume any standard type has a fixed size.

- **Q: What are the hard rules to never break?**
	- `char` is always exactly 1 byte (ANSI C guarantee).
	- `int` is 32 bits on every architecture Linux supports (convention, not a C rule).
	- `short` is 16 bits on every current architecture (again convention).
	- Never assume the size of a pointer or `long`: either 32 or 64 bits.
	- Never assume `sizeof(int) == sizeof(long)`.
	- Never assume a pointer and an `int` are the same size.

- **Q: Must user space and kernel space agree on type sizes?**
	- No, and this trips people up.
	- On `sparc64`, user space is 32 bit (`int`, `long`, pointers all 32 bits), while the kernel uses 32 bit `int` with 64 bit `long` and pointers.
	- Not the norm, but proof you cannot assume symmetry.

- **Q: What do the data model names (LP64 and friends) mean?**
	- Shorthand for which types are 64 bits.

		| Model | int | long | pointer | Used by |
		| --- | --- | --- | --- | --- |
		| ILP32 | 32 | 32 | 32 | 32 bit Linux |
		| LP64 | 32 | 64 | 64 | **64 bit Linux** |
		| LLP64 | 32 | 32 | 64 | 64 bit Windows |
		| ILP64 | 64 | 64 | 64 | rare |

	- **ILP64:** Simplest (no size mismatch), but wastes space since the common integer type is always 64 bits.
	- **LP64:** Linux's choice and the general favourite. You get a small `int` and a big `long`, but must remember `int` is smaller than a pointer.
	- **LLP64:** Worst of both: `int` and `long` are the same size, and both mismatch pointers.

#### Opaque Types

- Types that hide their internal format: a `typedef` plus a dedicated API, nothing more.
- **Analogy:** A sealed vending machine token. Use it with the machine's slot, never pry it open to see what metal it is.
- Examples: `pid_t`, `atomic_t`, `dev_t`, `gid_t`, `uid_t`.

- **Q: Why bother hiding the type?**
	- So the kernel can change the storage later without breaking callers.
	- `pid_t` was a `short` in older Unix and became an `int` with no fuss, precisely because nobody relied on its size.
	- `atomic_t` is really an `int`, but hiding it forces use of the atomic helper functions and hides that only 24 bits were usable on 32 bit SPARC.

- **Q: What are the 3 rules for opaque types?**
	- Do not assume the size (32 bit on one system, 64 bit on another, and free to change over time).
	- Do not cast it back to a standard C type.
	- Be size agnostic: write code that survives a change in storage or format.

#### Special Types

- Some data needs one specific type even though it is not an opaque type.
- Example: the `flags` parameter in interrupt control must always be stored in an `unsigned long`.
- **Rule:** Always use the exact type the interface specifies. Stuffing it into an `unsigned int` works fine on 32 bit and silently breaks on 64 bit.

#### Explicitly Sized Types

- Used when a size is dictated from outside the kernel: hardware registers, network packets, binary file formats.
- Example needs: a 32 bit sound card register, a 16 bit packet field, an 8 bit magic cookie.
- Defined in `<asm/types.h>`, pulled in via `<linux/types.h>`.
  
	| Type | Meaning |
	| --- | --- |
	| s8 / u8 | Signed / unsigned byte |
	| s16 / u16 | Signed / unsigned 16 bit |
	| s32 / u32 | Signed / unsigned 32 bit |
	| s64 / u64 | Signed / unsigned 64 bit |

- These are just `typedef`s over standard C types, and the mapping changes per machine (`u64` is `unsigned long long` on 32 bit, but can be `unsigned long` on 64 bit).
- The signed variants are rarely used in practice.

- **Q: Why do double underscore versions like `__u32` exist?**
	- Namespace hygiene.
	- `u32` is kernel internal only.
	- If the type appears in a header that user space can see, you must use `__u32`, which is the identical type under a reserved name that will not pollute the application's namespace.

#### Signedness of Chars

- C does not define whether plain `char` is signed or unsigned. The compiler, processor, or both decide.
- On most architectures `char` is signed, so its range is minus 128 to 127.
- On **ARM**, `char` is unsigned by default, so its range is 0 to 255.

- **Q: What bug does this cause?**
	- `char i = -1;` stores a completely different value depending on the architecture.
	- On signed `char` machines (x86): `i` holds minus 1, as intended.
	- On unsigned `char` machines (ARM): `i` wraps and holds 255.

- **Q: What is the fix?**
	- Be explicit whenever the sign matters.
	- Want negatives: `signed char i = -1;`
	- Want 0 to 255: `unsigned char i = 255;`
	- Use plain `char` only when you genuinely do not care about the sign.

#### Modern Usage

- **The Architecture List Changed Drastically**
	- **Old Kernel:** 21 architectures, with `arm` listed as 32 bit only and plenty of niche chips.
	- **Modern Kernel:** Many dead architectures were deleted outright (`blackfin`, `cris`, `frv`, `m32r`, `h8300`, `avr32`, `metag`, `tile`, `score`). Meanwhile `arm64` (AArch64), `riscv` and `loongarch` were added. `arm64` is a fully separate directory from `arm`, not a 64 bit mode inside it.

- **Fixed Width Types Went Standard C**
	- **Old Kernel:** Kernel specific `u32` and `s16` were the only option.
	- **Modern Kernel:** The kernel also uses C99 types from `<linux/types.h>` such as `uint32_t` and `int64_t`, plus helpers like `U32_MAX`, `BIT()`, and the overflow safe `check_add_overflow()`. Driver code also leans on endian annotated types like `__le32` and `__be16`, which `sparse` can verify at build time (`make C=1`).

- **char Signedness Is No Longer Architecture Dependent**
	- **Old Kernel:** `char` was signed on x86 and unsigned on ARM, exactly the portability trap described above.
	- **Modern Kernel:** The kernel is now built with `-funsigned-char`, so plain `char` is unsigned on every architecture. This kills a whole class of x86 versus ARM bugs, but the habit of writing `signed char` or `unsigned char` explicitly is still correct practice (and mandatory for portable user space code).

- **Modern Kernel in ARM (Pointer Width Reality)**
	- **Old Kernel:** `arm` was simply 32 bit (ILP32), so `long`, `int` and pointers were all 32 bits and sloppy casting often went unpunished.
	- **Modern Kernel in ARM:** `arm64` is LP64, so `long` and pointers are 64 bits while `int` stays 32. Any code that stuffed a pointer into an `int`, or assumed `sizeof(long) == 4`, breaks the moment it is rebuilt for AArch64. There is also ILP32 on arm64 (32 bit user space on a 64 bit kernel), which is why compatibility layers and `__u32` style user visible types matter so much on your boards.


### Data Alignment

- **Alignment** = where data sits in memory relative to its own size.
- **Naturally aligned** = the address is a multiple of the type's size.
- A 32 bit type is aligned if its address is a multiple of 4 (lowest 2 bits are zero).
- General rule: a type of size 2^n must sit at an address with its n least significant bits zero.
- **Analogy:** Parking a bus in a bus bay, not straddling two car slots. Fits cleanly = one fetch. Straddling = extra work or a fine.

- **Q: What happens on unaligned access?**
	- Depends entirely on the architecture.
	- **RISC chips (strict):** The CPU raises a processor trap (a handled error).
	- **Other chips (lenient):** It works, but with a performance penalty.
	- **Portable rule:** Keep everything naturally aligned, always.

#### Avoiding Alignment Issues
- The compiler already aligns all standard data types for you, so this is rarely a day to day worry.
- Trouble starts when you override the compiler using pointers and casts.
- **The bad pattern:** take an address of a small type, recast it to a larger type, then dereference.
  ```c
	char wolf[] = "Like a wolf";
	char *p = &wolf[1];
	unsigned long l = *(unsigned long *)p;   /* bad: address is not a multiple of 4 or 8 */
  ```
- Here a `char *` is read as an `unsigned long *`, pulling 4 or 8 bytes from an address that is not a multiple of 4 or 8.
- Real world cases look far less obvious than this example, so stay alert around casts.

#### Alignment of Nonstandard Types
- **Array:** alignment of its base type (so every element stays aligned).
- **Union:** alignment of its largest member type.
- **Struct:** aligned so that an array of that struct keeps every element aligned.

#### Structure Padding
- The compiler inserts invisible filler bytes so each member is naturally aligned.
- **Analogy:** Packing peanuts in a shipping box. Invisible, costs space, but stops things rattling out of position.
- `gcc -Wpadded` warns you whenever padding is added.

- **Q: Why must kernel developers care about padding?**
	- Because padding is architecture dependent, and that breaks "wholesale" struct use.
	- Sending a raw struct over the **network** or writing it straight to **disk** can produce different layouts on different machines.
	- Padding bytes contain **garbage**, not zeros.
	- This is also why C has no built in struct comparison operator: a byte by byte compare would compare gibberish, so you write a comparison function per situation.

#### Modern Usage

- **Proper Helpers Instead of Raw Casts**
	- **Old Kernel:** The fix for an unaligned read was discipline and careful casting.
	- **Modern Kernel:**
		- Use `get_unaligned()` / `put_unaligned()` (and the endian aware `get_unaligned_le32()` family). They do the right thing per architecture.
		- `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` tells the kernel whether the chip can do this cheaply in hardware.

- **Explicit Layout Control**
	- **Old Kernel:** Relied on the compiler's default padding and `-Wpadded`.
	- **Modern Kernel:**
		- Layout is stated explicitly: `__packed` to remove padding (use sparingly, it forces slow byte access), `__aligned(n)` to force alignment, and `____cacheline_aligned` to stop SMP false sharing.
		- For user visible (UAPI) structs, explicit padding fields and fixed width types are mandatory so 32 and 64 bit builds agree.

- **Modern Kernel in ARM (The Big Practical Change)**
	- **Old Kernel:** ARM was strictly aligned. An unaligned `ldr` triggered a trap or returned rotated garbage, which is exactly the classic "works on x86, dies on the board" bug.
	- **Modern Kernel:**
		- ARMv6 onwards handles unaligned access in hardware for ordinary single loads and stores, so a lot of sloppy code now accidentally works on your boards.
		- But multi register and floating point instructions (`ldm`, `stm`, `ldrd`, NEON) still demand alignment, so the bug has not vanished, it has just become rarer and harder to spot.
		- On ARM32 you can even watch the fixups accumulate in `/proc/cpu/alignment`.


### Byte Order

- **Byte ordering** = the order of bytes within a word.
- **Big endian:** most significant byte stored first (at the lowest address).
- **Little endian:** least significant byte stored first (at the lowest address).
- **Analogy:** Writing a date. Big endian is `2026-10-11` (biggest unit first), little endian is `11-10-2026` (smallest unit first). Same date, different storage order.
- The kernel supports both, including machines that pick their order at boot, so generic code must handle either.
- Book era split: **x86 (32 and 64 bit) is little endian; most other architectures are big endian.**

- **Q: How does 1027 look in memory on each?**
	- As a 4 byte integer, 1027 is `00000000 00000000 00000100 00000011`.
	  
		| Address | Big Endian | Little Endian |
		| --- | --- | --- |
		| 0 | 00000000 | 00000011 |
		| 1 | 00000000 | 00000100 |
		| 2 | 00000100 | 00000000 |
		| 3 | 00000011 | 00000000 |
	- Big endian puts the **most** significant byte at the **smallest** address. Little endian is the exact inverse.

- **Q: How do you test the machine's endianness in code?**
	-  Look at the first byte of an `int` holding 1. Works in both kernel and user space.
	  ```c
		int x = 1;

		if (*(char *)&x == 1)
		        /* little endian */
		else
		        /* big endian */
	  ```


- **Q: How does the kernel expose and convert byte order?**
	- Via a per architecture define plus a family of macros.
	- Each architecture defines `__BIG_ENDIAN` or `__LITTLE_ENDIAN` in `<asm/byteorder.h>`.
	- Conversion macros come from `include/linux/byteorder/`.
	- If source and destination order already match, the macro does nothing (zero cost).
	  
		| Macro | Converts |
		| --- | --- |
		| __cpu_to_be32(u32) | CPU order to big endian |
		| __cpu_to_le32(u32) | CPU order to little endian |
		| __be32_to_cpu(u32) | Big endian to CPU order |
		| __le32_to_cpu(u32) | Little endian to CPU order |

#### Modern Usage

- **The World Went Little Endian**
	- **Old Kernel:** "x86 is little endian, most other architectures are big endian."
	- **Modern Kernel:**
		- That statement is now reversed. `arm64`, `riscv` and `loongarch` are little endian by default, and even PowerPC moved to a little endian ABI (`ppc64le`).
		- Big endian survives mainly in `s390x` and some legacy MIPS/PowerPC embedded gear and network silicon. Big endian ARM exists (`CONFIG_CPU_BIG_ENDIAN`) but is rare.

- **Clean Names and Annotated Types**
	- **Old Kernel:** Double underscore macros like `__cpu_to_le32()` used directly in drivers.
	- **Modern Kernel:** 
		- Driver code uses the plain names `cpu_to_le32()` / `le32_to_cpu()` (the underscore versions are reserved for UAPI headers).
		- More importantly, variables are typed by their order: `__le32`, `__be16`. These are not just documentation.

- **The Compiler Now Catches Endian Bugs**
	- **Old Kernel:** A missing conversion was found at runtime, on the wrong board, usually by you.
	- **Modern Kernel:**
		- Build with `make C=1` and **sparse** flags any place where a `__le32` is used without conversion, catching endian bugs statically.
		- This pairs with the `get_unaligned_le32()` style helpers for parsing packets and on disk formats in one safe step.


### Time

- Time measurement differs between architectures **and** between kernel revisions.
- Never assume the timer interrupt frequency or the number of jiffies per second.
- Always scale using `HZ`, defined in `<asm/param.h>`.

- **Q: What values does HZ actually take?**
	- It varies per architecture and changes over time.
	- x86: `HZ` is 100 (so a timer interrupt every 10 ms), but it was **1000** earlier in the 2.6 series.
	- Alpha: 1024. ARM: 100.

- **Q: What is the correct way to express durations?**
	- Multiply or divide `HZ`, never compare `jiffies` to a raw number.
	
		| Expression | Meaning |
		| --- | --- |
		| HZ | one second |
		| 2*HZ | two seconds |
		| HZ/2 | half a second |
		| HZ/100 | 10 ms |
		| 2*HZ/100 | 20 ms |

#### Modern Usage
- **HZ Is Now a Config Choice, and the Tick Can Stop**
	- **Old Kernel:** `HZ` was a fixed per architecture constant (100 or 1000).
	- **Modern Kernel:**
		- `CONFIG_HZ` is selectable (100, 250, 300, 1000) on most architectures, so you cannot even assume a value per architecture.
		- Worse for assumptions, **NO_HZ (dynticks)** means the periodic tick is skipped entirely on idle CPUs (`CONFIG_NO_HZ_IDLE`) or on busy CPUs (`CONFIG_NO_HZ_FULL`), so jiffies no longer advance like clockwork.

- **Prefer Real Time Units Over Jiffies**
	- **Old Kernel:** Jiffy arithmetic (`HZ/100`) was the normal way to express delays.
	- **Modern Kernel:**
		- Use the conversion helpers `msecs_to_jiffies()`, `usecs_to_jiffies()`, `jiffies_to_msecs()` instead of hand rolled `HZ` math.
		- For anything needing precision, use hrtimers and `ktime_t` nanosecond APIs such as `ktime_get()` / `ktime_get_ns()`.
		- Use `jiffies64` / `get_jiffies_64()` to avoid 32 bit wraparound.

- **Modern Kernel in ARM (Where Time Comes From)**
	- **Old Kernel:** Each ARM board supplied its own timer code, so timekeeping quality varied wildly.
	- **Modern Kernel:**
		- Timekeeping is standardized on the **architected generic timer** (`CNTVCT_EL0` / `CNTFRQ_EL0`), plumbed in through the clocksource and clockevent frameworks and described in the device tree.
		- Note this hardware counter frequency (often 19.2 MHz or 24 MHz on Qualcomm parts) is completely independent of `HZ`, which is a software scheduling tick.


### Page Size

- Never assume the page size. A classic x86-32 mistake is assuming 4KB everywhere.
- Some architectures support multiple page sizes, selectable at build time.
- `PAGE_SIZE` = page size in bytes.
- `PAGE_SHIFT` = number of bits to shift an address right to get its page number.
- Example: x86-32 with 4KB pages gives `PAGE_SIZE` 4096 and `PAGE_SHIFT` 12.
- Both are defined in `<asm/page.h>`.
  
	| Architecture | PAGE_SHIFT | PAGE_SIZE |
	| --- | --- | --- |
	| arm | 12, 14, 15 | 4KB, 16KB, 32KB |
	| alpha | 13 | 8KB |
	| frv | 14 | 16KB |
	| m68k | 12, 13 | 4KB, 8KB |
	| sparc | 12, 13 | 4KB, 8KB |
	| x86 | 12 | 4KB |
	| mips, powerpc, s390, sh | 12 | 4KB |

#### Modern Usage

- **Page Size Became a First Class Variable**
	- **Old Kernel:** 4KB was the de facto default and code quietly assumed it.
	- **Modern Kernel:**
		- `arm64` offers 4KB, 16KB and 64KB page granules (`CONFIG_ARM64_4K_PAGES`, `_16K_`, `_64K_`), and the choice changes the virtual address layout and page table depth.
		- Apple silicon Linux runs 16KB, some server distros ship 64KB. Code that hardcodes 4096 breaks immediately.

- **Beyond Single Pages**
	- **Old Kernel:** Memory was managed strictly in single `PAGE_SIZE` units.
	- **Modern Kernel:**
		- The kernel now works heavily with **huge pages** (`THP`, 2MB and 1GB) and is being converted to **folios**, which represent variable sized groups of pages.
		- So "page size" is less of a single number than ever. In user space, read it at runtime with `getpagesize()` or `sysconf(_SC_PAGESIZE)` rather than assuming.


### Processor Ordering

- Architectures differ in how strictly they honour the order of loads and stores.
- **Strict ordering:** all loads and stores happen exactly in program order.
- **Weak ordering:** the processor freely reorders loads and stores for performance.
- **Analogy:** A courier who may deliver your parcels out of order because it suits their route. Fine, unless parcel 2 only makes sense after parcel 1.
- If your code depends on ordering, insert **barriers** such as `rmb()` and `wmb()` so even the weakest ordered chip commits in the right order. (Details in Chapter 10.)

### SMP, Kernel Preemption, and High Memory

- These are kernel configuration features, not machine characteristics, but they belong here for the same reason: never assume they are off.
- Always program as if you are on an SMP, preemptible, high memory system and your code is safe in every configuration.

- **Q: What are the three extra rules?**
	- Assume **SMP**: always use appropriate locking.
	- Assume **kernel preemption**: use proper locking and preemption statements.
	- Assume **high memory** (memory not permanently mapped): use `kmap()` as needed.


#### Modern Usage

- **Barriers Got Specialized and Formalized**
	- **Old Kernel:** A small set of barriers (`rmb()`, `wmb()`, `mb()`) covered everything.
	- **Modern Kernel:**
		- Barriers are now purpose specific: `smp_rmb()` / `smp_wmb()` / `smp_mb()` for CPU to CPU
		- `dma_rmb()` / `dma_wmb()` for device descriptors
		-  plain `mb()` for MMIO
		- Preferred style is `READ_ONCE()` / `WRITE_ONCE()` and the cheaper `smp_load_acquire()` / `smp_store_release()`.
		- There is now even a formal Linux Kernel Memory Model (`tools/memory-model`) with litmus tests to prove ordering correctness.

- **High Memory Is Essentially History**
	- **Old Kernel:** `kmap()` was a routine necessity because 32 bit kernels could not permanently map all RAM.
	- **Modern Kernel:** 
		- 64 bit kernels (including `arm64`) have no high memory at all, and `CONFIG_HIGHMEM` is being phased out.
		- `kmap()` and `kmap_atomic()` are deprecated in favour of `kmap_local_page()`.

- **Modern Kernel in ARM**
	- **Old Kernel:** Most developers tested on x86, which has a strongly ordered memory model (TSO) that hides missing barriers.
	- **Modern Kernel:**
		- ARM and `arm64` are weakly ordered. Missing barriers produce bugs that are literally invisible on x86 and appear only under load on your boards, usually as corrupted DMA descriptors or a driver reading a stale device status. This is the single biggest practical x86 versus ARM difference in your daily work.
		- Note that `readl()` / `writel()` already include the required barriers, which is exactly why you must never replace them with raw pointer dereferences.
		- Also, `CONFIG_PREEMPT_RT` is now fully mainline, so "assume preemption" is no longer hypothetical.

### Conclusion

- Portability is not a one time port, it is a coding habit.
- Write code that is size agnostic, endian agnostic, HZ agnostic, page size agnostic, and ordering safe.
- Follow the generic interfaces and the kernel does the architecture specific work for you.


## **Quick Recall**

- **Q: What is a word, and what is always sized to it?**
	- The data a CPU handles natively. Registers, pointers and C `long` all match the word size.

- **Q: Which types can you rely on, and which can you never assume?**
	- Rely on `char` (1 byte), `int` (32 bit) and `short` (16 bit). Never assume the size of `long` or a pointer.

- **Q: What data model does 64 bit Linux use?**
	- **LP64:** `int` 32 bit, `long` and pointers 64 bit.

- **Q: What is an opaque type and what is the golden rule?**
	- A type hiding its internals (`pid_t`, `atomic_t`, `dev_t`). Never assume its size and never cast it to a standard C type.

- **Q: Which types do you use for hardware registers and packet fields?**
	- Explicitly sized types `u8`/`u16`/`u32`/`u64`, and `__u32` style names in headers visible to user space.

- **Q: Why was plain `char` a portability trap?**
	- Signedness was architecture dependent (signed on x86, unsigned on ARM). Modern kernels force unsigned everywhere via `-funsigned-char`.

- **Q: What does naturally aligned mean?**
	- The address is a multiple of the type's size, so a 32 bit type sits on a multiple of 4.

- **Q: Why should you not write a raw struct to disk or the network?**
	- Padding differs per architecture and padding bytes hold garbage.

- **Q: Big endian vs little endian in one line?**
	- Big endian stores the most significant byte at the lowest address. Little endian stores the least significant byte there.

- **Q: How do you convert byte order, and how do you catch mistakes?**
	- `cpu_to_le32()` / `le32_to_cpu()` families, with `__le32` / `__be32` annotated types checked by sparse (`make C=1`).

- **Q: Why must you never compare jiffies to 100?**
	- `HZ` varies by architecture and config (and the tick can even stop under NO_HZ). Scale with `HZ` or use `msecs_to_jiffies()`.

- **Q: What two macros describe page size, and why not hardcode 4096?**
	- `PAGE_SIZE` and `PAGE_SHIFT`. `arm64` alone supports 4KB, 16KB and 64KB pages.

- **Q: What do you add when code depends on memory access order?**
	- Barriers (`smp_rmb()`, `smp_wmb()`, `smp_mb()`), because ARM is weakly ordered unlike x86.

- **Q: What three kernel features must you always assume are enabled?**
	- SMP, kernel preemption, and high memory.


## **Hands-on Ideas**

1. **Print the Architecture's Vital Stats (BBB and Qualcomm)**
	- Write a module that prints `BITS_PER_LONG`, `sizeof(int)`, `sizeof(long)`, `sizeof(void *)`, `PAGE_SIZE`, `PAGE_SHIFT` and `HZ`.
	- Build and run the same module on your ARM target and as a quick user space equivalent on your x86_64 host.
	- _Goal: See ILP32 versus LP64 with your own eyes instead of trusting the table._

2. **Prove the Endianness of Your Board (BBB or Qualcomm)**
	- Run the book's `int x = 1;` test in a small C program, then confirm with `lscpu` and by checking `CONFIG_CPU_BIG_ENDIAN` in `/proc/config.gz` or your `.config`.
	- _Goal: Confirm your ARM boards are little endian, and understand why network code still needs conversion._

3. **Break and Fix Structure Padding (BBB or Qualcomm)**
	- Define `struct { char a; unsigned long b; char c; };`, print its `sizeof` and member offsets with `offsetof()`.
	- Reorder members largest to smallest, re-measure, then try `__packed` and compare again. Build with `-Wpadded`.
	- _Goal: Watch padding appear and disappear, and learn why UAPI structs need explicit padding._

4. **Trigger a Real Unaligned Access (BeagleBone Black)**
	- Cast `&buf[1]` to `unsigned long *` and read it inside a module. Check ARM32's `/proc/cpu/alignment` counters before and after.
	- Then rewrite it correctly using `get_unaligned()` and confirm the counter stops climbing.
	- _Goal: Feel the exact bug class the book warns about, on hardware that actually reports it._

5. **Measure HZ and the Tickless Kernel (BBB or Qualcomm)**
	- Read `CONFIG_HZ` from your config, then in a module record `jiffies`, sleep 1 second with `msleep()`, and record again. Compare the delta to `HZ`.
	- Inspect `/proc/timer_list` and check whether `CONFIG_NO_HZ_IDLE` is set.
	- _Goal: Verify `HZ` empirically and see why jiffy based assumptions are fragile._

6. **Let Sparse Catch an Endian Bug for You (On your host)**
	- Take a small driver, declare a field as `__le32`, assign a native `u32` to it without conversion, then build with `make C=1 CF=-D__CHECK_ENDIAN__`.
	- _Goal: Turn an invisible runtime bug into a compile time warning, the modern portability workflow._

7. **Watch Barriers in Real Driver Code (Reading task, any board)**
	- Grep a network or DMA driver in your tree for `smp_wmb`, `dma_wmb`, `writel` and `readl`, and read the comments explaining each barrier.
	- _Goal: Connect weak ordering theory to the actual lines that keep your ARM drivers correct._