install visual studio:
`aur package`: https://wiki.archlinux.org/index.php/Visual_Studio_Code

install postgresql:
https://wiki.archlinux.org/index.php/PostgreSQL

connect postgresql from other pc:
listen_addresses='*'  in postgresql.conf
pg_hba.conf:
btw, never use  host all all all trust
probably something like  
host all all 192.168.56.0/24 trust  or  md5
i.e. not "all"

install virtualbox:
https://wiki.archlinux.org/index.php/VirtualBox
https://linuxhint.com/install-virtualbox-arch-linux/

Start, Stop, Enable, Desable arch services:
https://wiki.archlinux.org/index.php/Systemd
`systemctl status`, `systemctl list-units`, `systemctl list-unit-files` are useful commands.

increase listen size:
https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers
typescript - webpack out of memory: https://github.com/webpack/webpack/issues/2157 
export NODE_OPTIONS=--max_old_space_size=4096

install i3vim:
https://wiki.archlinux.org/index.php/I3

visual studio keyboard shortcuts:
https://code.visualstudio.com/shortcuts/keyboard-shortcuts-linux.pdf

use en_us locale only for system otherwise i3 dmenu will not work:
https://forum.manjaro.org/t/cannot-type-in-dmenu/12281

some kde application not work properly on other vm(user alternatives)
https://forum.kde.org/viewtopic.php?f=305&t=131421

cannot type in i3 dmenu app solution:
https://forum.manjaro.org/t/cannot-type-in-dmenu/12281

How to: Block private messages on IRC
https://forums.linuxmint.com/viewtopic.php?t=215223
I have 5400rpm hdd and its better(found model from gnome-disks utility):
http://www.tomshardware.com/forum/255853-32-5400-hard-drive-versus-7200-performance

command prompt different colors:
What do the different colors mean in ls?
https://askubuntu.com/questions/17299/what-do-the-different-colors-mean-in-ls

to test postgresql:
pg_test_fsync

RamDisk:
tmpfs
https://wiki.archlinux.org/index.php/Tmpfs

emacs save command:
https://www.gnu.org/software/emacs/manual/html_node/emacs/Save-Commands.html

Speed up postgresql on home pc:
<kapil___> Kapil Piapliya how to move postgresql data directory to `/tmp
<peerce> mud e shark kapil___; the specifics would be OS/distribution specific, but in general, stop the pg service, mv all the files to /tmp/pgsqlXX/ or whatever, reconfigure the postgres service startup script to reference the new base directory and restart the service.
doesn't sound like a very good idea to me, as at least on many OS's, /tmp is a tmpfs which is automatically wiped on reboots.
<Berge> Berge Schwebs Bjørlo kapil___: Did you consider turning off synchronous_commit instead?
Or even fsync = off
kapil___> Kapil Piapliya Berge: how to do it
Berge> Berge Schwebs Bjørlo kapil___: Those are settings that go in postgresql.conf
Are you sure the slowness you're seeing is caused by slow IO?
Berge:  thanks, i turned off synchronous_commit and fsync = off, that speed up server while i am on development. but can u please explain what this settings mean?
<xocolatl> it means you hate your data
<RhodiumToad> Andrew fsync=off means "I'm ok with losing all my data without possibility of recovery in the event of a system crash"
synchronous_commit=off means "I'm ok with the state of my database being consistently rolled back by a few seconds in the event of a crash" - i.e. commits completed just before the crash might come undone
2:14 AM synchronous_commit can be controlled on an individual transaction level if some transactions are important and some not


postgresql ignore inheritance:
<edrocks> Ed is it a good idea to use table inheritance for storing things like `id, created_by, created_at, deleted_by, deleted_at`?
1:27 AM ie have a like base table that has common data like that?
1:29 AM <peerce> mud e shark edrocks; INMHO, no.   ignore inheritance entirely, except for partitioning.   note that others may have different opinions.
<peerce> mud e shark and if the row is deleted, ummmmmm, there won't be a row to store that deleted_{by,at}
<Berge> Berge Schwebs Bjørlo peerce: You can implement soft-delete with a column that's NOT NULL when its content is regarded as deleted.
<Berge> Berge Schwebs Bjørlo edrocks: Inheritance is not a way to save CREATE TABLE keystrokes.
<Berge> Berge Schwebs Bjørlo edrocks: Also, remember that soft deletes can be hard to get right with regards to referential integrity (and often indexes)
1:34 AM Especially if you want a UNIQUE index over this.
<peerce> another approach is an audit trail in a seperate table.

dont save binary data to postgresql:
<dfee> i'm considering storing a binary asset in sql (tgz'd machine learning models). i'm already storing the metadata there, but i figure that i might as well store the files there too. any reason why I should just use a normal filesystem?
2:17 AM <RhodiumToad> Andrew how big are the files?
2:18 AM <dfee> RhodiumToad: the ones i'm currently compiling are quite small (<1MB)
2:18 AM <RhodiumToad> Andrew storing them in the db is both slower and more of an admin headache
2:18 AM <dfee> unfortunately, i don't know how they'll grow much bigger over time (with complexity).
2:18 AM <peerce> mud e shark you might look at the LargeObject API's in postgres.    these require client library support, but most postgres drivers support them.
2:18 AM <RhodiumToad> Andrew the only real upsides are the remote access via the db connection and the ability to update them transactionally
2:18 AM <peerce> mud e shark dfee; they explode exponentially with AI model complexity.
2:18 AM <RhodiumToad> Andrew avoid the large object interface if you can
2:19 AM bytea is better in most cases
2:19 AM the lo_* interface has the crippling disadvantage that all the objects go in one table, that can't be split or partitioned
2:19 AM  -> is a huge headache to vacuum
2:19 AM <peerce> mud e shark binary -> bytea without going through an ascii encoding layer is a bit tricky, isn't it ?
2:20 AM <RhodiumToad> Andrew depends on the client interface
2:20 AM <peerce> mud e shark ok s/is/can be/
2:20 AM <subleq> gavin psycopg2 at least just handles it
2:20 AM <RhodiumToad> Andrew psycopg2 doesn't handle it well
2:20 AM <RhodiumToad> Andrew it may handle it transparently, but that just means it's doing the hex encoding behind your back :-)
2:21 AM <RhodiumToad> Andrew psycopg2 sucks at parameterization in general, because it doesn't do any and relies on string interpolation
2:21 AM <peerce> mud e shark I'd use the file system, and if you need remote access, soemthing like webdav

how to install .deb package?
<erm3nda> kapil___, you can also pick it's content with debtap. I do think that alien does uses debtap for that.
kapil___> Kapil Piapliya thanks how to use debtap?
<erm3nda> 2 steps. first time run it with sudo, just as "sudo debtap". it will download a debian deboostrap pacakge and make some config. once you do that, just like any other program. "debtap mypackage.deb"
1:08 AM the content will appear in a subfolder with the .deb package name
1:08 AM in the regular form with it's folders for usr, etc, share, etc
1:08 AM you can simple copy those 
1:08 AM but, first, take a look at alien, i think it's much easier if you let automate it everything
<kapil___> Kapil Piapliya i used debtap to convert .deb to *.pkg.tar.xz how to install it?
9:02 AM <Aph3x-WL> Aph3x sudo pacman -U stupiddebpackage.tar.xz

when start with typescript:
have to add this to package.json:
copied from : https://github.com/Sinewyk/webpack_leak_6929/blob/master/package.json
issue: https://github.com/webpack/webpack/issues/6929
https://github.com/Chatie/wechaty/issues/1435
		"watch": "node --max_old_space_size=4096 node_modules/.bin/webpack-dev-server --hot",
		"watch:free": "node node_modules/.bin/webpack-dev-server --hot",
