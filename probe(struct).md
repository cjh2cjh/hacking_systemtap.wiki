# table of content
* [probe](#probe)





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
