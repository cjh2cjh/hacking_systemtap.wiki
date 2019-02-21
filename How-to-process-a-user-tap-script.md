main call stacks:
* passes_0_4
  * parse_library_macros
  * parse each tapset file and user tap script
  * semantic_pass
    * systemtap_session::register_library_aliases
    * register_standard_tapsets
    * setup_timeout
    * semantic_pass_symbols
    * monitor_mode_write
    * semantic_pass_conditions
    * semantic_pass_optimize1
    * semantic_pass_types
    * gen_dfa_table
    * add_global_var_display
    * monitor_mode_read
    * semantic_pass_optimize2
    * semantic_pass_vars
    * semantic_pass_stats
    * embeddedcode_info_pass
    * build_no_more
  * prepare_translate_pass
  * translate_pass
  * compile_pass
* pass_5
  * remote::run
    * each remote prepare
    * each remote start
    * poll each remote to wait for finish
    * each remote finish