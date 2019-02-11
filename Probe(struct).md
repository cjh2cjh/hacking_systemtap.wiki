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
