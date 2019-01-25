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
* do { __asm__ __volatile__ ([_SDT_ASM_BODY](#_sdt_asm_bodyprovider-name-pack_args-args)(provider, name, _SDT_ASM_ARGS, (n)):: _SDT_ASM_OPERANDS_##n arglist); __asm__ __volatile__ (_SDT_ASM_BASE); } while (0)

## _SDT_ASM_BODY(provider, name, pack_args, args)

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

