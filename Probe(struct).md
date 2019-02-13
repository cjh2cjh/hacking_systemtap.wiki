# table of content
* [semantic_error](#semantic_error)
* [exp_type](#exp_type)
* [exp_type_details](#exp_type_details)
* [exp_type_ptr](#exp_type_ptr)
* [visitable](#visitable)
* [expression](#expression)
* [literal](#literal)
* [literal_string](#literal_string)
* [literal_number](#literal_number)
* [embedded_expr](#embedded_expr)
* [binary_expression](#binary_expression)
* [unary_expression](#unary_expression)
* [pre_crement](#pre_crement)
* [post_crement](#post_crement)
* [logical_or_expr](#logical_or_expr)
* [logical_and_expr](#logical_and_expr)
* [array_in](#array_in)
* [regex_query](#regex_query)
* [compound_expression](#compound_expression)
* [comparison](#comparison)
* [concatenation](#concatenation)
* [ternary_expression](#ternary_expression)
* [assignment](#assignment)
* [indexable](#indexable)
* [symbol](#symbol)
* [target_register](#target_register)
* [target_deref](#target_deref)
* [target_bitfield](#target_bitfield)
* [target_symbol](#target_symbol)
* [cast_op](#cast_op)
* [autocast_op](#autocast_op)
* [atvar_op](#atvar_op)
* [defined_op](#defined_op)
* [entry_op](#entry_op)
* [perf_op](#perf_op)
* [arrayindex](#arrayindex)
* [functioncall](#functioncall)
* [print_format](#print_format)
* [stat_component_type](#stat_component_type)
* [stat_op](#stat_op)
* [histogram_type](#histogram_type)
* [hist_op](#hist_op)
* [symboldecl](#symboldecl)
* [vardecl](#vardecl)
* [probe](#probe)
* [probe_alias](#probe_alias)
* [probe_point](#probe_point)

# semantic_error
```
struct semantic_error: public std::runtime_error
{
  const token* tok1;
  const token* tok2;
  std::string errsrc;

  // Extra details to explain the error or provide alternatives to the user.
  // Each one printed after the main error message and tokens aligned on
  // separate lines. Just push_back anything you want that better explains
  // the error to the user (not meant for extra verbose developer messages).
  std::vector<std::string> details;

  ~semantic_error () throw ()
    {
      if (chain)
        delete chain;
    }

  semantic_error (const std::string& src, const std::string& msg, const token* t1=0):
    runtime_error (msg), tok1 (t1), tok2 (0), errsrc (src), chain (0) {}

  semantic_error (const std::string& src, const std::string& msg, const token* t1,
                  const token* t2, const semantic_error* chn=0):
      runtime_error (msg), tok1 (t1), tok2 (t2), errsrc (src), chain (0)
    {
      if (chn)
        set_chain(*chn);
    }

  /* override copy-ctor to deep-copy chain */
  semantic_error (const semantic_error& other):
      runtime_error(other), tok1(other.tok1), tok2(other.tok2),
      errsrc(other.errsrc), details(other.details), chain (0)
    {
      if (other.chain)
        set_chain(*other.chain);
    }

  std::string errsrc_chain(void) const
    {
      return errsrc + (chain ? "|" + chain->errsrc_chain() : "");
    }

  semantic_error& set_chain(const semantic_error& new_chain)
    {
      if (chain)
        delete chain;
      chain = new semantic_error(new_chain);
      return *this;
    }

  const semantic_error* get_chain(void) const
    {
      return chain;
    }

private:
  const semantic_error* chain;
};
```

[back to toc](#table-of-content)

# exp_type
```
enum exp_type
  {
    pe_unknown,
    pe_long,   // int64_t
    pe_string, // std::string
    pe_stats
  };
```

[back to toc](#table-of-content)

# exp_type_details
```
struct exp_type_details
{
  virtual ~exp_type_details () {};

  // A process-wide unique identifier; probably a pointer.
  virtual uintptr_t id () const = 0;
  bool operator==(const exp_type_details& other) const
    { return id () == other.id (); }
  bool operator!=(const exp_type_details& other) const
    { return !(*this == other); }

  // Expand this autocast_op into a function call
  virtual bool expandable() const = 0;
  virtual functioncall *expand(autocast_op* e, bool lvalue) = 0;
};
```

[back to toc](#table-of-content)

# exp_type_ptr
```
typedef std::shared_ptr<exp_type_details> exp_type_ptr;
```

[back to toc](#table-of-content)

# visitable
```
struct visitable
{
  virtual ~visitable ();
};
```

[back to toc](#table-of-content)

# expression
```
struct expression : public visitable
{
  exp_type type;
  exp_type_ptr type_details;
  const token* tok;
  expression ();
  virtual ~expression ();
  // NB: this pretty-printer function must generate such text that
  // allows distinguishing operationally-different instances.  During
  // stap -p2/-p3, function bodies with identical pretty-printed
  // bodies may be duplicate-eliminated.  So print any relevant member
  // variables somehow.
  virtual void print (std::ostream& o) const = 0;
  virtual void visit (visitor* u) = 0;
  virtual bool is_symbol(symbol *& sym_out);
};
```

[back to toc](#table-of-content)

# literal
```
struct literal: public expression
{
};
```

[back to toc](#table-of-content)

# literal_string
```
struct literal_string: public literal
{
  interned_string value;
  literal_string (interned_string v);
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# literal_number
```
struct literal_number: public literal
{
  int64_t value;
  bool print_hex;
  literal_number (int64_t v, bool hex=false);
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# embedded_expr
```
struct embedded_expr: public expression
{
  interned_string code;
  bool tagged_p (const char *tag) const;
  bool tagged_p (const interned_string& tag) const;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# binary_expression
```
struct binary_expression: public expression
{
  expression* left;
  interned_string op;
  expression* right;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# unary_expression
```
struct unary_expression: public expression
{
  interned_string op;
  expression* operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# pre_crement
```
struct pre_crement: public unary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# post_crement
```
struct post_crement: public unary_expression
{
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# logical_or_expr
```
struct logical_or_expr: public binary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# logical_and_expr
```
struct logical_and_expr: public binary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# array_in
```
struct array_in: public expression
{
  arrayindex* operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# regex_query
```
struct regex_query: public expression
{
  expression* left;
  interned_string op;
  literal_string* right;
  void visit (visitor* u);
  void print (std::ostream& o) const;
};
```

[back to toc](#table-of-content)

# compound_expression
```
struct compound_expression: public binary_expression
{
  compound_expression() { op = ","; }
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# comparison
```
struct comparison: public binary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# concatenation
```
struct concatenation: public binary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# ternary_expression
```
struct ternary_expression: public expression
{
  expression* cond;
  expression* truevalue;
  expression* falsevalue;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# assignment
```
struct assignment: public binary_expression
{
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# indexable
```
struct indexable : public expression
{
  // This is a helper class which, type-wise, acts as a disjoint union
  // of symbols and histograms. You can ask it whether it's a
  // histogram or a symbol, and downcast accordingly.
  virtual bool is_symbol(symbol *& sym_out);
  virtual bool is_hist_op(hist_op *& hist_out);
  virtual ~indexable() {}
};
```

[back to toc](#table-of-content)

# symbol
```
struct symbol: public indexable
{
  interned_string name;
  vardecl *referent;
  symbol ();
  void print (std::ostream& o) const;
  void visit (visitor* u);
  // overrides of type 'indexable'
  bool is_symbol(symbol *& sym_out);
};
```

[back to toc](#table-of-content)

# target_register
```
struct target_register: public expression
{
  unsigned regno;
  bool userspace_p;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# target_deref
```
struct target_deref: public expression
{
  expression* addr;
  unsigned size;
  bool signed_p;
  bool userspace_p;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# target_bitfield
```
struct target_bitfield: public expression
{
  expression* base;
  unsigned offset;
  unsigned size;
  bool signed_p;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# target_symbol
```
struct target_symbol: public expression
{
  enum component_type
    {
      comp_struct_member,
      comp_literal_array_index,
      comp_expression_array_index,
      comp_pretty_print, // must be final
    };

  struct component
    {
      const token* tok;
      component_type type;
      std::string member; // comp_struct_member, comp_pretty_print
      int64_t num_index; // comp_literal_array_index
      expression* expr_index; // comp_expression_array_index

      component(const token* t, const std::string& m, bool pprint=false):
        tok(t),
        type(pprint ? comp_pretty_print : comp_struct_member),
        member(m), num_index(0), expr_index(0)
      {}
      component(const token* t, int64_t n):
        tok(t), type(comp_literal_array_index), num_index(n),
        expr_index(0) {}
      component(const token* t, expression* e):
        tok(t), type(comp_expression_array_index), num_index(0),
         expr_index(e) {}
      void print (std::ostream& o) const;
    };

  interned_string name;
  bool addressof;
  bool synthetic;
  std::vector<component> components;
  semantic_error* saved_conversion_error; // hand-made linked list
  target_symbol(): addressof(false), synthetic(false), saved_conversion_error (0) {}
  virtual std::string sym_name ();
  void chain (const semantic_error& er);
  void print (std::ostream& o) const;
  void visit (visitor* u);
  void visit_components (visitor* u);
  void visit_components (update_visitor* u);
  void assert_no_components(const std::string& tapset, bool pretty_ok=false);
  size_t pretty_print_depth () const;
  bool check_pretty_print (bool lvalue=false) const;
};
```

[back to toc](#table-of-content)

# cast_op
```
struct cast_op: public target_symbol
{
  expression *operand;
  interned_string type_name, module;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# autocast_op
```
struct autocast_op: public target_symbol
{
  expression *operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# atvar_op
```
struct atvar_op: public target_symbol
{
  interned_string target_name, cu_name, module;
  virtual std::string sym_name ();
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# defined_op
```
struct defined_op: public expression
{
  expression *operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# entry_op
```
struct entry_op: public expression
{
  expression *operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# perf_op
```
struct perf_op: public expression
{
  literal_string *operand;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# arrayindex
```
struct arrayindex: public expression
{
  std::vector<expression*> indexes;
  indexable *base;
  arrayindex ();
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# functioncall
```
struct functioncall: public expression
{
  interned_string function;
  std::vector<expression*> args;
  std::vector<functiondecl*> referents;
  functioncall ();
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# print_format
```
struct print_format: public expression
{
  bool print_to_stream;
  bool print_with_format;
  bool print_with_delim;
  bool print_with_newline;
  bool print_char;

  // XXX match runtime/vsprintf.c's print_flag
  // ... for use with number() & number_size()
  enum format_flag
    {
      fmt_flag_zeropad = 1,
      fmt_flag_sign = 2,
      fmt_flag_plus = 4,
      fmt_flag_space = 8,
      fmt_flag_left = 16,
      fmt_flag_special = 32,
      fmt_flag_large = 64,
    };

  enum conversion_type
    {
      conv_unspecified,
      conv_pointer,
      conv_number,
      conv_string,
      conv_char,
      conv_memory,
      conv_memory_hex,
      conv_literal,
      conv_binary
    };

  enum width_type
    {
      width_unspecified,
      width_static,
      width_dynamic
    };

  enum precision_type
    {
      prec_unspecified,
      prec_static,
      prec_dynamic
    };

  struct format_component
  {
    unsigned base;
    unsigned width;
    unsigned precision;
    unsigned flags : 8;
    width_type widthtype : 8;
    precision_type prectype : 8;
    conversion_type type : 8;
    interned_string literal_string;
    bool is_empty() const
    {
      return flags == 0
    && widthtype == width_unspecified
    && prectype == prec_unspecified
    && type == conv_unspecified
    && literal_string.empty();
    }
    void clear()
    {
      base = 0;
      flags = 0;
      width = 0;
      widthtype = width_unspecified;
      precision = 0;
      prectype = prec_unspecified;
      type = conv_unspecified;
      literal_string.clear();
    }
    format_component() { clear(); }
    inline void set_flag(format_flag f) { flags |= f; }
    inline bool test_flag(format_flag f) const { return flags & f; }
  };

  std::string raw_components;
  std::vector<format_component> components;
  interned_string delimiter;
  std::vector<expression*> args;
  hist_op *hist;
  bool tag;

  static std::string components_to_string(std::vector<format_component> const & components);
  static std::vector<format_component> string_to_components(std::string const & str);
  static print_format* create(const token *t, const char *n = NULL);

  void print (std::ostream& o) const;
  void visit (visitor* u);

private:
  interned_string print_format_type;
  print_format(bool stream, bool format, bool delim, bool newline, bool _char, interned_string type):
    print_to_stream(stream), print_with_format(format),
    print_with_delim(delim), print_with_newline(newline),
    print_char(_char), hist(NULL), tag(false), print_format_type(type)
  {}
};
```

[back to toc](#table-of-content)

# stat_component_type
```
enum stat_component_type
  {
    sc_average,
    sc_count,
    sc_sum,
    sc_min,
    sc_max,
    sc_none,
    sc_variance,
  };
```

[back to toc](#table-of-content)

# stat_op
```
struct stat_op: public expression
{
  stat_component_type ctype;
  expression* stat;
  std::vector<int64_t> params;
  void print (std::ostream& o) const;
  void visit (visitor* u);
};
```

[back to toc](#table-of-content)

# histogram_type
```
enum histogram_type
  {
    hist_linear,
    hist_log
  };
```

[back to toc](#table-of-content)

# hist_op
```
struct hist_op: public indexable
{
  histogram_type htype;
  expression* stat;
  std::vector<int64_t> params;
  void print (std::ostream& o) const;
  void visit (visitor* u);
  // overrides of type 'indexable'
  bool is_hist_op(hist_op *& hist_out);
};
```

[back to toc](#table-of-content)

# symboldecl
```
struct symboldecl // unique object per (possibly implicit)
          // symbol declaration
{
  const token* tok;
  const token* systemtap_v_conditional; //checking systemtap compatibility
  interned_string name; // mangled name
  interned_string unmangled_name;
  exp_type type;
  exp_type_ptr type_details;
  symboldecl ();
  virtual ~symboldecl ();
  virtual void print (std::ostream &o) const = 0;
  virtual void printsig (std::ostream &o) const = 0;
};

```

[back to toc](#table-of-content)

# vardecl
```
struct vardecl: public symboldecl
{
  void print (std::ostream& o) const;
  void printsig (std::ostream& o) const;
  vardecl ();
  void set_arity (int arity, const token* t);
  bool compatible_arity (int a);
  const token* arity_tok; // site where arity was first resolved
  int arity; // -1: unknown; 0: scalar; >0: array
  int maxsize; // upperbound on size for arrays
  std::vector<exp_type> index_types; // for arrays only
  literal *init; // for global scalars only
  bool synthetic; // for probe locals only, don't init on entry
  bool wrap;
  bool char_ptr_arg; // set in ::emit_common_header(), only used if a formal_arg
};
```

[back to toc](#table-of-content)

# probe
This struct is used to present a probe.
```
struct probe
{
  static unsigned last_probeidx;

  std::vector<probe_point*> locations; 
  statement* body; 
  struct probe* base;
  const token* tok;
  const token* systemtap_v_conditional; //checking systemtap compatibility                    
  std::vector<vardecl*> locals;
  std::vector<vardecl*> unused_locals;                                                        
  bool privileged; 
  bool synthetic;                                                                             
  unsigned id;

  probe ();                                                                                   
  probe (probe* p, probe_point *l);                                                           
  void print (std::ostream& o) const;                                                         
  std::string name () const;
  virtual void printsig (std::ostream &o) const;                                              
  virtual void collect_derivation_chain (std::vector<probe*> &probes_list) const;             
  virtual void collect_derivation_pp_chain (std::vector<probe_point*> &) const;               
  virtual const probe_alias *get_alias () const { return 0; }                                 
  virtual probe_point *get_alias_loc () const { return 0; }                                   
  virtual ~probe() {} 

private:                                                                                      

  probe (const probe&);
  probe& operator = (const probe&);                                                           
};
```

[back to toc](#table-of-content)

# probe_alias
It represents another name of a probe.
```
struct probe_alias: public probe
{
  probe_alias(std::vector<probe_point*> const & aliases);
  std::vector<probe_point*> alias_names;
  virtual void printsig (std::ostream &o) const;
  bool epilogue_style;
};
```

[back to toc](#table-of-content)

# probe_point
```
struct probe_point
{
  struct component // XXX: sort of a restricted functioncall
  {
    interned_string functor;
    literal* arg; // optional
    bool from_glob;
    component ();
    const token* tok; // points to component's functor
    component(interned_string f, literal *a=NULL, bool from_glob=false);
  };
  std::vector<component*> components;
  bool optional;
  bool sufficient;
  bool well_formed; // used in derived_probe::script_location()
  expression* condition;
  std::string auto_path;
  void print (std::ostream& o, bool print_extras=true) const;
  probe_point ();
  probe_point(const probe_point& pp); 
  probe_point(std::vector<component*> const & comps);
  std::string str(bool print_extras=true) const;
  bool from_globby_comp(const std::string& comp);
};
```

[back to toc](#table-of-content)
