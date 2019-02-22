# table of content
* targets
  * [all](#all)
  * [stap](#stapEXEEXT)
  * [stapvirt](#stapvirtexeext)
  * [stap-sign-module](#stap-sign-moduleEXEEXT)
  * [stap-serverd](#stap-serverdEXEEXT)
* [note](#note)

## all
* git_version.stamp
* config.h
  * stamp-h1
    * $(srcdir)/config.in
    * $(top_builddir)/config.status
      * $(top_srcdir)/configure
* all-recursive
  * all-am
    * Makefile
      * $(srcdir)/Makefile.in
      * $(top_builddir)/config.status
    * [stap$(EXEEXT)](#stapexeext)
    * [stapvirt$(EXEEXT)](#stapvirtexeext)
    * [stap-sign-module$(EXEEXT)](#stap-sign-moduleEXEEXT)
    * [stap-serverd$(EXEEXT)](#stap-serverdEXEEXT)
    * [stap-report](#stap-report)
    * dtrace
      * $(top_builddir)/config.status
      * $(srcdir)/dtrace.in
    * [stap-env](#stap-env)
    * [sdt_types.h](#sdt_typesh)
    * [includes/sys/sdt.h](#includessyssdth)
    * includes/sys/sdt-config.h
      * $(top_builddir)/config.status
      * $(top_srcdir)/includes/sys/sdt-config.h.in
    * config.h
    * all-local
      * example_index
        * $(EXAMPLE_SOURCE_DIR)/index.html
          * $(EXAMPLE_SOURCE_DIR)/*/*.meta
  * all in 'Makefile' in 'java' subdir
  * all in 'Makefile' in 'python' subdir
  * [all in 'Makefile' in 'stapdyn' subdir](https://github.com/cjh2cjh/hacking_systemtap/wiki/Targets-in-the-Makefile-within-stapdyn-subdir#all)
  * [all in 'Makefile' in 'staprun' subdir](https://github.com/cjh2cjh/hacking_systemtap/wiki/Targets-in-the-Makefile-within-staprun-subdir#all)
  * all in 'Makefile' in 'stapbpf' subdir
  * all in 'Makefile' in 'doc' subdir
  * all in 'Makefile' in 'man' subdir
  * all in 'Makefile' in 'po' subdir
  * all in 'Makefile' in 'httpd' subdir
  * all in 'Makefile' in 'stap-exporter' subdir

[back to toc](#table-of-content)

## stap$(EXEEXT)
* stap-main.$(OBJEXT)
  * main.cxx
* stap-session.$(OBJEXT)
  * session.cxx
* stap-parse.$(OBJEXT)
  * parse.cxx
* stap-staptree.$(OBJEXT)
  * staptree.cxx
* stap-elaborate.$(OBJEXT)
  * elaborate.cxx
* stap-translate.$(OBJEXT)
  * translate.cxx
* stap-tapsets.$(OBJEXT)
  * tapsets.cxx
* stap-buildrun.$(OBJEXT)
  * buildrun.cxx
* stap-loc2stap.$(OBJEXT)
  * loc2stap.cxx
* stap-hash.$(OBJEXT)
  * hash.cxx
* stap-mdfour.$(OBJEXT)
  * mdfour.cxx
* stap-cache.$(OBJEXT)
  * cache.cxx
* stap-util.$(OBJEXT)
  * util.cxx
* stap-coveragedb.$(OBJEXT)
  * coveragedb.cxx
* stap-dwarf_wrappers.$(OBJEXT)
  * dwarf_wrappers.cxx
* stap-tapset-been.$(OBJEXT)
  * tapset-been.cxx
* stap-tapset-procfs.$(OBJEXT)
  * tapset-procfs.cxx
* stap-tapset-timers.$(OBJEXT)
  * tapset-timers.cxx
* stap-tapset-netfilter.$(OBJEXT)
  * tapset-netfilter.cxx
* stap-tapset-perfmon.$(OBJEXT)
  * tapset-perfmon.cxx
* stap-tapset-mark.$(OBJEXT)
  * tapset-mark.cxx
* stap-tapset-itrace.$(OBJEXT)
  * tapset-itrace.cxx
* stap-tapset-utrace.$(OBJEXT)
  * tapset-utrace.cxx
* stap-task_finder.$(OBJEXT)
  * task_finder.cxx
* stap-dwflpp.$(OBJEXT)
  * dwflpp.cxx
* stap-rpm_finder.$(OBJEXT)
  * rpm_finder.cxx
* stap-setupdwfl.$(OBJEXT)
  * setupdwfl.cxx
* stap-remote.$(OBJEXT)
  * remote.cxx
* stap-privilege.$(OBJEXT)
  * privilege.cxx
* stap-cmdline.$(OBJEXT)
  * cmdline.cxx
* stap-tapset-dynprobe.$(OBJEXT)
  * tapset-dynprobe.cxx
* stap-tapset-method.$(OBJEXT)
  * tapset-method.cxx
* stap-translator-output.$(OBJEXT)
  * translator-output.cxx
* stap-stapregex.$(OBJEXT)
  * stapregex.cxx
* stap-stapregex-tree.$(OBJEXT)
  * stapregex-tree.cxx
* stap-stapregex-parse.$(OBJEXT)
  * stapregex-parse.cxx
* stap-stapregex-dfa.$(OBJEXT)
  * stapregex-dfa.cxx
* stap-stringtable.$(OBJEXT)
  * stringtable.cxx
* stap-tapset-python.$(OBJEXT)
  * tapset-python.cxx
* stap-bpf-base.$(OBJEXT)
  * bpf-base.cxx
* stap-bpf-bitset.$(OBJEXT)
  * bpf-bitset.cxx
* stap-bpf-translate.$(OBJEXT)
  * bpf-translate.cxx
* stap-bpf-opt.$(OBJEXT)
  * bpf-opt.cxx
* lib-elfutils/libdw.so

[back to toc](#table-of-content)

## stapvirt$(EXEEXT)
* stapvirt-stapvirt.$(OBJEXT)
  * stapvirt.c

[back to toc](#table-of-content)

## stap-sign-module$(EXEEXT)
* stap_sign_module-stap-sign-module.$(OBJEXT)
  * stap-sign-module.cxx
* stap_sign_module-nsscommon.$(OBJEXT)
  * nsscommon.cxx
* stap_sign_module-util.$(OBJEXT)
  * util.cxx

[back to toc](#table-of-content)

## stap-serverd$(EXEEXT)
* stap_serverd-stap-serverd.$(OBJEXT)
  * stap-serverd.cxx
* stap_serverd-cscommon.$(OBJEXT)
  * cscommon.cxx
* stap_serverd-util.$(OBJEXT)
  * util.cxx
* stap_serverd-privilege.$(OBJEXT)
  * privilege.cxx
* stap_serverd-nsscommon.$(OBJEXT)
  * nsscommon.cxx
* stap_serverd-cmdline.$(OBJEXT)
  * cmdline.cxx

[back to toc](#table-of-content)

# note
## stap-report
this file is in the src dir

## stap-env
this file is in the src dir

## sdt_types.h
this file is in the src dir

## includes/sys/sdt.h
this file is in the src dir

[back to toc](#table-of-content)
