# Create the filesystem package

We will deviate a bit from how Linux From Scratch does this and instead create a package that fills out the essential directories and files copied from the Arch Linux `filesystem` package with some small modifications. We will then use this package to build out the initial skeleton. These files serve as bare-bones defaults only, and we will override the files with values needed as they are needed on a package-by-package basis. The set of files here assumes `systemd` is being used as the init system. We will later create alternative bootstrap file trees for alternative init systems.

The purpose of doing this is to demonstrate, for the first time, how we will be creating and installing packages.

First, create a directory for building the package:

```sh
mkdir -pv $BUILDROOT/build/filesystem-{{ versions.filesystem }} &&
cd        $BUILDROOT/build/filesystem-{{ versions.filesystem }}
```

Then create all of the essential system files:

```sh
cat > crypttab << "EOF" &&
# Configuration for encrypted block devices.
# See crypttab(5) for details.

# NOTE: Do not list your root (/) partition here, it must be set up
#       beforehand by the initramfs.

# <name>       <device>                                     <password>              <options>
# home         UUID=b8ad5c18-f445-495d-9095-c9ec4f9d2f37    /etc/mypassword1
# data1        /dev/sda3                                    /etc/mypassword2
# data2        /dev/sda5                                    /etc/cryptfs.key
# swap         /dev/sdx4                                    /dev/urandom            swap,cipher=aes-cbc-essiv:sha256,size=256
# vol          /dev/sdb7                                    none
EOF

cat > env-generator << "EOF" &&
#!/bin/sh

echo 'PATH=/usr/local/sbin:/usr/local/bin:/usr/bin'
EOF

cat > fstab << "EOF" &&
# Static information about the filesystems.
# See fstab(5) for details.

# <file system> <dir> <type> <options> <dump> <pass>
EOF

cat > group << "EOF" &&
root:x:0:root
EOF

cat > gshadow << "EOF" &&
root:::root
EOF

cat > host.conf << "EOF" &&
# Resolver configuration file.
# See host.conf(5) for details.

multi on
EOF

cat > hosts << "EOF" &&
# Static table lookup for hostnames.
# See hosts(5) for details.
EOF

cat > issue << "EOF" &&
Samadam GNU/Linux \r (\l)
EOF

cat > ld.so.conf << "EOF" &&
# Dynamic linker/loader configuration.
# See ld.so(8) and ldconfig(8) for details.

/usr/local/lib

include /etc/ld.so.conf.d/*.conf
EOF

cat > locale.sh << "EOF" &&
#!/bin/sh

# load locale.conf in XDG paths.
# /etc/locale.conf loads and overrides by kernel command line is done by systemd
# But we override it here, see FS#56688
if [ -z "$LANG" ]; then
  if [ -n "$XDG_CONFIG_HOME" ] && [ -r "$XDG_CONFIG_HOME/locale.conf" ]; then
    . "$XDG_CONFIG_HOME/locale.conf"
  elif [ -n "$HOME" ] && [ -r "$HOME/.config/locale.conf" ]; then
    . "$HOME/.config/locale.conf"
  elif [ -r /etc/locale.conf ]; then
    . /etc/locale.conf
  fi
fi

# define default LANG to C if not already defined
LANG=${LANG:-C}

# export all locale (7) variables when they exist
export LANG LANGUAGE LC_CTYPE LC_NUMERIC LC_TIME LC_COLLATE LC_MONETARY \
       LC_MESSAGES LC_PAPER LC_NAME LC_ADDRESS LC_TELEPHONE LC_MEASUREMENT \
       LC_IDENTIFICATION
EOF

touch motd &&

cat > nsswitch.conf << "EOF" &&
# Name Service Switch configuration file.
# See nsswitch.conf(5) for details.

passwd: files systemd
group: files [SUCCESS=merge] systemd
shadow: files

publickey: files

hosts: files mymachines myhostname resolve [!UNAVAIL=return] dns
networks: files

protocols: files
services: files
ethers: files
rpc: files

netgroup: files
EOF

cat > os-release << "EOF" &&
NAME="Samadam Linux"
PRETTY_NAME="Samadam Linux"
ID=samadam
BUILD_ID=rolling
ANSI_COLOR="38;2;23;147;209"
HOME_URL="https://samadam.org/"
DOCUMENTATION_URL="https://docs.samadam.org/"
SUPPORT_URL="https://bbs.samadam.org/"
BUG_REPORT_URL="https://bugs.samadam.org/"
EOF

cat > passwd << "EOF" &&
root:x:0:0::/root:/bin/bash
EOF

cat > profile << "EOF" &&
# /etc/profile

# Set our umask
umask 022

# Append "$1" to $PATH when not already in.
# This function API is accessible to scripts in /etc/profile.d
append_path () {
    case ":$PATH:" in
        *:"$1":*)
            ;;
        *)
            PATH="${PATH:+$PATH:}$1"
    esac
}

# Append our default paths
append_path '/usr/local/sbin'
append_path '/usr/local/bin'
append_path '/usr/bin'

# Force PATH to be environment
export PATH

# Load profiles from /etc/profile.d
if test -d /etc/profile.d/; then
	for profile in /etc/profile.d/*.sh; do
		test -r "$profile" && . "$profile"
	done
	unset profile
fi

# Unload our profile API functions
unset -f append_path

# Source global bash config, when interactive but not posix or sh mode
if test "$BASH" &&\
   test "$PS1" &&\
   test -z "$POSIXLY_CORRECT" &&\
   test "${0#-}" != sh &&\
   test -r /etc/bash.bashrc
then
	. /etc/bash.bashrc
fi

unset TERMCAP
unset MANPATH
EOF

cat > resolv.conf << "EOF" &&
# Resolver configuration file.
# See resolv.conf(5) for details.
EOF

cat > securetty << "EOF" &&
# File which lists terminals from which root can log in.
# See securetty(5) for details.

console
tty1
tty2
tty3
tty4
tty5
tty6
ttyS0
hvc0
EOF

cat > shadow << "EOF" &&
root:*:14871::::::
EOF

cat > shells << "EOF" &&
# Pathnames of valid login shells.
# See shells(5) for details.

/bin/sh
/bin/bash
EOF

cat > sysctl << "EOF" &&
# Raise inotify resource limits
fs.inotify.max_user_instances = 1024
fs.inotify.max_user_watches = 524288
EOF

cat > sysusers << "EOF" &&
# systemd-sysusers configuration file.
# see sysusers.d(7) for details.
# Type  Name       ID                  GECOS              Home directory Shell
# u     user_name  uid                 "User Description" /home/dir      /path/to/shell
# u     user_name  uid:gid             "User Description" /home/dir      /path/to/shell
# u     user_name  /file/owned/by/user "User Description" /home/dir      /path/to/shell
# g     group_name gid
# g     group_name /file/owned/by/group
# m     user_name  group_name
# r     -          lowest-highest

# default samadam groups
# groups first, because we have user/group id mismatch on ftp and mail
g sys 3 - -
g mem 8 - -
g ftp 11 - -
g mail 12 - -
g log 19 - -
g smmsp 25 - -
g proc 26 - -
g games 50 - -
g lock 54 - -
g network 90 - -
g floppy 94 - -
g scanner 96 - -
g power 98 - -

# default samadam users
u bin 1 - -
u daemon 2 - -
u mail 8 - /var/spool/mail
u ftp 14 - /srv/ftp
u http 33 - /srv/http

# default membership
m bin daemon
m bin sys
m daemon adm
m daemon bin
EOF

cat > tmpfiles << "EOF"
# copy from factory when missing

C /etc/crypttab
C /etc/fstab
C /etc/group
C /etc/gshadow
C /etc/host.conf
C /etc/hosts
C /etc/issue
C /etc/ld.so.conf
C /etc/motd
C /etc/nsswitch.conf
C /etc/passwd
C /etc/profile
C /etc/securetty
C /etc/shadow
C /etc/shells
EOF
```

After creating the files themselves, we add a script to create the directories and install the files into them. Like Arch Linux, we retain the convention of placing the default files in their real location but also in `/usr/share/factory`, which serves as a repository of the defaults to restore from, assuming a local administrator or package installation scripts are likely to change the installed versions of each file.

```sh
cat > filesystem-bootstrap << "EOF"
#!/bin/sh
SRCDIR="${1:-$PWD}"
DESTDIR="${2:-$PWD/build}"

[ -d "$DESTDIR" ] && rm -rf "$DESTDIR"/*
mkdir -p "$DESTDIR"

# setup root filesystem
for d in boot dev etc home mnt usr var opt srv/http run; do
	install -dm755 "$DESTDIR"/$d
done

install -dm555  "$DESTDIR"/proc
install -dm555  "$DESTDIR"/sys
install -dm0750 "$DESTDIR"/root
install -dm1777 "$DESTDIR"/tmp

# vsftpd won't run with write perms on /srv/ftp
# ftp (uid 14/gid 11)
install -dm555 -g 11 "$DESTDIR"/srv/ftp

# setup /etc and /usr/share/factory/etc
install -d "$DESTDIR"/etc/{ld.so.conf.d,skel,profile.d} \
           "$DESTDIR"/usr/share/factory/etc

for f in fstab group host.conf hosts issue ld.so.conf motd nsswitch.conf \
passwd resolv.conf securetty shells profile; do
	install -m644 "$SRCDIR"/$f "$DESTDIR"/etc/
	install -m644 "$SRCDIR"/$f "$DESTDIR"/usr/share/factory/etc/
done

ln -s ../proc/self/mounts "$DESTDIR"/etc/mtab
for f in gshadow shadow crypttab; do
	install -m600 "$SRCDIR"/$f "$DESTDIR"/etc/
	install -m600 "$SRCDIR"/$f "$DESTDIR"/usr/share/factory/etc/
done

touch "$DESTDIR"/etc/samadam-release
install -m644  "$SRCDIR"/locale.sh  "$DESTDIR"/etc/profile.d/locale.sh
install -Dm644 "$SRCDIR"/os-release "$DESTDIR"/usr/lib/os-release
ln -s ../usr/lib/os-release "$DESTDIR"/etc/os-release

# setup /var
for d in cache local opt log/old lib/misc empty; do
	install -dm755 "$DESTDIR"/var/$d
done

install -dm1777 "$DESTDIR"/var/{tmp,spool/mail}

# allow setgid games (gid 50) to write scores
install -dm775 -g 50 "$DESTDIR"/var/games

ln -s /spool/mail "$DESTDIR"/var/mail
ln -s ../run      "$DESTDIR"/var/run
ln -s ../run/lock "$DESTDIR"/var/lock

# setup /usr hierarchy
for d in bin include lib share/{misc,pixmaps} src; do
	install -dm755 "$DESTDIR"/usr/$d
done

for d in {1..8}; do
	install -dm755 "$DESTDIR"/usr/share/man/man$d
done

# add lib symlinks
ln -s usr/lib "$DESTDIR"/lib
ln -s usr/lib "$DESTDIR"/lib64
ln -s lib     "$DESTDIR"/usr/lib64

# add bin symlinks
ln -s usr/bin "$DESTDIR"/bin
ln -s usr/bin "$DESTDIR"/sbin
ln -s bin     "$DESTDIR"/usr/sbin

# setup /usr/local hierarchy
for d in bin etc games include lib man sbin share src; do
	install -dm755 "$DESTDIR"/usr/local/$d
done

ln -s ../man "$DESTDIR"/usr/local/share/man

# setup systemd-sysctl
install -Dm644 "$SRCDIR"/sysctl       \
               "$DESTDIR"/usr/lib/sysctl.d/10-samadam.conf

# setup systemd-sysusers
install -Dm644 "$SRCDIR"/sysusers     \
               "$DESTDIR"/usr/lib/sysusers.d/samadam.conf

# setup systemd-tmpfiles
install -Dm644 "$SRCDIR"/tmpfiles      \
               "$DESTDIR"/usr/lib/tmpfiles.d/samadam.conf

# setup systemd.environment-generator
install -Dm755 "$SRCDIR"/env-generator \
               "$DESTDIR"/usr/lib/systemd/system-environment-generators/10-samadam
EOF

chmod +x ./filesystem-bootstrap
```

Now we create a tarball of the bare files and the installer script for use as our source for building the package.

```sh
fakeroot ./filesystem-bootstrap &&
cd         build                &&

fakeroot tar cJpf $BUILDROOT/src/filesystem-{{ versions.filesystem }}.tar.xz . &&

cd ../.. &&
rm -rf filesystem-{{ versions.filesystem }}
```
