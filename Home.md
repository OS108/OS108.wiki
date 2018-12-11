Welcome to the OS108 wiki!
This is a place were we can gather our thoughts, ideas

### Road Map Notes
1. Get a list of all applications to be installed by default, i.e. Midori, Libreoffice, etc 
2. Document what needs to be configured for window manager and applications to run correctly. For example services to be launched in rc.conf and locale and/or changes to login.conf, .xinitrc 
3. Settle on default desktop. Preference is CinnamonDE, MATE works well as of now
4. Adding stuff to the installer ISO.

TODO
    • The installer 
        ◦ Understand the NetBSD installer 
        ◦ Start with custom text-based installer, then after that works well, move to graphical 
Notes and Desires
- App store or graphical pkgmanager for easy install for pkgs
- WiFi Manager : http://pkgsrc.se/net/dhcpcd-gtk
Things to consider

Tests:
 currently testing Live ISO using this on NetBSD 8.0 : https://github.com/tsutsui/netbsd-teokureliveimage 
also check LiveImgScripts under OS108 repo for modifed scripts.
  1.  clone repo
  2.  change mkliveimage.sh to OS108 name and use prepare-packages.sh 
  3.  change list name under list folder according to date 'date +%C%y%m%d'
  4.  get NetBSD source and build tools
  5.  use script now and test on qemu

btw TOOLDIR path is TOOLDIR=/usr/src/obj/tooldir.NetBSD-8.0-amd64

I still have to play more with it. Result: i can boot img but X wont start yet.

Other resources to study and test : https://www.netbsd.org/docs/bootcd.html