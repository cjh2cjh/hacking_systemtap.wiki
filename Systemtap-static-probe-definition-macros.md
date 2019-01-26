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
       .pushsection .note.stapsdt, ?, "note";
       .balign 4;
       .4byte 992f-991f, 994f-993f, 3;
991:   .asciz "stapsdt";
992:   .balign 4;
993:   .8byte 990b;
       .8byte _.stapsdt.base;
       .8byte 0;
       .asciz #stap;
       .asciz #benchmark__start;
       .asciz #;
994:   .balign 4;
       .popsection;

.ifndef _.stapsdt.base;
       .pushsection .stapsdt.base,"aG","progbits", .stapsdt.base,comdat;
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
    _SDT_ASM_1(990:   nop)
    _SDT_ASM_3(       .pushsection .note.stapsdt,"?","note")
    _SDT_ASM_1(       .balign 4)
    _SDT_ASM_3(       .4byte 992f-991f, 994f-993f, 3)
    _SDT_ASM_1(991:   .asciz "stapsdt")
    _SDT_ASM_1(992:   .balign 4)
    _SDT_ASM_1(993:   .8byte 990b)
    _SDT_ASM_1(       .8byte _.stapsdt.base)
    _SDT_ASM_1(       .8byte 0)
    _SDT_ASM_STRING(stap)
    _SDT_ASM_STRING(benchmark__start)
    _SDT_ASM_ARGS (0)
    _SDT_ASM_1(994:   .balign 4)
    _SDT_ASM_1(       .popsection)
    :: [__sdt_dummy] "g" (0)
  );

  __asm__ __volatile__ (
    _SDT_ASM_1(.ifndef _.stapsdt.base)
    _SDT_ASM_5(       .pushsection .stapsdt.base,"aG","progbits",.stapsdt.base,comdat)
    _SDT_ASM_1(       .weak _.stapsdt.base)
    _SDT_ASM_1(       .hidden _.stapsdt.base)
    _SDT_ASM_1(      _.stapsdt.base: .space 1)
    _SDT_ASM_2(       .size _.stapsdt.base, 1)
    _SDT_ASM_1(       .popsection)
    _SDT_ASM_1(.endif)
  );
} while (0)
```

# includes/stap-probe.h
## PROBE(provider,probe)
if defined ENABLE_SDT_PROBES
* [STAP_PROBE](#stap_probeprovider-name)(provider,probe)

otherwise
* nothing

## PROBE1(provider,probe,x1)
if defined ENABLE_SDT_PROBES
* [STAP_PROBE1](#stap_probe1provider-name-arg1)(provider,probe,x1)

otherwise
* nothing

# includes/sys/sdt.h
## STAP_PROBE(provider, name)
* [_SDT_PROBE](#_sdt_probeprovider-name-n-arglist)(provider, name, 0, ())

## STAP_PROBE1(provider, name, arg1)
* [_SDT_PROBE](#_sdt_probeprovider-name-n-arglist)(provider, name, 1, (arg1))

## STAP_PROBE2(provider, name, arg1, arg2)
* [_SDT_PROBE](#_sdt_probeprovider-name-n-arglist)(provider, name, 2, (arg1, arg2))

## _SDT_PROBE(provider, name, n, arglist)
if defined \_\_ASSEMBLER\_\_ 
* [_SDT_ASM_BODY](#_sdt_asm_bodyprovider-name-pack_args-args)(provider, name, [_SDT_ASM_STRING_1](#_sdt_asm_string_1), ([_SDT_DEPAREN_\#\#n](#_sdt_deparen_0) arglist)) [_SDT_ASM_BASE](#_sdt_asm_base)

otherwise
* do { __asm__ __volatile__ ([_SDT_ASM_BODY](#_sdt_asm_bodyprovider-name-pack_args-args)(provider, name, [_SDT_ASM_ARGS](#_SDT_ASM_ARGSn), (n)):: _SDT_ASM_OPERANDS_##n arglist); __asm__ __volatile__ ([_SDT_ASM_BASE](#_SDT_ASM_BASE)); } while (0)

## _SDT_ASM_BODY(provider, name, pack_args, args)
* [_SDT_ASM_1](#_SDT_ASM_1x)(990:	[_SDT_NOP](#_SDT_NOP))
* _SDT_ASM_3(		.pushsection .note.stapsdt,_SDT_ASM_AUTOGROUP,"note")
* [_SDT_ASM_1](#_SDT_ASM_1x)(		.balign 4)
* _SDT_ASM_3(		.4byte 992f-991f, 994f-993f, _SDT_NOTE_TYPE)
* _SDT_ASM_1(991:	.asciz _SDT_NOTE_NAME)
* _SDT_ASM_1(992:	.balign 4)
* _SDT_ASM_1(993:	_SDT_ASM_ADDR 990b)
* _SDT_ASM_1(		_SDT_ASM_ADDR _.stapsdt.base)
* _SDT_SEMAPHORE(provider,name)
* _SDT_ASM_STRING(provider)
* _SDT_ASM_STRING(name)
* pack_args args
* _SDT_ASM_1(994:	.balign 4)
* _SDT_ASM_1(		.popsection)

## _SDT_ASM_STRING_1
if defined \_\_ASSEMBLER\_\_
* .asciz #x;

otherwise
* _SDT_ASM_1(.asciz #x)

## _SDT_DEPAREN_0()
if defined \_\_ASSEMBLER\_\_
* nothing

## _SDT_DEPAREN_1(a)
if defined \_\_ASSEMBLER\_\_
* a

## _SDT_DEPAREN_2(a, b)
if defined \_\_ASSEMBLER\_\_ 
* a b

## _SDT_ASM_BASE

## _SDT_ASM_ARGS(n)
if defined \_\_ASSEMBLER\_\_ 
* nothing

otherwise
* [_SDT_ASM_STRING](#_SDT_ASM_STRINGx)([_SDT_ASM_TEMPLATE_##n](#_SDT_ASM_TEMPLATE_0))

## _SDT_ASM_STRING(x)
* [_SDT_ASM_STRING_1](#_sdt_asm_string_1)(x)

## _SDT_ASM_TEMPLATE_0
* nothing

## _SDT_ASM_TEMPLATE_1
* _SDT_ARGFMT(1)

## _SDT_ASM_TEMPLATE_2
* _SDT_ASM_TEMPLATE_1 _SDT_ARGFMT(2)

## _SDT_ARGFMT(no)
if defined \_\_ASSEMBLER\_\_
* nothing

otherwise
* %n[_SDT_S##no]@_SDT_ARGTMPL(_SDT_A##no)

## _SDT_S(x)
if defined \_\_ASSEMBLER\_\_
* nothing

otherwise
* #x

## _SDT_ARGTMPL(id)
if defined __powerpc__ || defined __powerpc64__
* %I[id]%[id]

if defined __i386__
* %w[id]

otherwise
* %[id]

## _SDT_ASM_1(x)
if defined \_\_ASSEMBLER\_\_
* x;

otherwise
* [_SDT_S(x)](#_SDT_Sx) "\n"

## _SDT_NOP
if defined(__ia64__) || defined(__s390__) || defined(__s390x__)
* nop 0

otherwise
* nop

## _SDT_ASM_OPERANDS_0()
* [__sdt_dummy] "g" (0)

## _SDT_ASM_OPERANDS_1(arg1)
* _SDT_ARG(1, arg1)

## _SDT_ASM_OPERANDS_2(arg1, arg2)
* [_SDT_ASM_OPERANDS_1(arg1)](#_SDT_ASM_OPERANDS_1arg1), _SDT_ARG(2, arg2)

## _SDT_ARG(n, x)
if defined \_\_ASSEMBLER\_\_
* nothing

otherwise
* [[_SDT_S](#_SDT_Sx)##n] "n" ((_SDT_ARGSIGNED (x) ? 1 : -1) * (int) _SDT_ARGSIZE (x)),
* [_SDT_A##n] _SDT_ARG_CONSTRAINT_STRING (STAP_SDT_ARG_CONSTRAINT) (_SDT_ARGVAL (x))

