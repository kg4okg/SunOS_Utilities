# $Header: Makefile.SH,v 3.0 89/10/18 15:06:43 lwall Locked $
#
# $Log:	Makefile.SH,v $
# Revision 3.0  89/10/18  15:06:43  lwall
# 3.0 baseline
# 

CC = cc
bin = /usr/local/bin
privlib = /usr/local/lib/perl
mansrc = /usr/man/mann
manext = n
CFLAGS =  -O 
LDFLAGS = 
SMALL = 
LARGE =  
mallocsrc = malloc.c
mallocobj = malloc.o
SLN = ln -s

libs =  -lm -ldbm   

public = perl taintperl 

private = 

MAKE = make

manpages = perl.man

util =

sh = Makefile.SH makedepend.SH

h1 = EXTERN.h INTERN.h arg.h array.h cmd.h config.h form.h handy.h
h2 = hash.h perl.h regcomp.h regexp.h spat.h stab.h str.h util.h

h = $(h1) $(h2)

c1 = array.c cmd.c cons.c consarg.c doarg.c doio.c dolist.c dump.c
c2 = eval.c form.c hash.c $(mallocsrc) perly.c regcomp.c regexec.c
c3 = stab.c str.c toke.c util.c

c = $(c1) $(c2) $(c3)

obj1 = array.o cmd.o cons.o consarg.o doarg.o doio.o dolist.o dump.o
obj2 = eval.o form.o hash.o $(mallocobj) perly.o regcomp.o regexec.o
obj3 = stab.o str.o toke.o util.o

obj = $(obj1) $(obj2) $(obj3)

tobj1 = tarray.o tcmd.o tcons.o tconsarg.o tdoarg.o tdoio.o tdolist.o tdump.o
tobj2 = teval.o tform.o thash.o $(mallocobj) tregcomp.o tregexec.o
tobj3 = tstab.o tstr.o ttoke.o tutil.o

tobj = $(tobj1) $(tobj2) $(tobj3)

lintflags = -hbvxac

addedbyconf = Makefile.old bsd eunice filexp loc pdp11 usg v7

# grrr
SHELL = /bin/sh

.c.o:
	$(CC) -c $(CFLAGS) $(LARGE) $*.c

all: $(public) $(private) $(util) perl.man x2p/all
	touch all

x2p/all:
	cd x2p; $(MAKE) all

# This is the standard version that contains no "taint" checks and is
# used for all scripts that aren't set-id or running under something set-id.

perl: perl.o $(obj)
	$(CC) $(LARGE) $(LDFLAGS) $(obj) perl.o $(libs) -o perl

# This version, if specified in Configure, does ONLY those scripts which need
# set-id emulation.  Suidperl must be setuid root.  It contains the "taint"
# checks as well as the special code to validate that the script in question
# has been invoked correctly.

suidperl: tperl.o sperly.o $(tobj)
	$(CC) $(LARGE) $(LDFLAGS) sperly.o $(tobj) tperl.o $(libs) -o suidperl

# This version interprets scripts that are already set-id either via a wrapper
# or through the kernel allowing set-id scripts (bad idea).  Taintperl must
# NOT be setuid to root or anything else.  The only difference between it
# and normal perl is the presence of the "taint" checks.

taintperl: tperl.o tperly.o $(tobj)
	$(CC) $(LARGE) $(LDFLAGS) tperly.o $(tobj) tperl.o $(libs) -o taintperl

# Replicating all this junk is yucky, but I don't see a portable way to fix it.

tperl.o: perl.c perly.h perl.h EXTERN.h regexp.h util.h INTERN.h handy.h \
    config.h stab.h
	/bin/rm -f tperl.c
	$(SLN) perl.c tperl.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tperl.c
	/bin/rm -f tperl.c

tperly.o: perly.c
	/bin/rm -f tperly.c
	$(SLN) perly.c tperly.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tperly.c
	/bin/rm -f tperly.c

sperly.o: perly.c perl.h handy.h perly.h patchlevel.h
	/bin/rm -f sperly.c
	$(SLN) perly.c sperly.c
	$(CC) -c -DTAINT -DIAMSUID $(CFLAGS) $(LARGE) sperly.c
	/bin/rm -f sperly.c

tarray.o: array.c
	/bin/rm -f tarray.c
	$(SLN) array.c tarray.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tarray.c
	/bin/rm -f tarray.c

tcmd.o: cmd.c
	/bin/rm -f tcmd.c
	$(SLN) cmd.c tcmd.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tcmd.c
	/bin/rm -f tcmd.c

tcons.o: cons.c
	/bin/rm -f tcons.c
	$(SLN) cons.c tcons.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tcons.c
	/bin/rm -f tcons.c

tconsarg.o: consarg.c
	/bin/rm -f tconsarg.c
	$(SLN) consarg.c tconsarg.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tconsarg.c
	/bin/rm -f tconsarg.c

tdoarg.o: doarg.c
	/bin/rm -f tdoarg.c
	$(SLN) doarg.c tdoarg.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tdoarg.c
	/bin/rm -f tdoarg.c

tdoio.o: doio.c
	/bin/rm -f tdoio.c
	$(SLN) doio.c tdoio.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tdoio.c
	/bin/rm -f tdoio.c

tdolist.o: dolist.c
	/bin/rm -f tdolist.c
	$(SLN) dolist.c tdolist.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tdolist.c
	/bin/rm -f tdolist.c

tdump.o: dump.c
	/bin/rm -f tdump.c
	$(SLN) dump.c tdump.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tdump.c
	/bin/rm -f tdump.c

teval.o: eval.c
	/bin/rm -f teval.c
	$(SLN) eval.c teval.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) teval.c
	/bin/rm -f teval.c

tform.o: form.c
	/bin/rm -f tform.c
	$(SLN) form.c tform.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tform.c
	/bin/rm -f tform.c

thash.o: hash.c
	/bin/rm -f thash.c
	$(SLN) hash.c thash.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) thash.c
	/bin/rm -f thash.c

tregcomp.o: regcomp.c
	/bin/rm -f tregcomp.c
	$(SLN) regcomp.c tregcomp.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tregcomp.c
	/bin/rm -f tregcomp.c

tregexec.o: regexec.c
	/bin/rm -f tregexec.c
	$(SLN) regexec.c tregexec.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tregexec.c
	/bin/rm -f tregexec.c

tstab.o: stab.c
	/bin/rm -f tstab.c
	$(SLN) stab.c tstab.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tstab.c
	/bin/rm -f tstab.c

tstr.o: str.c
	/bin/rm -f tstr.c
	$(SLN) str.c tstr.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tstr.c
	/bin/rm -f tstr.c

ttoke.o: toke.c
	/bin/rm -f ttoke.c
	$(SLN) toke.c ttoke.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) ttoke.c
	/bin/rm -f ttoke.c

tutil.o: util.c
	/bin/rm -f tutil.c
	$(SLN) util.c tutil.c
	$(CC) -c -DTAINT $(CFLAGS) $(LARGE) tutil.c
	/bin/rm -f tutil.c

perl.c perly.h: perl.y
	@ echo Expect 25 shift/reduce errors...
	yacc -d perl.y
	mv y.tab.c perl.c
	mv y.tab.h perly.h

perl.o: perl.c perly.h perl.h EXTERN.h regexp.h util.h INTERN.h handy.h \
    config.h arg.h stab.h
	$(CC) -c $(CFLAGS) $(LARGE) perl.c

perl.man: perl.man.1 perl.man.2 perl.man.3 perl.man.4 patchlevel.h perl
	./perl  -e '($$r,$$p)=$$]=~/(\d+\.\d+).*\n\D*(\d+)/;' \
		-e 'print ".ds RP Release $$r Patchlevel $$p\n";' >perl.man
	cat perl.man.[1-4] >>perl.man

install: all
# won't work with csh
	export PATH || exit 1
	- rm -f $(bin)/perl.old $(bin)/suidperl $(bin)/taintperl
	- mv $(bin)/perl $(bin)/perl.old 2>/dev/null
	- if test `pwd` != $(bin); then cp $(public) $(bin); fi
	- cd $(bin); \
for pub in $(public); do \
chmod +x `basename $$pub`; \
done
	- chmod 755 $(bin)/taintperl 2>/dev/null
	- test $(bin) = /usr/bin || rm -f /usr/bin/perl
	- test $(bin) = /usr/bin || $(SLN) $(bin)/perl /usr/bin || cp $(bin)/perl /usr/bin
	- sh ./makedir $(privlib)
	- \
if test `pwd` != $(privlib); then \
cp $(private) lib/*.pl $(privlib); \
fi
#	cd $(privlib); \
#for priv in $(private); do \
#chmod +x `basename $$priv`; \
#done
	- if test `pwd` != $(mansrc); then \
for page in $(manpages); do \
cp $$page $(mansrc)/`basename $$page .man`.$(manext); \
done; \
fi
	cd x2p; $(MAKE) install

clean:
	rm -f *.o all perl taintperl perl.man
	cd x2p; $(MAKE) clean

realclean:
	cd x2p; $(MAKE) realclean
	rm -f perl *.orig */*.orig *~ */*~ *.o core $(addedbyconf) perl.man
	rm -f perl.c perly.h t/perl Makefile config.h makedepend makedir
	rm -f x2p/Makefile

# The following lint has practically everything turned on.  Unfortunately,
# you have to wade through a lot of mumbo jumbo that can't be suppressed.
# If the source file has a /*NOSTRICT*/ somewhere, ignore the lint message
# for that spot.

lint: perl.c $(c)
	lint $(lintflags) $(defs) perl.c $(c) > perl.fuzz

depend: makedepend
	- test -f perly.h || cp /dev/null perly.h
	./makedepend
	- test -s perly.h || /bin/rm -f perly.h
	cd x2p; $(MAKE) depend

test: perl
	- chmod +x t/TEST t/base.* t/comp.* t/cmd.* t/io.* t/op.*; \
	cd t && (rm -f perl; $(SLN) ../perl .) && ./perl TEST

clist:
	echo $(c) | tr ' ' '\012' >.clist

hlist:
	echo $(h) | tr ' ' '\012' >.hlist

shlist:
	echo $(sh) | tr ' ' '\012' >.shlist

# AUTOMATICALLY GENERATED MAKE DEPENDENCIES--PUT NOTHING BELOW THIS LINE
# If this runs make out of memory, delete /usr/include lines.
array.o: /usr/include/ctype.h
array.o: /usr/include/dirent.h
array.o: /usr/include/machine/devaddr.h
array.o: /usr/include/machine/param.h
array.o: /usr/include/machine/setjmp.h
array.o: /usr/include/ndbm.h
array.o: /usr/include/setjmp.h
array.o: /usr/include/stdio.h
array.o: /usr/include/sys/dirent.h
array.o: /usr/include/sys/filio.h
array.o: /usr/include/sys/ioccom.h
array.o: /usr/include/sys/ioctl.h
array.o: /usr/include/sys/param.h
array.o: /usr/include/sys/signal.h
array.o: /usr/include/sys/sockio.h
array.o: /usr/include/sys/stat.h
array.o: /usr/include/sys/stdtypes.h
array.o: /usr/include/sys/sysmacros.h
array.o: /usr/include/sys/time.h
array.o: /usr/include/sys/times.h
array.o: /usr/include/sys/ttold.h
array.o: /usr/include/sys/ttychars.h
array.o: /usr/include/sys/ttycom.h
array.o: /usr/include/sys/ttydev.h
array.o: /usr/include/sys/types.h
array.o: /usr/include/time.h
array.o: /usr/include/vm/faultcode.h
array.o: EXTERN.h
array.o: arg.h
array.o: array.c
array.o: array.h
array.o: cmd.h
array.o: config.h
array.o: form.h
array.o: handy.h
array.o: hash.h
array.o: perl.h
array.o: regexp.h
array.o: spat.h
array.o: stab.h
array.o: str.h
array.o: util.h
cmd.o: /usr/include/ctype.h
cmd.o: /usr/include/dirent.h
cmd.o: /usr/include/machine/devaddr.h
cmd.o: /usr/include/machine/param.h
cmd.o: /usr/include/machine/setjmp.h
cmd.o: /usr/include/ndbm.h
cmd.o: /usr/include/setjmp.h
cmd.o: /usr/include/stdio.h
cmd.o: /usr/include/sys/dirent.h
cmd.o: /usr/include/sys/filio.h
cmd.o: /usr/include/sys/ioccom.h
cmd.o: /usr/include/sys/ioctl.h
cmd.o: /usr/include/sys/param.h
cmd.o: /usr/include/sys/signal.h
cmd.o: /usr/include/sys/sockio.h
cmd.o: /usr/include/sys/stat.h
cmd.o: /usr/include/sys/stdtypes.h
cmd.o: /usr/include/sys/sysmacros.h
cmd.o: /usr/include/sys/time.h
cmd.o: /usr/include/sys/times.h
cmd.o: /usr/include/sys/ttold.h
cmd.o: /usr/include/sys/ttychars.h
cmd.o: /usr/include/sys/ttycom.h
cmd.o: /usr/include/sys/ttydev.h
cmd.o: /usr/include/sys/types.h
cmd.o: /usr/include/time.h
cmd.o: /usr/include/varargs.h
cmd.o: /usr/include/vm/faultcode.h
cmd.o: EXTERN.h
cmd.o: arg.h
cmd.o: array.h
cmd.o: cmd.c
cmd.o: cmd.h
cmd.o: config.h
cmd.o: form.h
cmd.o: handy.h
cmd.o: hash.h
cmd.o: perl.h
cmd.o: regexp.h
cmd.o: spat.h
cmd.o: stab.h
cmd.o: str.h
cmd.o: util.h
cons.o: /usr/include/ctype.h
cons.o: /usr/include/dirent.h
cons.o: /usr/include/machine/devaddr.h
cons.o: /usr/include/machine/param.h
cons.o: /usr/include/machine/setjmp.h
cons.o: /usr/include/ndbm.h
cons.o: /usr/include/setjmp.h
cons.o: /usr/include/stdio.h
cons.o: /usr/include/sys/dirent.h
cons.o: /usr/include/sys/filio.h
cons.o: /usr/include/sys/ioccom.h
cons.o: /usr/include/sys/ioctl.h
cons.o: /usr/include/sys/param.h
cons.o: /usr/include/sys/signal.h
cons.o: /usr/include/sys/sockio.h
cons.o: /usr/include/sys/stat.h
cons.o: /usr/include/sys/stdtypes.h
cons.o: /usr/include/sys/sysmacros.h
cons.o: /usr/include/sys/time.h
cons.o: /usr/include/sys/times.h
cons.o: /usr/include/sys/ttold.h
cons.o: /usr/include/sys/ttychars.h
cons.o: /usr/include/sys/ttycom.h
cons.o: /usr/include/sys/ttydev.h
cons.o: /usr/include/sys/types.h
cons.o: /usr/include/time.h
cons.o: /usr/include/vm/faultcode.h
cons.o: EXTERN.h
cons.o: arg.h
cons.o: array.h
cons.o: cmd.h
cons.o: config.h
cons.o: cons.c
cons.o: form.h
cons.o: handy.h
cons.o: hash.h
cons.o: perl.h
cons.o: perly.h
cons.o: regexp.h
cons.o: spat.h
cons.o: stab.h
cons.o: str.h
cons.o: util.h
consarg.o: /usr/include/ctype.h
consarg.o: /usr/include/dirent.h
consarg.o: /usr/include/machine/devaddr.h
consarg.o: /usr/include/machine/param.h
consarg.o: /usr/include/machine/setjmp.h
consarg.o: /usr/include/ndbm.h
consarg.o: /usr/include/setjmp.h
consarg.o: /usr/include/stdio.h
consarg.o: /usr/include/sys/dirent.h
consarg.o: /usr/include/sys/filio.h
consarg.o: /usr/include/sys/ioccom.h
consarg.o: /usr/include/sys/ioctl.h
consarg.o: /usr/include/sys/param.h
consarg.o: /usr/include/sys/signal.h
consarg.o: /usr/include/sys/sockio.h
consarg.o: /usr/include/sys/stat.h
consarg.o: /usr/include/sys/stdtypes.h
consarg.o: /usr/include/sys/sysmacros.h
consarg.o: /usr/include/sys/time.h
consarg.o: /usr/include/sys/times.h
consarg.o: /usr/include/sys/ttold.h
consarg.o: /usr/include/sys/ttychars.h
consarg.o: /usr/include/sys/ttycom.h
consarg.o: /usr/include/sys/ttydev.h
consarg.o: /usr/include/sys/types.h
consarg.o: /usr/include/time.h
consarg.o: /usr/include/vm/faultcode.h
consarg.o: EXTERN.h
consarg.o: arg.h
consarg.o: array.h
consarg.o: cmd.h
consarg.o: config.h
consarg.o: consarg.c
consarg.o: form.h
consarg.o: handy.h
consarg.o: hash.h
consarg.o: perl.h
consarg.o: regexp.h
consarg.o: spat.h
consarg.o: stab.h
consarg.o: str.h
consarg.o: util.h
doarg.o: /usr/include/ctype.h
doarg.o: /usr/include/dirent.h
doarg.o: /usr/include/machine/devaddr.h
doarg.o: /usr/include/machine/param.h
doarg.o: /usr/include/machine/setjmp.h
doarg.o: /usr/include/ndbm.h
doarg.o: /usr/include/setjmp.h
doarg.o: /usr/include/signal.h
doarg.o: /usr/include/stdio.h
doarg.o: /usr/include/sys/dirent.h
doarg.o: /usr/include/sys/filio.h
doarg.o: /usr/include/sys/ioccom.h
doarg.o: /usr/include/sys/ioctl.h
doarg.o: /usr/include/sys/param.h
doarg.o: /usr/include/sys/signal.h
doarg.o: /usr/include/sys/sockio.h
doarg.o: /usr/include/sys/stat.h
doarg.o: /usr/include/sys/stdtypes.h
doarg.o: /usr/include/sys/sysmacros.h
doarg.o: /usr/include/sys/time.h
doarg.o: /usr/include/sys/times.h
doarg.o: /usr/include/sys/ttold.h
doarg.o: /usr/include/sys/ttychars.h
doarg.o: /usr/include/sys/ttycom.h
doarg.o: /usr/include/sys/ttydev.h
doarg.o: /usr/include/sys/types.h
doarg.o: /usr/include/time.h
doarg.o: /usr/include/vm/faultcode.h
doarg.o: EXTERN.h
doarg.o: arg.h
doarg.o: array.h
doarg.o: cmd.h
doarg.o: config.h
doarg.o: doarg.c
doarg.o: form.h
doarg.o: handy.h
doarg.o: hash.h
doarg.o: perl.h
doarg.o: regexp.h
doarg.o: spat.h
doarg.o: stab.h
doarg.o: str.h
doarg.o: util.h
doio.o: /usr/include/ctype.h
doio.o: /usr/include/dirent.h
doio.o: /usr/include/errno.h
doio.o: /usr/include/grp.h
doio.o: /usr/include/machine/devaddr.h
doio.o: /usr/include/machine/param.h
doio.o: /usr/include/machine/setjmp.h
doio.o: /usr/include/ndbm.h
doio.o: /usr/include/netdb.h
doio.o: /usr/include/pwd.h
doio.o: /usr/include/setjmp.h
doio.o: /usr/include/stdio.h
doio.o: /usr/include/sys/dirent.h
doio.o: /usr/include/sys/errno.h
doio.o: /usr/include/sys/filio.h
doio.o: /usr/include/sys/ioccom.h
doio.o: /usr/include/sys/ioctl.h
doio.o: /usr/include/sys/param.h
doio.o: /usr/include/sys/signal.h
doio.o: /usr/include/sys/socket.h
doio.o: /usr/include/sys/sockio.h
doio.o: /usr/include/sys/stat.h
doio.o: /usr/include/sys/stdtypes.h
doio.o: /usr/include/sys/sysmacros.h
doio.o: /usr/include/sys/time.h
doio.o: /usr/include/sys/times.h
doio.o: /usr/include/sys/ttold.h
doio.o: /usr/include/sys/ttychars.h
doio.o: /usr/include/sys/ttycom.h
doio.o: /usr/include/sys/ttydev.h
doio.o: /usr/include/sys/types.h
doio.o: /usr/include/time.h
doio.o: /usr/include/vm/faultcode.h
doio.o: EXTERN.h
doio.o: arg.h
doio.o: array.h
doio.o: cmd.h
doio.o: config.h
doio.o: doio.c
doio.o: form.h
doio.o: handy.h
doio.o: hash.h
doio.o: perl.h
doio.o: regexp.h
doio.o: spat.h
doio.o: stab.h
doio.o: str.h
doio.o: util.h
dolist.o: /usr/include/ctype.h
dolist.o: /usr/include/dirent.h
dolist.o: /usr/include/machine/devaddr.h
dolist.o: /usr/include/machine/param.h
dolist.o: /usr/include/machine/setjmp.h
dolist.o: /usr/include/ndbm.h
dolist.o: /usr/include/setjmp.h
dolist.o: /usr/include/stdio.h
dolist.o: /usr/include/sys/dirent.h
dolist.o: /usr/include/sys/filio.h
dolist.o: /usr/include/sys/ioccom.h
dolist.o: /usr/include/sys/ioctl.h
dolist.o: /usr/include/sys/param.h
dolist.o: /usr/include/sys/signal.h
dolist.o: /usr/include/sys/sockio.h
dolist.o: /usr/include/sys/stat.h
dolist.o: /usr/include/sys/stdtypes.h
dolist.o: /usr/include/sys/sysmacros.h
dolist.o: /usr/include/sys/time.h
dolist.o: /usr/include/sys/times.h
dolist.o: /usr/include/sys/ttold.h
dolist.o: /usr/include/sys/ttychars.h
dolist.o: /usr/include/sys/ttycom.h
dolist.o: /usr/include/sys/ttydev.h
dolist.o: /usr/include/sys/types.h
dolist.o: /usr/include/time.h
dolist.o: /usr/include/vm/faultcode.h
dolist.o: EXTERN.h
dolist.o: arg.h
dolist.o: array.h
dolist.o: cmd.h
dolist.o: config.h
dolist.o: dolist.c
dolist.o: form.h
dolist.o: handy.h
dolist.o: hash.h
dolist.o: perl.h
dolist.o: regexp.h
dolist.o: spat.h
dolist.o: stab.h
dolist.o: str.h
dolist.o: util.h
dump.o: /usr/include/ctype.h
dump.o: /usr/include/dirent.h
dump.o: /usr/include/machine/devaddr.h
dump.o: /usr/include/machine/param.h
dump.o: /usr/include/machine/setjmp.h
dump.o: /usr/include/ndbm.h
dump.o: /usr/include/setjmp.h
dump.o: /usr/include/stdio.h
dump.o: /usr/include/sys/dirent.h
dump.o: /usr/include/sys/filio.h
dump.o: /usr/include/sys/ioccom.h
dump.o: /usr/include/sys/ioctl.h
dump.o: /usr/include/sys/param.h
dump.o: /usr/include/sys/signal.h
dump.o: /usr/include/sys/sockio.h
dump.o: /usr/include/sys/stat.h
dump.o: /usr/include/sys/stdtypes.h
dump.o: /usr/include/sys/sysmacros.h
dump.o: /usr/include/sys/time.h
dump.o: /usr/include/sys/times.h
dump.o: /usr/include/sys/ttold.h
dump.o: /usr/include/sys/ttychars.h
dump.o: /usr/include/sys/ttycom.h
dump.o: /usr/include/sys/ttydev.h
dump.o: /usr/include/sys/types.h
dump.o: /usr/include/time.h
dump.o: /usr/include/vm/faultcode.h
dump.o: EXTERN.h
dump.o: arg.h
dump.o: array.h
dump.o: cmd.h
dump.o: config.h
dump.o: dump.c
dump.o: form.h
dump.o: handy.h
dump.o: hash.h
dump.o: perl.h
dump.o: regexp.h
dump.o: spat.h
dump.o: stab.h
dump.o: str.h
dump.o: util.h
eval.o: /usr/include/ctype.h
eval.o: /usr/include/dirent.h
eval.o: /usr/include/errno.h
eval.o: /usr/include/machine/devaddr.h
eval.o: /usr/include/machine/param.h
eval.o: /usr/include/machine/setjmp.h
eval.o: /usr/include/ndbm.h
eval.o: /usr/include/setjmp.h
eval.o: /usr/include/signal.h
eval.o: /usr/include/stdio.h
eval.o: /usr/include/sys/dirent.h
eval.o: /usr/include/sys/errno.h
eval.o: /usr/include/sys/filio.h
eval.o: /usr/include/sys/ioccom.h
eval.o: /usr/include/sys/ioctl.h
eval.o: /usr/include/sys/param.h
eval.o: /usr/include/sys/signal.h
eval.o: /usr/include/sys/sockio.h
eval.o: /usr/include/sys/stat.h
eval.o: /usr/include/sys/stdtypes.h
eval.o: /usr/include/sys/sysmacros.h
eval.o: /usr/include/sys/time.h
eval.o: /usr/include/sys/times.h
eval.o: /usr/include/sys/ttold.h
eval.o: /usr/include/sys/ttychars.h
eval.o: /usr/include/sys/ttycom.h
eval.o: /usr/include/sys/ttydev.h
eval.o: /usr/include/sys/types.h
eval.o: /usr/include/time.h
eval.o: /usr/include/vfork.h
eval.o: /usr/include/vm/faultcode.h
eval.o: EXTERN.h
eval.o: arg.h
eval.o: array.h
eval.o: cmd.h
eval.o: config.h
eval.o: eval.c
eval.o: evalargs.xc
eval.o: form.h
eval.o: handy.h
eval.o: hash.h
eval.o: perl.h
eval.o: regexp.h
eval.o: spat.h
eval.o: stab.h
eval.o: str.h
eval.o: util.h
form.o: /usr/include/ctype.h
form.o: /usr/include/dirent.h
form.o: /usr/include/machine/devaddr.h
form.o: /usr/include/machine/param.h
form.o: /usr/include/machine/setjmp.h
form.o: /usr/include/ndbm.h
form.o: /usr/include/setjmp.h
form.o: /usr/include/stdio.h
form.o: /usr/include/sys/dirent.h
form.o: /usr/include/sys/filio.h
form.o: /usr/include/sys/ioccom.h
form.o: /usr/include/sys/ioctl.h
form.o: /usr/include/sys/param.h
form.o: /usr/include/sys/signal.h
form.o: /usr/include/sys/sockio.h
form.o: /usr/include/sys/stat.h
form.o: /usr/include/sys/stdtypes.h
form.o: /usr/include/sys/sysmacros.h
form.o: /usr/include/sys/time.h
form.o: /usr/include/sys/times.h
form.o: /usr/include/sys/ttold.h
form.o: /usr/include/sys/ttychars.h
form.o: /usr/include/sys/ttycom.h
form.o: /usr/include/sys/ttydev.h
form.o: /usr/include/sys/types.h
form.o: /usr/include/time.h
form.o: /usr/include/vm/faultcode.h
form.o: EXTERN.h
form.o: arg.h
form.o: array.h
form.o: cmd.h
form.o: config.h
form.o: form.c
form.o: form.h
form.o: handy.h
form.o: hash.h
form.o: perl.h
form.o: regexp.h
form.o: spat.h
form.o: stab.h
form.o: str.h
form.o: util.h
hash.o: /usr/include/ctype.h
hash.o: /usr/include/dirent.h
hash.o: /usr/include/errno.h
hash.o: /usr/include/fcntl.h
hash.o: /usr/include/machine/devaddr.h
hash.o: /usr/include/machine/param.h
hash.o: /usr/include/machine/setjmp.h
hash.o: /usr/include/ndbm.h
hash.o: /usr/include/setjmp.h
hash.o: /usr/include/stdio.h
hash.o: /usr/include/sys/dirent.h
hash.o: /usr/include/sys/errno.h
hash.o: /usr/include/sys/fcntlcom.h
hash.o: /usr/include/sys/filio.h
hash.o: /usr/include/sys/ioccom.h
hash.o: /usr/include/sys/ioctl.h
hash.o: /usr/include/sys/param.h
hash.o: /usr/include/sys/signal.h
hash.o: /usr/include/sys/sockio.h
hash.o: /usr/include/sys/stat.h
hash.o: /usr/include/sys/stdtypes.h
hash.o: /usr/include/sys/sysmacros.h
hash.o: /usr/include/sys/time.h
hash.o: /usr/include/sys/times.h
hash.o: /usr/include/sys/ttold.h
hash.o: /usr/include/sys/ttychars.h
hash.o: /usr/include/sys/ttycom.h
hash.o: /usr/include/sys/ttydev.h
hash.o: /usr/include/sys/types.h
hash.o: /usr/include/time.h
hash.o: /usr/include/vm/faultcode.h
hash.o: EXTERN.h
hash.o: arg.h
hash.o: array.h
hash.o: cmd.h
hash.o: config.h
hash.o: form.h
hash.o: handy.h
hash.o: hash.c
hash.o: hash.h
hash.o: perl.h
hash.o: regexp.h
hash.o: spat.h
hash.o: stab.h
hash.o: str.h
hash.o: util.h
malloc.o: /usr/include/ctype.h
malloc.o: /usr/include/dirent.h
malloc.o: /usr/include/machine/devaddr.h
malloc.o: /usr/include/machine/param.h
malloc.o: /usr/include/machine/setjmp.h
malloc.o: /usr/include/ndbm.h
malloc.o: /usr/include/setjmp.h
malloc.o: /usr/include/stdio.h
malloc.o: /usr/include/sys/dirent.h
malloc.o: /usr/include/sys/filio.h
malloc.o: /usr/include/sys/ioccom.h
malloc.o: /usr/include/sys/ioctl.h
malloc.o: /usr/include/sys/param.h
malloc.o: /usr/include/sys/signal.h
malloc.o: /usr/include/sys/sockio.h
malloc.o: /usr/include/sys/stat.h
malloc.o: /usr/include/sys/stdtypes.h
malloc.o: /usr/include/sys/sysmacros.h
malloc.o: /usr/include/sys/time.h
malloc.o: /usr/include/sys/times.h
malloc.o: /usr/include/sys/ttold.h
malloc.o: /usr/include/sys/ttychars.h
malloc.o: /usr/include/sys/ttycom.h
malloc.o: /usr/include/sys/ttydev.h
malloc.o: /usr/include/sys/types.h
malloc.o: /usr/include/time.h
malloc.o: /usr/include/vm/faultcode.h
malloc.o: EXTERN.h
malloc.o: arg.h
malloc.o: array.h
malloc.o: cmd.h
malloc.o: config.h
malloc.o: form.h
malloc.o: handy.h
malloc.o: hash.h
malloc.o: malloc.c
malloc.o: perl.h
malloc.o: regexp.h
malloc.o: spat.h
malloc.o: stab.h
malloc.o: str.h
malloc.o: util.h
perly.o: /usr/include/ctype.h
perly.o: /usr/include/dirent.h
perly.o: /usr/include/machine/devaddr.h
perly.o: /usr/include/machine/param.h
perly.o: /usr/include/machine/setjmp.h
perly.o: /usr/include/ndbm.h
perly.o: /usr/include/setjmp.h
perly.o: /usr/include/stdio.h
perly.o: /usr/include/sys/dirent.h
perly.o: /usr/include/sys/filio.h
perly.o: /usr/include/sys/ioccom.h
perly.o: /usr/include/sys/ioctl.h
perly.o: /usr/include/sys/param.h
perly.o: /usr/include/sys/signal.h
perly.o: /usr/include/sys/sockio.h
perly.o: /usr/include/sys/stat.h
perly.o: /usr/include/sys/stdtypes.h
perly.o: /usr/include/sys/sysmacros.h
perly.o: /usr/include/sys/time.h
perly.o: /usr/include/sys/times.h
perly.o: /usr/include/sys/ttold.h
perly.o: /usr/include/sys/ttychars.h
perly.o: /usr/include/sys/ttycom.h
perly.o: /usr/include/sys/ttydev.h
perly.o: /usr/include/sys/types.h
perly.o: /usr/include/time.h
perly.o: /usr/include/vm/faultcode.h
perly.o: EXTERN.h
perly.o: arg.h
perly.o: array.h
perly.o: cmd.h
perly.o: config.h
perly.o: form.h
perly.o: handy.h
perly.o: hash.h
perly.o: patchlevel.h
perly.o: perl.h
perly.o: perly.c
perly.o: perly.h
perly.o: regexp.h
perly.o: spat.h
perly.o: stab.h
perly.o: str.h
perly.o: util.h
regcomp.o: /usr/include/ctype.h
regcomp.o: /usr/include/dirent.h
regcomp.o: /usr/include/machine/devaddr.h
regcomp.o: /usr/include/machine/param.h
regcomp.o: /usr/include/machine/setjmp.h
regcomp.o: /usr/include/ndbm.h
regcomp.o: /usr/include/setjmp.h
regcomp.o: /usr/include/stdio.h
regcomp.o: /usr/include/sys/dirent.h
regcomp.o: /usr/include/sys/filio.h
regcomp.o: /usr/include/sys/ioccom.h
regcomp.o: /usr/include/sys/ioctl.h
regcomp.o: /usr/include/sys/param.h
regcomp.o: /usr/include/sys/signal.h
regcomp.o: /usr/include/sys/sockio.h
regcomp.o: /usr/include/sys/stat.h
regcomp.o: /usr/include/sys/stdtypes.h
regcomp.o: /usr/include/sys/sysmacros.h
regcomp.o: /usr/include/sys/time.h
regcomp.o: /usr/include/sys/times.h
regcomp.o: /usr/include/sys/ttold.h
regcomp.o: /usr/include/sys/ttychars.h
regcomp.o: /usr/include/sys/ttycom.h
regcomp.o: /usr/include/sys/ttydev.h
regcomp.o: /usr/include/sys/types.h
regcomp.o: /usr/include/time.h
regcomp.o: /usr/include/vm/faultcode.h
regcomp.o: EXTERN.h
regcomp.o: INTERN.h
regcomp.o: arg.h
regcomp.o: array.h
regcomp.o: cmd.h
regcomp.o: config.h
regcomp.o: form.h
regcomp.o: handy.h
regcomp.o: hash.h
regcomp.o: perl.h
regcomp.o: regcomp.c
regcomp.o: regcomp.h
regcomp.o: regexp.h
regcomp.o: spat.h
regcomp.o: stab.h
regcomp.o: str.h
regcomp.o: util.h
regexec.o: /usr/include/ctype.h
regexec.o: /usr/include/dirent.h
regexec.o: /usr/include/machine/devaddr.h
regexec.o: /usr/include/machine/param.h
regexec.o: /usr/include/machine/setjmp.h
regexec.o: /usr/include/ndbm.h
regexec.o: /usr/include/setjmp.h
regexec.o: /usr/include/stdio.h
regexec.o: /usr/include/sys/dirent.h
regexec.o: /usr/include/sys/filio.h
regexec.o: /usr/include/sys/ioccom.h
regexec.o: /usr/include/sys/ioctl.h
regexec.o: /usr/include/sys/param.h
regexec.o: /usr/include/sys/signal.h
regexec.o: /usr/include/sys/sockio.h
regexec.o: /usr/include/sys/stat.h
regexec.o: /usr/include/sys/stdtypes.h
regexec.o: /usr/include/sys/sysmacros.h
regexec.o: /usr/include/sys/time.h
regexec.o: /usr/include/sys/times.h
regexec.o: /usr/include/sys/ttold.h
regexec.o: /usr/include/sys/ttychars.h
regexec.o: /usr/include/sys/ttycom.h
regexec.o: /usr/include/sys/ttydev.h
regexec.o: /usr/include/sys/types.h
regexec.o: /usr/include/time.h
regexec.o: /usr/include/vm/faultcode.h
regexec.o: EXTERN.h
regexec.o: arg.h
regexec.o: array.h
regexec.o: cmd.h
regexec.o: config.h
regexec.o: form.h
regexec.o: handy.h
regexec.o: hash.h
regexec.o: perl.h
regexec.o: regcomp.h
regexec.o: regexec.c
regexec.o: regexp.h
regexec.o: spat.h
regexec.o: stab.h
regexec.o: str.h
regexec.o: util.h
stab.o: /usr/include/ctype.h
stab.o: /usr/include/dirent.h
stab.o: /usr/include/machine/devaddr.h
stab.o: /usr/include/machine/param.h
stab.o: /usr/include/machine/setjmp.h
stab.o: /usr/include/ndbm.h
stab.o: /usr/include/setjmp.h
stab.o: /usr/include/signal.h
stab.o: /usr/include/stdio.h
stab.o: /usr/include/sys/dirent.h
stab.o: /usr/include/sys/filio.h
stab.o: /usr/include/sys/ioccom.h
stab.o: /usr/include/sys/ioctl.h
stab.o: /usr/include/sys/param.h
stab.o: /usr/include/sys/signal.h
stab.o: /usr/include/sys/sockio.h
stab.o: /usr/include/sys/stat.h
stab.o: /usr/include/sys/stdtypes.h
stab.o: /usr/include/sys/sysmacros.h
stab.o: /usr/include/sys/time.h
stab.o: /usr/include/sys/times.h
stab.o: /usr/include/sys/ttold.h
stab.o: /usr/include/sys/ttychars.h
stab.o: /usr/include/sys/ttycom.h
stab.o: /usr/include/sys/ttydev.h
stab.o: /usr/include/sys/types.h
stab.o: /usr/include/time.h
stab.o: /usr/include/vm/faultcode.h
stab.o: EXTERN.h
stab.o: arg.h
stab.o: array.h
stab.o: cmd.h
stab.o: config.h
stab.o: form.h
stab.o: handy.h
stab.o: hash.h
stab.o: perl.h
stab.o: regexp.h
stab.o: spat.h
stab.o: stab.c
stab.o: stab.h
stab.o: str.h
stab.o: util.h
str.o: /usr/include/ctype.h
str.o: /usr/include/dirent.h
str.o: /usr/include/machine/devaddr.h
str.o: /usr/include/machine/param.h
str.o: /usr/include/machine/setjmp.h
str.o: /usr/include/ndbm.h
str.o: /usr/include/setjmp.h
str.o: /usr/include/stdio.h
str.o: /usr/include/sys/dirent.h
str.o: /usr/include/sys/filio.h
str.o: /usr/include/sys/ioccom.h
str.o: /usr/include/sys/ioctl.h
str.o: /usr/include/sys/param.h
str.o: /usr/include/sys/signal.h
str.o: /usr/include/sys/sockio.h
str.o: /usr/include/sys/stat.h
str.o: /usr/include/sys/stdtypes.h
str.o: /usr/include/sys/sysmacros.h
str.o: /usr/include/sys/time.h
str.o: /usr/include/sys/times.h
str.o: /usr/include/sys/ttold.h
str.o: /usr/include/sys/ttychars.h
str.o: /usr/include/sys/ttycom.h
str.o: /usr/include/sys/ttydev.h
str.o: /usr/include/sys/types.h
str.o: /usr/include/time.h
str.o: /usr/include/vm/faultcode.h
str.o: EXTERN.h
str.o: arg.h
str.o: array.h
str.o: cmd.h
str.o: config.h
str.o: form.h
str.o: handy.h
str.o: hash.h
str.o: perl.h
str.o: perly.h
str.o: regexp.h
str.o: spat.h
str.o: stab.h
str.o: str.c
str.o: str.h
str.o: util.h
toke.o: /usr/include/ctype.h
toke.o: /usr/include/dirent.h
toke.o: /usr/include/machine/devaddr.h
toke.o: /usr/include/machine/param.h
toke.o: /usr/include/machine/setjmp.h
toke.o: /usr/include/ndbm.h
toke.o: /usr/include/setjmp.h
toke.o: /usr/include/stdio.h
toke.o: /usr/include/sys/dirent.h
toke.o: /usr/include/sys/filio.h
toke.o: /usr/include/sys/ioccom.h
toke.o: /usr/include/sys/ioctl.h
toke.o: /usr/include/sys/param.h
toke.o: /usr/include/sys/signal.h
toke.o: /usr/include/sys/sockio.h
toke.o: /usr/include/sys/stat.h
toke.o: /usr/include/sys/stdtypes.h
toke.o: /usr/include/sys/sysmacros.h
toke.o: /usr/include/sys/time.h
toke.o: /usr/include/sys/times.h
toke.o: /usr/include/sys/ttold.h
toke.o: /usr/include/sys/ttychars.h
toke.o: /usr/include/sys/ttycom.h
toke.o: /usr/include/sys/ttydev.h
toke.o: /usr/include/sys/types.h
toke.o: /usr/include/time.h
toke.o: /usr/include/vm/faultcode.h
toke.o: EXTERN.h
toke.o: arg.h
toke.o: array.h
toke.o: cmd.h
toke.o: config.h
toke.o: form.h
toke.o: handy.h
toke.o: hash.h
toke.o: perl.h
toke.o: perly.h
toke.o: regexp.h
toke.o: spat.h
toke.o: stab.h
toke.o: str.h
toke.o: toke.c
toke.o: util.h
util.o: /usr/include/ctype.h
util.o: /usr/include/dirent.h
util.o: /usr/include/errno.h
util.o: /usr/include/machine/devaddr.h
util.o: /usr/include/machine/param.h
util.o: /usr/include/machine/setjmp.h
util.o: /usr/include/ndbm.h
util.o: /usr/include/setjmp.h
util.o: /usr/include/signal.h
util.o: /usr/include/stdio.h
util.o: /usr/include/sys/dirent.h
util.o: /usr/include/sys/errno.h
util.o: /usr/include/sys/filio.h
util.o: /usr/include/sys/ioccom.h
util.o: /usr/include/sys/ioctl.h
util.o: /usr/include/sys/param.h
util.o: /usr/include/sys/signal.h
util.o: /usr/include/sys/sockio.h
util.o: /usr/include/sys/stat.h
util.o: /usr/include/sys/stdtypes.h
util.o: /usr/include/sys/sysmacros.h
util.o: /usr/include/sys/time.h
util.o: /usr/include/sys/times.h
util.o: /usr/include/sys/ttold.h
util.o: /usr/include/sys/ttychars.h
util.o: /usr/include/sys/ttycom.h
util.o: /usr/include/sys/ttydev.h
util.o: /usr/include/sys/types.h
util.o: /usr/include/time.h
util.o: /usr/include/varargs.h
util.o: /usr/include/vfork.h
util.o: /usr/include/vm/faultcode.h
util.o: EXTERN.h
util.o: arg.h
util.o: array.h
util.o: cmd.h
util.o: config.h
util.o: form.h
util.o: handy.h
util.o: hash.h
util.o: perl.h
util.o: regexp.h
util.o: spat.h
util.o: stab.h
util.o: str.h
util.o: util.c
util.o: util.h
Makefile: Makefile.SH config.sh ; /bin/sh Makefile.SH
makedepend: makedepend.SH config.sh ; /bin/sh makedepend.SH
# WARNING: Put nothing here or make depend will gobble it up!
