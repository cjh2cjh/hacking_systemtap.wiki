# table of content
* [source_loc](#source_loc)
* [parse_context](#parse_context)
* [token_type](#token_type)
* [token_junk_type](#token_junk_type)
* [token](#token)
* [macro_ctx](#macro_ctx)
* [macrodecl](#macrodecl)
* [parse_flag](#parse_flag)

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
