# table of content
* targets
  * [all](#all)
  * [stapdyn](#stapdynEXEEXT)
  * [dynsdt](#dynsdtEXEEXT)
* [note](#note)

## all
* git_version.stamp
* all-am
  * Makefile
    * $(srcdir)/Makefile.in
    * $(top_builddir)/config.status
      * $(top_srcdir)/configure
  * [stapdyn$(EXEEXT)](#stapdynEXEEXT)
  * [dynsdt$(EXEEXT)](#dynsdtEXEEXT)
  * [stapdyn.8](#stapdyn8)

[back to toc](#table-of-content)

## stapdyn$(EXEEXT)
* stapdyn-stapdyn.$(OBJEXT)
  * stapdyn.cxx
* stapdyn-mutator.$(OBJEXT)
  * mutator.cxx
* stapdyn-mutatee.$(OBJEXT)
  * mutatee.cxx
* stapdyn-dynprobe.$(OBJEXT)
  * dynprobe.cxx
* stapdyn-dynutil.$(OBJEXT)
  * dynutil.cxx
* ../stapdyn-util.$(OBJEXT)
  * ../util.cxx

[back to toc](#table-of-content)

## dynsdt$(EXEEXT)
* dynsdt-dynsdt.$(OBJEXT)
  * dynsdt.cxx
* dynsdt-dynutil.$(OBJEXT)
  * dynutil.cxx
* ../dynsdt-util.$(OBJEXT)
  * ../util.cxx

[back to toc](#table-of-content)

# note
## srcdir
this variable's value equals to the src dir of the 'stapdyn' subdir

[back to toc](#table-of-content)

## top_srcdir
this variable's value equals to the top src dir

[back to toc](#table-of-content)

## top_builddir
this variable's value equals to the top build dir

[back to toc](#table-of-content)

## stapdyn.8
this file is in the 'stapdyn' src dir

[back to toc](#table-of-content)
