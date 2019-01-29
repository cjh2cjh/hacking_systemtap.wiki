This struct is used to store the parsed result of a .stp/.stpm file.

```
struct stapfile
{
  std::string name;
  std::vector<probe*> probes;
  std::vector<probe_alias*> aliases;
  std::vector<functiondecl*> functions;
  std::vector<vardecl*> globals;
  std::vector<embeddedcode*> embeds;
  interned_string file_contents;
  bool privileged;
  bool synthetic; // via parse_synthetic_*
  stapfile ():
    privileged (false), synthetic (false) {}
  void print (std::ostream& o) const;
};
```

* 'name', the name of the .stp/.stpm file.
* '[probes][probe]', all probes defined in the .stp/.stpm file.
* '[aliases][probe_alias]', all probe alias defined in the .stp/.stpm file.

[probe]: https://github.com/cjh2cjh/hacking_systemtap/wiki/probe(struct)#probe
[probe_alias]: https://github.com/cjh2cjh/hacking_systemtap/wiki/probe(struct)#probe_alias
