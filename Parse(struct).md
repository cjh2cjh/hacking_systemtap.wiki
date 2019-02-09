# table of content
* [source_loc](#source_loc)
* [token](#token)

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

# token
