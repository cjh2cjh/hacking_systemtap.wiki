# table of content
* [macro expansion example](#macro-expansion-example)
* [notes](#notes)
* [explaination](#explaination)

# macro expansion example
* [PROBE(stap, benchmark__start)](#PROBEstap-benchmark__start)
* [PROBE1(stap, benchmark, i)](#PROBE1stap-benchmark-i)

## PROBE(stap, benchmark__start)
* [case 1](#case-1)
* [case 2](#case-2)

### case 1
if following macros are true
* \_\_ASSEMBLER__ 
* !\_\_ia64__
* !\_\_s390__
* !\_\_s390x__ 
* \_SDT_ASM_SECTION_AUTOGROUP_SUPPORT 
* \_\_LP64__
* !_SDT_HAS_SEMAPHORES

```
PROBE(stap, benchmark__start)
  |
 \|/
STAP_PROBE(stap, benchmark__start)
  |
 \|/
_SDT_PROBE(stap, benchmark__start, 0, ())
  |
 \|/
_SDT_ASM_BODY(stap, benchmark__start, _SDT_ASM_STRING_1, (_SDT_DEPAREN_0 ()))
_SDT_ASM_BASE
  |
 \|/
_SDT_ASM_1(990:   nop)
_SDT_ASM_3(       .pushsection .note.stapsdt, "?", "note")
_SDT_ASM_1(       .balign 4)
_SDT_ASM_3(       .4byte 992f-991f, 994f-993f, 3)
_SDT_ASM_1(991:   .asciz "stapsdt")
_SDT_ASM_1(992:   .balign 4)
_SDT_ASM_1(993:   .8byte 990b)
_SDT_ASM_1(       .8byte _.stapsdt.base)
_SDT_SEMAPHORE(stap,benchmark__start)
_SDT_ASM_STRING(stap)
_SDT_ASM_STRING(benchmark__start)
_SDT_ASM_STRING_1()
_SDT_ASM_1(994:   .balign 4)
_SDT_ASM_1(       .popsection)

_SDT_ASM_1(.ifndef _.stapsdt.base)
_SDT_ASM_5(       .pushsection .stapsdt.base,"aG","progbits", .stapsdt.base,comdat)
_SDT_ASM_1(       .weak _.stapsdt.base)
_SDT_ASM_1(       .hidden _.stapsdt.base)
_SDT_ASM_1(       _.stapsdt.base: .space 1)
_SDT_ASM_2(       .size _.stapsdt.base, 1)
_SDT_ASM_1(       .popsection)
_SDT_ASM_1(.endif)
  |
 \|/
990:   nop;
       .pushsection .note.stapsdt, "?", "note";
       .balign 4;
       .4byte 992f-991f, 994f-993f, 3;
991:   .asciz "stapsdt";
992:   .balign 4;
993:   .8byte 990b;
       .8byte _.stapsdt.base;
       .8byte 0;
       .asciz "stap";
       .asciz "benchmark__start";
       .asciz "";
994:   .balign 4;
       .popsection;

.ifndef _.stapsdt.base;
       .pushsection .stapsdt.base,"aG","progbits", .stapsdt.base, comdat;
       .weak _.stapsdt.base;
       .hidden _.stapsdt.base;
   _.stapsdt.base: .space 1;
       .size _.stapsdt.base, 1;
       .popsection;
.endif
```

[Back To TOC](#table-of-content)

### case 2
if following macros are true
* !\_\_ASSEMBLER__
* !\_\_ia64__
* !\_\_s390__
* !\_\_s390x__
* \_SDT_ASM_SECTION_AUTOGROUP_SUPPORT 
* \_\_LP64__
* !_SDT_HAS_SEMAPHORES
```
PROBE(stap, benchmark__start)
  |
 \|/
STAP_PROBE(stap, benchmark__start)
  |
 \|/
_SDT_PROBE(stap, benchmark__start, 0, ())
  |
 \|/
do {
  __asm__ __volatile__ (_SDT_ASM_BODY(stap, benchmark__start, _SDT_ASM_ARGS, (0)) :: _SDT_ASM_OPERANDS_0 ());
  __asm__ __volatile__ (_SDT_ASM_BASE);
} while (0)
  |
 \|/
do {
  __asm__ __volatile__ (
    "990:   nop" "\n"
    "       .pushsection .note.stapsdt" "," "\"?\"" "," "\"note\"" "\n"
    "       .balign 4" "\n"
    "       .4byte 992f-991f" "," "994f-993f" "," "3" "\n"
    "991:   .asciz \"stapsdt\"" "\n"
    "992:   .balign 4" "\n"
    "993:   .8byte 990b" "\n"
    "       .8byte _.stapsdt.base" "\n"
    "       .8byte 0" "\n"
    "       .asciz \"stap\"" "\n"
    "       .asciz \"benchmark__start\"" "\n"
    "       .asciz \"\"" "\n"
    "994:   .balign 4" "\n"
    "       .popsection" "\n"
    :: [__sdt_dummy] "g" (0)
  );

  __asm__ __volatile__ (
    ".ifndef _.stapsdt.base" "\n"
    "       .pushsection .stapsdt.base" "," "\"aG\"" "," "\"progbits\"" "," ".stapsdt.base" "," "comdat" "\n"
    "       .weak _.stapsdt.base" "\n"
    "       .hidden _.stapsdt.base" "\n"
    "  _.stapsdt.base: .space 1" "\n"
    "       .size _.stapsdt.base" "," "1" "\n"
    "       .popsection" "\n"
    ".endif" "\n"
  );
} while (0)
```

## PROBE1(stap, benchmark, i)
if following macros are true
* !\_\_ASSEMBLER__
* !\_\_ia64__
* !\_\_s390__
* !\_\_s390x__
* \_SDT_ASM_SECTION_AUTOGROUP_SUPPORT 
* \_\_LP64__
* !_SDT_HAS_SEMAPHORES
```
do { 
  __asm__ __volatile__ (
    "990: nop" "\n" 
    "     .pushsection .note.stapsdt" "," "\"?\"" "," "\"note\"" "\n" 
    "     .balign 4" "\n" 
    "     .4byte 992f-991f" "," "994f-993f" "," "3" "\n" 
    "991: .asciz \"stapsdt\"" "\n" 
    "992: .balign 4" "\n" 
    "993: .8byte 990b" "\n" 
    "     .8byte _.stapsdt.base" "\n" 
    "     .8byte 0" "\n" 
    "     .asciz \"stap\"" "\n" 
    "     .asciz \"benchmark\"" "\n" 
    "     .asciz \"%n[_SDT_S1]@%[_SDT_A1]\"" "\n" 
    "994: .balign 4" "\n" 
    "     .popsection" "\n" 
    :: [_SDT_S1] "n" (
      (
        (
          !(__builtin_classify_type (i) == 14 || __builtin_classify_type (i) == 5) && __sdt_type<__typeof (i)>::__sdt_signed
        ) ? 1 : -1
      ) * (int) 
      (
        (__builtin_classify_type (i) == 14 || __builtin_classify_type (i) == 5) ? sizeof (void *) : sizeof (i)
      )
    ), 
    [_SDT_A1] "nor" ((i))
  ); 
  
  __asm__ __volatile__ (
    ".ifndef _.stapsdt.base" "\n" 
    "        .pushsection .stapsdt.base" "," "\"aG\"" "," "\"progbits\"" "," ".stapsdt.base" "," "comdat" "\n" 
    "        .weak _.stapsdt.base" "\n" 
    "        .hidden _.stapsdt.base" "\n" 
    "    _.stapsdt.base: .space 1" "\n" 
    "        .size _.stapsdt.base" "," "1" "\n" 
    "        .popsection" "\n" 
    ".endif" "\n"
  ); 
} while (0);
```

[Back To TOC](#table-of-content)

# notes
* [\_\_ASSEMBLER__](#about-__ASSEMBLER__)
* [\_\_LP64__](#about-__LP64__-_LP64)
* [\_\_asm__](#about-__asm__)
* [-pedantic](#about--pedantic-Wpedantic)

## about \_\_ASSEMBLER__
> This macro is defined with value 1 when preprocessing assembly language.

[Back To TOC](#table-of-content)

## about \_\_LP64__ (\_LP64)
> These macros are defined, with value 1, if (and only if) the compilation is for a
target where long int and pointer both use 64-bits and int uses 32-bit.

[Back To TOC](#table-of-content)

## about \_\_asm__
> ‘-ansi’ and the various ‘-std’ options disable certain keywords. This causes trouble when
you want to use GNU C extensions, or a general-purpose header file that should be usable
by all programs, including ISO C programs. The keywords asm, typeof and inline are
not available in programs compiled with ‘-ansi’ or ‘-std’ (although inline can be used in
a program compiled with ‘-std=c99’ or ‘-std=c11’).

> The way to solve these problems is to put ‘\_\_’ at the beginning and end of each problematical keyword. For example, use \_\_asm__ instead of asm, and \_\_inline__ instead of
inline.

> ‘-pedantic’ and other options cause warnings for many GNU C extensions. You can prevent such warnings within one expression by writing \_\_extension__ before the expression. \_\_extension__ has no effect aside from this.

[Back To TOC](#table-of-content)

## about -pedantic/-Wpedantic
> -pedantic, Issue all the warnings demanded by strict ISO C and ISO C++; reject all programs that use forbidden extensions, and some other programs that do not follow ISO C and ISO C++. For ISO C, follows the version of the ISO C standard specified by any ‘-std’ option used.

> -Wpedantic, does not cause warning messages for use of the alternate keywords whose names begin and end with ‘__’. Pedantic warnings are also disabled in the expression that follows __extension__. However, only system header files
should use these escape routes; application programs should avoid them.

[Back To TOC](#table-of-content)

# explaination
Let's explore following example to figure out how the static probe was constructed.

```
do { 
  __asm__ __volatile__ (
    "990: nop" "\n" 
    "     .pushsection .note.stapsdt" "," "\"?\"" "," "\"note\"" "\n" 
    "     .balign 4" "\n" 
    "     .4byte 992f-991f" "," "994f-993f" "," "3" "\n" 
    "991: .asciz \"stapsdt\"" "\n" 
    "992: .balign 4" "\n" 
    "993: .8byte 990b" "\n" 
    "     .8byte _.stapsdt.base" "\n" 
    "     .8byte 0" "\n" 
    "     .asciz \"stap\"" "\n" 
    "     .asciz \"benchmark\"" "\n" 
    "     .asciz \"%n[_SDT_S1]@%[_SDT_A1]\"" "\n" 
    "994: .balign 4" "\n" 
    "     .popsection" "\n" 
    :: [_SDT_S1] "n" (
      (
        (
          !(__builtin_classify_type (i) == 14 || __builtin_classify_type (i) == 5) && __sdt_type<__typeof (i)>::__sdt_signed
        ) ? 1 : -1
      ) * (int) 
      (
        (__builtin_classify_type (i) == 14 || __builtin_classify_type (i) == 5) ? sizeof (void *) : sizeof (i)
      )
    ), 
    [_SDT_A1] "nor" ((i))
  ); 
  
  __asm__ __volatile__ (
    ".ifndef _.stapsdt.base" "\n" 
    "        .pushsection .stapsdt.base" "," "\"aG\"" "," "\"progbits\"" "," ".stapsdt.base" "," "comdat" "\n" 
    "        .weak _.stapsdt.base" "\n" 
    "        .hidden _.stapsdt.base" "\n" 
    "    _.stapsdt.base: .space 1" "\n" 
    "        .size _.stapsdt.base" "," "1" "\n" 
    "        .popsection" "\n" 
    ".endif" "\n"
  ); 
} while (0);
```

```
"990: nop" "\n"
```
Here, "\n" was used to seperate statements in the asm. GCC replys on this to count the final length of an asm. This is the only one instruction that the probe placed in the '.text' section. Probe consumers such as 'GDB' or 'Systemtap' can set a break point on this 'nop' instruction to wait for the probe triggered.

```
".pushsection .note.stapsdt" "," "\"?\"" "," "\"note\"" "\n"
```
'.pushsection' is a gas directive to push current section into the section stack and make the section '.not.stapsdt' to be the current section. We should note that this is the **gas directive**, not machine instruction, and **it was processed during assembler gas doing assembly, not during code executing**. The flags '?' indicates that section '.note.stapsdt' is a member of the group the previous current section belongs to. Type 'note' indicates that section '.note.stapsdt' stores data.

```
".balign 4" "\n"
```
'.balign 4' is a gas directive to adjust the location counter to be multiple of 4.

```
".4byte 992f-991f" "," "994f-993f" "," "3" "\n"
```
'.4byte' is a gas directive to store each following expression result into 4 bytes space. '992f' references to the forward local label which has the number 992. '992f-991f' is to calculate the size of space between local label 992 and 991. So is '994f-993'. '3' represents the version of the vendor 'stapsdt' of static probe.

```
"991: .asciz \"stapsdt\"" "\n"
```
'stapsdt' is the vendor name of static probe.

```
"993: .8byte 990b" "\n"
```
'990b' is the local label that points to the probe point(that 'nop' instruction). Here it stores the link-time address of the probe point, just in case to let probe consume tools(such as GDB or Systemtap) to find out the probe point and to attach to it.

```
".8byte _.stapsdt.base" "\n"
```
'_.stapsdt.base' is a label that points to the section '.stapsdt.base'. Here it stores the link-time start-address of the section '.stapsdt.base'. It is mainly for detecting whether address of other sections had been changed by some actions such as prelink after linked. That's what the section '.stapsdt.base' for. The probe consumer needs to compare the address stored here with the address of the section '.stapsdt.base', if it is different, the consumer must adjust the probe point address stored before to get the corrent probe point address.

Questions remain: what are actions such as relocation, prelink about?

```
".8byte 0" "\n"
```
Here it stores the link-time address of the semaphore. If no semaphore is needed, fill 0 in this space.

```
".asciz \"stap\"" "\n"
```
Here it stores the provider name of the probe.

```
".asciz \"benchmark\"" "\n"
```
Here it stores the name of the probe.

```
".asciz \"%n[_SDT_S1]@%[_SDT_A1]\"" "\n"
```
Here it stores the arguments of the probe. All arguments are encoded in a string. If the string is empty or ":", there are no arguments. If the string contains a sequence of arguments, each argument is seperated by a whitespace, and each argument's format is 'N@OP', where 'N' is the size of the argument(number of bytes) and 'OP' stores the content of the argument. 

'N' can be omitted. If 'N' is present, it can contain following values:
* 1, 8 bits unsigned
* -1, 8 bits signed
* 2, 16 bits unsigned
* -2, 16 bits signed
* 4, 32 bits unsigned
* -4, 32 bits signed
* 8, 64 bits unsigned
* -8, 64 bits signed

'OP' mostly is the name of a register, such '%r14'.

'_SDT_S1' is the symbolic name that references to one operand of the asm. '%n[_SDT_S1]' reference the operand and 'n' means that the operand is an immediate integer with a known numeric value. '%[_SDT_A1]' reference another operand.

```
[_SDT_A1] "nor" ((i))
```
Here "nor" is the constraints for operand '_SDT_A1'. 'n' means an immediate integer operand with a known numeric value is allowed. 'o' means a memory operand is allowed, but only if the address is offsettable. 'r' means a register operand is allowed provided that it is in a general register.

```
".pushsection .stapsdt.base" "," "\"aG\"" "," "\"progbits\"" "," ".stapsdt.base" "," "comdat" "\n"
```
Flags 'a' means that the section '.stapsdt.base' is allocatable. Flags 'G' means that the section '.stapsdt.base' is a member of a section group that named '.stapsdt.base'. 'progbits' means that the section '.stapsdt.base' contains data. 'comdat' indicates that only one copy of the section '.stapsdt.base' should be retained

Following is the content of the section '.note.stapsdt' within the generated object file 'stap-main.o' dumped by 'objdump'
```
stap-main.o:     file format elf64-x86-64

Contents of section .note.stapsdt:
 0000 08000000 37000000 03000000 73746170  ....7.......stap
 0010 73647400 00000000 00000000 00000000  sdt.............
 0020 00000000 00000000 00000000 73746170  ............stap
 0030 0062656e 63686d61 726b5f5f 74687265  .benchmark__thre
 0040 61645f5f 73746172 74000000 08000000  ad__start.......
 0050 2e000000 03000000 73746170 73647400  ........stapsdt.
 0060 00000000 00000000 00000000 00000000  ................
 0070 00000000 00000000 73746170 0062656e  ........stap.ben
 0080 63686d61 726b0038 40257261 78000000  chmark.8@%rax...
 0090 08000000 35000000 03000000 73746170  ....5.......stap
 00a0 73647400 00000000 00000000 00000000  sdt.............
 00b0 00000000 00000000 00000000 73746170  ............stap
 00c0 0062656e 63686d61 726b5f5f 74687265  .benchmark__thre
 00d0 61645f5f 656e6400 00000000 08000000  ad__end.........
 00e0 31000000 03000000 73746170 73647400  1.......stapsdt.
 00f0 00000000 00000000 00000000 00000000  ................
 0100 00000000 00000000 73746170 00706173  ........stap.pas
 0110 73365f5f 73746172 74003840 25726469  s6__start.8@%rdi
 0120 00000000 08000000 2f000000 03000000  ......../.......
 0130 73746170 73647400 00000000 00000000  stapsdt.........
 0140 00000000 00000000 00000000 00000000  ................
 0150 73746170 00706173 73365f5f 656e6400  stap.pass6__end.
 0160 38402572 31330000 08000000 31000000  8@%r13......1...
 0170 03000000 73746170 73647400 00000000  ....stapsdt.....
 0180 00000000 00000000 00000000 00000000  ................
 0190 00000000 73746170 00706173 73355f5f  ....stap.pass5__
 01a0 73746172 74003840 25726278 00000000  start.8@%rbx....
 01b0 08000000 2f000000 03000000 73746170  ..../.......stap
 01c0 73647400 00000000 00000000 00000000  sdt.............
 01d0 00000000 00000000 00000000 73746170  ............stap
 01e0 00706173 73355f5f 656e6400 38402572  .pass5__end.8@%r
 01f0 62780000 08000000 31000000 03000000  bx......1.......
 0200 73746170 73647400 00000000 00000000  stapsdt.........
 0210 00000000 00000000 00000000 00000000  ................
 0220 73746170 00706173 73305f5f 73746172  stap.pass0__star
 0230 74003840 25723134 00000000 08000000  t.8@%r14........
 0240 2f000000 03000000 73746170 73647400  /.......stapsdt.
 0250 00000000 00000000 00000000 00000000  ................
 0260 00000000 00000000 73746170 00706173  ........stap.pas
 0270 73305f5f 656e6400 38402572 31340000  s0__end.8@%r14..
 0280 08000000 32000000 03000000 73746170  ....2.......stap
 0290 73647400 00000000 00000000 00000000  sdt.............
 02a0 00000000 00000000 00000000 73746170  ............stap
 02b0 00706173 7331615f 5f737461 72740038  .pass1a__start.8
 02c0 40257231 34000000 08000000 32000000  @%r14.......2...
 02d0 03000000 73746170 73647400 00000000  ....stapsdt.....
 02e0 00000000 00000000 00000000 00000000  ................
 02f0 00000000 73746170 00706173 7331625f  ....stap.pass1b_
 0300 5f737461 72740038 40257231 34000000  _start.8@%r14...
 0310 08000000 2f000000 03000000 73746170  ..../.......stap
 0320 73647400 00000000 00000000 00000000  sdt.............
 0330 00000000 00000000 00000000 73746170  ............stap
 0340 00706173 73315f5f 656e6400 38402572  .pass1__end.8@%r
 0350 31340000 08000000 31000000 03000000  14......1.......
 0360 73746170 73647400 00000000 00000000  stapsdt.........
 0370 00000000 00000000 00000000 00000000  ................
 0380 73746170 00706173 73325f5f 73746172  stap.pass2__star
 0390 74003840 25723134 00000000 08000000  t.8@%r14........
 03a0 2f000000 03000000 73746170 73647400  /.......stapsdt.
 03b0 00000000 00000000 00000000 00000000  ................
 03c0 00000000 00000000 73746170 00706173  ........stap.pas
 03d0 73325f5f 656e6400 38402572 31340000  s2__end.8@%r14..
 03e0 08000000 31000000 03000000 73746170  ....1.......stap
 03f0 73647400 00000000 00000000 00000000  sdt.............
 0400 00000000 00000000 00000000 73746170  ............stap
 0410 00706173 73335f5f 73746172 74003840  .pass3__start.8@
 0420 25723134 00000000 08000000 2f000000  %r14......../...
 0430 03000000 73746170 73647400 00000000  ....stapsdt.....
 0440 00000000 00000000 00000000 00000000  ................
 0450 00000000 73746170 00706173 73335f5f  ....stap.pass3__
 0460 656e6400 38402572 31340000 08000000  end.8@%r14......
 0470 31000000 03000000 73746170 73647400  1.......stapsdt.
 0480 00000000 00000000 00000000 00000000  ................
 0490 00000000 00000000 73746170 00706173  ........stap.pas
 04a0 73345f5f 73746172 74003840 25723134  s4__start.8@%r14
 04b0 00000000 08000000 2f000000 03000000  ......../.......
 04c0 73746170 73647400 00000000 00000000  stapsdt.........
 04d0 00000000 00000000 00000000 00000000  ................
 04e0 73746170 00706173 73345f5f 656e6400  stap.pass4__end.
 04f0 38402572 31340000 08000000 2f000000  8@%r14....../...
 0500 03000000 73746170 73647400 00000000  ....stapsdt.....
 0510 00000000 00000000 00000000 00000000  ................
 0520 00000000 73746170 0062656e 63686d61  ....stap.benchma
 0530 726b5f5f 73746172 74000000 08000000  rk__start.......
 0540 2d000000 03000000 73746170 73647400  -.......stapsdt.
 0550 00000000 00000000 00000000 00000000  ................
 0560 00000000 00000000 73746170 0062656e  ........stap.ben
 0570 63686d61 726b5f5f 656e6400 00000000  chmark__end.....
```

Following is the content of the section '.stapsdt.base' within the generated object file 'stap-main.o' dumped by 'objdump'
```
stap-main.o:     file format elf64-x86-64

Contents of section .stapsdt.base:
 0000 00
```

[Back To TOC](#table-of-content)
