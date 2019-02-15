main call stacks:
* passes_0_4
  * parse_library_macros
  * parse each tapset file and user tap script
  * semantic_pass
  * prepare_translate_pass
  * translate_pass
  * compile_pass
* pass_5
  * remote::run
    * each remote prepare
    * each remote start
    * poll each remote to wait for finish
    * each remote finish