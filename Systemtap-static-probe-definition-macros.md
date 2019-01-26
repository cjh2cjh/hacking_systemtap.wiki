# table of content
* [macro expansion example](#macro-expansion-example)
* [notes](#notes)

# macro expansion example
## PROBE(stap, benchmark__start);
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

# notes
## about \_\_ASSEMBLER__
> This macro is defined with value 1 when preprocessing assembly language.

[Back To TOC](#table-of-content)

## about \_\_LP64__ (\_LP64)
> These macros are defined, with value 1, if (and only if) the compilation is for a
target where long int and pointer both use 64-bits and int uses 32-bit.

[Back To TOC](#table-of-content)
