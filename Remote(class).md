# table of content
* [remote](#remote)
* [direct](#direct)

# remote
```
class remote {
  private:
    virtual int prepare() { return 0; }
    virtual int start() = 0;
    virtual int finish() = 0;

    virtual void prepare_poll(std::vector<pollfd>&) {}
    virtual void handle_poll(std::vector<pollfd>&) {}

  protected:
    systemtap_session* s;
    std::string prefix; // stap --remote-prefix
    std::string staprun_r_arg; // PR13354 data: remote_uri()/remote_idx()

    remote(systemtap_session& s): s(&s) {}

  public:
    static remote* create(systemtap_session& s, const std::string& uri, int idx);
    static int run(const std::vector<remote*>& remotes);

    systemtap_session* get_session() { return s; }

    virtual ~remote() {}
};
```

[back to toc](#table-of-content)

# direct
```
// loopback target for running locally
class direct : public remote {
  private:
    pid_t child;
    vector<string> args;
    direct(systemtap_session& s): remote(s), child(0) {}
    
    int start()
      { 
        args = make_run_command(*s); 
        if (! staprun_r_arg.empty()) // PR13354
          { 
            if (s->runtime_mode == systemtap_session::dyninst_runtime)
              args.insert(args.end(), {"_stp_dyninst_remote=" + staprun_r_arg});
            else if (s->runtime_mode == systemtap_session::kernel_runtime)
              args.insert(args.end(), { "-r", staprun_r_arg });
            // leave args empty for bpf_runtime
          }

        pid_t pid = stap_spawn (s->verbose, args);
        if (pid <= 0)
          return 1;
        child = pid;
        return 0;
      }

    int finish()
      {
        if (child <= 0)
          return 1;

        int ret = stap_waitpid(s->verbose, child);
        if (ret > 128)
          s->print_warning(_F("%s exited with signal: %d (%s)",
                              args.front().c_str(), ret - 128,
                              strsignal(ret - 128)));
        else if (ret > 0)
          s->print_warning(_F("%s exited with status: %d",
                              args.front().c_str(), ret));
        child = 0;
        return ret;
      }

  public:
    friend class remote;

    virtual ~direct() { finish(); }
};
```

[back to toc](#table-of-content)