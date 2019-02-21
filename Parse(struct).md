# table of content
* [source_loc](#source_loc)
* [parse_context](#parse_context)
* [token_type](#token_type)
* [token_junk_type](#token_junk_type)
* [token](#token)
* [macro_ctx](#macro_ctx)
* [macrodecl](#macrodecl)
* [parse_flag](#parse_flag)
* [lexer](#lexer)
* [parser](#parser)

# source_loc
It represents a location within a source tap file
```
struct source_loc
{
  stapfile* file;
  unsigned line;
  unsigned column;
public:
  source_loc(): file(0), line(0), column(0) {}
};
```

[back to toc](#table-of-content)

# parse_context
```
enum parse_context
  {
    con_unknown, con_probe, con_global, con_function, con_embedded
  };
```

[back to toc](#table-of-content)

# token_type
```
enum token_type
  {
    tok_junk, tok_identifier, tok_operator, tok_string, tok_number,
    tok_embedded, tok_keyword
  };
```

[back to toc](#table-of-content)

# token_junk_type
```
enum token_junk_type
  {
    tok_junk_unknown,
    tok_junk_nested_arg,
    tok_junk_invalid_arg,
    tok_junk_unclosed_quote,
    tok_junk_unclosed_embedded,
  };
```

[back to toc](#table-of-content)

# token
```
struct token
{ 
  source_loc location;
  interned_string content;
  const token* chain; // macro invocation that produced this token
  token_type type;
  token_junk_type junk_type;
  
  std::string junk_message(systemtap_session& session) const;
  
  friend class parser;
  friend class lexer;
private:
  void make_junk (token_junk_type);
  token(): chain(0), type(tok_junk), junk_type(tok_junk_unknown) {}
  token(const token& other):
    location(other.location), content(other.content),
    chain(other.chain), type(other.type), junk_type(other.junk_type) {}
};
```

[back to toc](#table-of-content)

# macro_ctx
```
typedef enum { ctx_library, ctx_local } macro_ctx;
```

[back to toc](#table-of-content)

# macrodecl
```
struct macrodecl {
  const token* tok; // NB: macrodecl owns its token
  std::string name;
  std::vector<std::string> formal_args;
  std::vector<const token*> body;
  macro_ctx context;
  
  // Used for identifying subclasses that represent e.g. parameter bindings.
  virtual bool is_closure() { return false; }
  
  macrodecl () : tok(0), context(ctx_local) { }
  virtual ~macrodecl ();
};
```

[back to toc](#table-of-content)

# parse_flag
```
enum parse_flag
  {
    pf_guru = 1,
    pf_no_compatible = 2,
    pf_squash_errors = 4,
    pf_user_file = 8,
    pf_auto_path = 16, 
  };
```

[back to toc](#table-of-content)

# lexer
```
class lexer
{
public:
  bool ate_comment; // current token follows a comment
  bool ate_whitespace; // the most recent token followed whitespace
  bool saw_tokens; // the lexer found tokens (before preprocessing occurred)
  bool check_compatible; // whether to gate features on session.compatible

  token* scan ();
  lexer (istream&, const string&, systemtap_session&, bool);
  void set_current_file (stapfile* f);
  void set_current_token_chain (const token* tok);
  inline bool has_version (const char* v) const;

  unordered_set<interned_string> keywords;
  static unordered_set<string> atwords;
private:
  inline int input_get ();
  inline int input_peek (unsigned n=0);
  void input_put (const string&, const token*);
  string input_name;
  string input_contents; // NB: being a temporary, no need to interned_string optimize this object
  const char *input_pointer; // index into input_contents; NB: recompute if input_contents changed!
  const char *input_end;
  unsigned cursor_suspend_count;
  unsigned cursor_suspend_line;
  unsigned cursor_suspend_column;
  unsigned cursor_line;
  unsigned cursor_column;
  systemtap_session& session;
  stapfile* current_file;
  const token* current_token_chain;
};
```
this class was used to scan script files including xxx.stpm, xxx.stp

* lexer (istream&, const string&, systemtap_session&, bool)
  * read the whole content of the 'istream' into 'input_contents'
  * place 'input_pointer' and 'input_end' to the start and end position of 'input_contents' respectively
  * fill in 'keywords'. 'keywords' stores names of keywords of the language
  * fill in 'atwords'. 'atwords' stores names of pre-defined operators of the language that can be used to extract information of aggregate

* token* scan ()
  * based on current char and do corresponding action to gather token string
  * keyword take higher precedance over identifier

* ate_comment
  * indicate that whether current token follows a comment
  * it was used to check whether to auto-concatenate consecutive string tokens by skipping intermediate whitespace, if ever ate comment before current token, we should not concatenate consecutive string tokens.

* ate_whitespace
  * indicate that whether current token follows a comment or whitespaces
  * it was used to check whether to auto-concatenate consecutive identifier token and '*(wildcard)' operator token to generate the component of a probe point. If these tokens were not adjacent, do not concatenate them.

* saw_tokens
  * indicate whether the script file is really empty
  * if true, the script file actually has contents
  * if false, the script file is really empty

* cursor_suspend_count, cursor_suspend_line, cursor_suspend_column
  * only used while tokenizing
  * since '$#', '@#', '$1...$999', '@1...@999' would paste the command line arguments into the script content, cursor_suspend_count was used to store number of chars inserted into script content, cursor_suspend_line/cursor_suspend_column were used to store old line/column before inserted.

[back to toc](#table-of-content)

# parser
```
class parser
{
public:
  parser (systemtap_session& s, const string& n, istream& i, unsigned flags=0);
  ~parser ();

  stapfile* parse ();
  probe* parse_synthetic_probe (const token* chain);
  stapfile* parse_library_macros ();

private:
  typedef enum {
      PP_NONE,
      PP_KEEP_THEN,
      PP_SKIP_THEN,
      PP_KEEP_ELSE,
      PP_SKIP_ELSE,
  } pp_state_t;

  struct pp1_activation;

  struct pp_macrodecl : public macrodecl {
    pp1_activation* parent_act; // used for param bindings
    virtual bool is_closure() { return parent_act != 0; } 
    pp_macrodecl () : macrodecl(), parent_act(0) { }
  };

  systemtap_session& session;
  string input_name;
  lexer input;
  bool errs_as_warnings;
  bool privileged;
  bool user_file;
  bool auto_path;
  parse_context context;

  // preprocessing subordinate, first pass (macros)
  struct pp1_activation {
    const token* tok; 
    unsigned cursor; // position within macro body
    map<string, pp_macrodecl*> params;

    macrodecl* curr_macro;

    pp1_activation (const token* tok, macrodecl* curr_macro)
      : tok(tok), cursor(0), curr_macro(curr_macro) { }
    ~pp1_activation ();
  };

  map<string, macrodecl*> pp1_namespace;
  vector<pp1_activation*> pp1_state;
  const token* next_pp1 ();
  const token* scan_pp1 (bool ignore_macros);
  const token* slurp_pp1_param (vector<const token*>& param);
  const token* slurp_pp1_body (vector<const token*>& body);

  // preprocessing subordinate, final pass (conditionals)
  vector<pair<const token*, pp_state_t> > pp_state;
  const token* scan_pp ();
  const token* skip_pp ();

  // scanning state
  const token* next ();
  const token* peek ();

  // Advance past and throw away current token after peek () or next ().
  void swallow ();

  const token* systemtap_v_seen;
  const token* last_t; // the last value returned by peek() or next()
  const token* next_t; // lookahead token

  // expectations, these swallow the token
  void expect_known (token_type tt, string const & expected);
  void expect_unknown (token_type tt, interned_string & target);
  void expect_unknown2 (token_type tt1, token_type tt2, interned_string & target);

  // convenience forms, these also swallow the token
  void expect_op (string const & expected);
  interned_string expect_op_any (initializer_list<const char*> expected);
  void expect_kw (string const & expected);
  void expect_number (int64_t & expected);
  void expect_ident_or_keyword (interned_string & target);

  // convenience forms, which return true or false, these don't swallow token
  bool peek_op (string const & op);
  bool peek_kw (string const & kw);

  // convenience forms, which return the token
  const token* expect_kw_token (string const & expected);
  const token* expect_ident_or_atword (interned_string & target);

  void print_error (const parse_error& pe, bool errs_as_warnings = false);
  unsigned num_errors;

private: // nonterminals
  void parse_probe (vector<probe*>&, vector<probe_alias*>&);
  void parse_private (vector<vardecl*>&, vector<probe*>&,
                      string const&, vector<functiondecl*>&);
  void parse_global (vector<vardecl*>&, vector<probe*>&,
                     string const&);
  void do_parse_global (vector<vardecl*>&, vector<probe*>&,
                        string const&, const token*, bool);
  void parse_functiondecl (vector<functiondecl*>&, string const&);
  void do_parse_functiondecl (vector<functiondecl*>&, const token*,
                              string const&, bool);
  embeddedcode* parse_embeddedcode ();
  vector<probe_point*> parse_probe_points ();
  vector<probe_point*> parse_components ();
  vector<probe_point*> parse_component ();
  literal_string* consume_string_literals (const token*);
  literal_string* parse_literal_string ();
  literal* parse_literal ();
  block* parse_stmt_block ();
  try_block* parse_try_block ();
  statement* parse_statement ();
  if_statement* parse_if_statement ();
  for_loop* parse_for_loop ();
  for_loop* parse_while_loop ();
  foreach_loop* parse_foreach_loop ();
  expr_statement* parse_expr_statement ();
  return_statement* parse_return_statement ();
  delete_statement* parse_delete_statement ();
  next_statement* parse_next_statement ();
  break_statement* parse_break_statement ();
  continue_statement* parse_continue_statement ();
  indexable* parse_indexable ();
  const token *parse_hist_op_or_bare_name (hist_op *&hop, interned_string &name);
  target_symbol *parse_target_symbol ();
  cast_op *parse_cast_op ();
  atvar_op *parse_atvar_op ();
  expression* parse_entry_op (const token* t);
  expression* parse_defined_op (const token* t);
  expression* parse_const_op (const token* t);
  expression* parse_perf_op (const token* t);
  expression* parse_target_register (const token* t);
  expression* parse_target_deref (const token* t);
  expression* parse_expression ();
  expression* parse_assignment ();
  expression* parse_ternary ();
  expression* parse_logical_or ();
  expression* parse_logical_and ();
  expression* parse_boolean_or ();
  expression* parse_boolean_xor ();
  expression* parse_boolean_and ();
  expression* parse_array_in ();
  expression* parse_comparison_or_regex_query ();
  expression* parse_shift ();
  expression* parse_concatenation ();
  expression* parse_additive ();
  expression* parse_multiplicative ();
  expression* parse_unary ();
  expression* parse_crement ();
  expression* parse_dwarf_value ();
  expression* parse_value ();
  expression* parse_symbol ();

  bool peek_target_symbol_components ();
  void parse_target_symbol_components (target_symbol* e);
};
```

* stapfile* parse()
  * this function was used to parse .stp files
  * based on current token, take different actions to construct the syntax tree, and stores it into an instance of 'stapfile'
  * there are such main different components in the language: 
    * probe, probe definition, probe alias
      * parsed probes and probe aliases were stored in 'stapfile->probes' and 'stapfile->aliases'
    * private, what's this?
      * parsed probes, functions and global variables were stored in 'stapfile->probes', 'stapfile->functions' and 'stapfile->globals'
    * global, global variable definition
      * parsed probes and global variables were stored in 'stapfile->probes' and 'stapfile->globals'
    * function, auxiliary function definition
      * parsed functions were stored in 'stapfile->functions'
    * embedded C code
      * parsed embedded C code were stored in 'stapfile->embeds'
  * if error occured during parsing, it may try to eat tokens until keywords of 'probe', 'private', 'global', 'function' or '%{'(for embedded C code) occurs. This is called error recovery.

* void parser::parse_probe (vector<probe *> & probe_ret, vector<probe_alias *> & alias_ret)
  * parse concecutive probe points by 'parse_probe_points'
  * probe definition has the format:
    * probe PROBEPOINT [, PROBEPOINT] { [STMT ...] }
  * probe alias has two formats:
    * probe \<alias\> = \<probepoint\> { <prologue_stmts> }
    * probe \<alias\> += \<probepoint\> { <epilogue_stmts> }
  * if it is parsing a probe definition:
    * the 'probe' keyword token was stored in 'probe->tok'
    * the parsed probe points was stored in 'probe->locations'
    * the parsed probe stmt was stored in 'probe->body'
  * if it is parsing a probe alias:
    * 'probe_alias->epilogue' indicates whether the probe alias is prologue or epilogue
    * the 'probe' keyword token was stored in 'probe_alias->tok'
    * the parse alias names were stored in 'probe_alias->alias_names
    * the parsed probe points were stored in 'probe_alias->locations'
    * the parsed prologue or epilogue stmt was stored in 'probe_alias->body'

* vector<probe_point*> parser::parse_probe_points()
  * parse and expand components of a probe point by 'parse_components'
  * probe points were sperated by ','
  * if '}' or '{' or '=' or '+=' was meat, finished.

* vector<probe_point*> parser::parse_components()
  * parse each component of a probe point by 'parse_component', since brace expansion('{}') can produce multiple components of probe points, so 'parse_component' may return multiple components.
  * '?', '!', and probe point condition can only be placed after the last component of probe point
  * '?' means the probe point can be optional, if the probe point failed to expand, no error occurred.
  * '!' exclamation mark, what is this?
  * 'if (expression)' probe point condition, only the expression was matched, the probe piont would be triggered.
  * examples of probe point includes:
    * kernel.function("foo")
    * kernel.function("foo").return
    * module{"ext3"}.function("ext3_*")
    * kernel.function("no_such_function") ?
    * syscall.*
    * end
    * timer.ms(5000)
  * parsed components of a probe point was stored in 'probe_point->components'
  * 'probe_point->optional' indicates whether the probe point is optional
  * 'probe_point->sufficient' indicates whether the probe point was followed by '!'
  * 'probe_point->condition' stores the probe point condition.

* vector<probe_point*> parser::parse_component()
  * a component can be:
    * concatenated by concecutive identifier tokens and '*' operator tokens and keyword tokens(think about '.return')
    * or multiple probe points can be within brace '{}', and do brace expansion
  * 'probe_point::component->functor' stores the content of the component
  * 'probe_point::component->tok' points to the token of the component
  * 'probe_point::component->arg' stores the content of the literal string within '()' of the component

* block* parser::parse_stmt_block ()
  * 'block->statements' stores parsed statements
  * 'block->tok' stores the start token of the block which is '{' token

* statement* parser::parse_statement ()
  * kinds of statements include:
    * null statement, includes only one ';'
    * statement block, form is '{...}'
    * try block, form is 'try ...'
    * if statement, form is 'if ...'
    * for loop, form is 'for ...'
    * foreach loop, form is 'foreach ...'
    * while loop, form is 'while ...'
    * return statement, form is 'return ...'
    * delete statement, form is 'delete ...'
    * break statement, form is 'break ...'
    * continue statement, form is 'continue ...'
    * next statement, form is 'next ...'
    * expression statement, form is 'operator/identifier/number/string/embedded code ...'

* try_block* parser::parse_try_block ()
  * the form is: try {statements} catch (identifier) {statements}
  * or another form is: try {statements} catch {statements}
  * 'try_block->try_block' stores the statement block in the try clause
  * 'try_block->catch_error_var' stores the name of the identifier in the catch clause
  * 'try_block->catch_block' stores the statement block in the catch clause

* if_statement* parser::parse_if_statement ()
  * the form is: if (expression) statement [else statement]
  * 'if_statement->condition' stores the expression in the if clause
  * 'if_statement->thenblock' stores the statement in the then clause
  * 'if_statement->elseblock' stores the statement in the else clause

* for_loop* parser::parse_for_loop ()
  * the form is: for (expression statement; expression; expression statement) statement
  * 'for_loop->init' stores the expression statement in init clause
  * 'for_loop->cond' stores the expression in the condition clause
  * 'for_loop->incr' stores the expression statement in the incr clause
  * 'for_loop->block' store the statement in the loop body

* foreach_loop* parser::parse_foreach_loop ()
  * form1 is: foreach (VAR[+/-] in ARRAY) STMT
  * form2 is: foreach ([VAR1, VAR2, ...] in ARRAY) STMT
  * form3 is: foreach (VAR = [VAR1, VAR2, ...] in ARRAY) STMT
  * form4 is: foreach (VAR in ARRAY limit EXP) STMT


[back to toc](#table-of-content)
