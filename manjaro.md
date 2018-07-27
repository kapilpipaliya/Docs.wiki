install visual studio:
`aur package`: https://wiki.archlinux.org/index.php/Visual_Studio_Code

install postgresql:
https://wiki.archlinux.org/index.php/PostgreSQL

install virtualbox:
https://linuxhint.com/install-virtualbox-arch-linux/

Start, Stop, Enable, Desable arch services:
https://wiki.archlinux.org/index.php/Systemd
`systemctl status`, `systemctl list-units`, `systemctl list-unit-files` are useful commands.

increase listen size:
https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers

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
