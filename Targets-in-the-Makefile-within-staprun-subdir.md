# table of content
* targets
  * [all](#all)
  * [staprun](#staprunEXEEXT)
  * [stap-merge](#stap-mergeEXEEXT)
  * [stapsh](#stapshEXEEXT)
  * [stapio](#stapioEXEEXT)
* [note](#note)

## all
* git_version.stamp
* all-am
  * Makefile
    * $(srcdir)/Makefile.in
    * $(top_builddir)/config.status
      * $(top_srcdir)/configure
  * libstrfloctime.a
    * libstrfloctime_a-strfloctime.$(OBJEXT)
      * strfloctime.c
  * [staprun$(EXEEXT)](#staprunEXEEXT)
  * [stap-merge$(EXEEXT)](#stap-mergeEXEEXT)
  * [stapsh$(EXEEXT)](#stapshEXEEXT)
  * [stapio$(EXEEXT)](#stapioEXEEXT)
  * [staprun.8](#staprun8)

[back to toc](#table-of-content)

## staprun$(EXEEXT)
* staprun-staprun.$(OBJEXT)
  * staprun.c
* staprun-staprun_funcs.$(OBJEXT)
  * staprun_funcs.c
* staprun-ctl.$(OBJEXT)
  * ctl.c
* staprun-common.$(OBJEXT)
  * common.c
* ../staprun-privilege.$(OBJEXT)
  * ../privilege.cxx
* ../staprun-util.$(OBJEXT)
  * ../util.cxx
* staprun-modverify.$(OBJEXT)
  * modverify.c
* libstrfloctime.a

[back to toc](#table-of-content)

## stap-merge$(EXEEXT)
* stap_merge-stap_merge.$(OBJEXT)
  * stap_merge.c

[back to toc](#table-of-content)

## stapsh$(EXEEXT)
* stapsh-stapsh.$(OBJEXT)
  * stapsh.c

[back to toc](#table-of-content)

## stapio$(EXEEXT)
* stapio.$(OBJEXT)
  * stapio.c
* mainloop.$(OBJEXT)
  * mainloop.c
* common.$(OBJEXT)
  * common.c
* ctl.$(OBJEXT)
  * ctl.c
* relay.$(OBJEXT)
  * relay.c
* relay_old.$(OBJEXT)
  * relay_old.c
* monitor.$(OBJEXT)
  * monitor.c
* libstrfloctime.a

[back to toc](#table-of-content)

# note

## staprun.8
this file is the 'staprun' src dir

[back to toc](#table-of-content)