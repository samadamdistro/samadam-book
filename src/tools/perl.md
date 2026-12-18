# Perl

[Perl Home Page](https://www.perl.org)

### Description

> Perl is a highly capable, feature-rich programming language with over 30 years of development. Perl runs on over 100 platforms from portables to mainframes and is suitable for both rapid prototyping and large scale development projects.

### Build commands

```sh
tar --no-same-owner -xf /src/perl-{{ versions.perl }}.tar.xz &&
cd                       perl-{{ versions.perl }}            &&

sh Configure -des                                        \
             -Dprefix=/usr                               \
             -Dvendorprefix=/usr                         \
             -Dprivlib=/usr/lib/perl5/{{ versions.perl_short }}/core_perl     \
             -Darchlib=/usr/lib/perl5/{{ versions.perl_short }}/core_perl     \
             -Dsitelib=/usr/lib/perl5/{{ versions.perl_short }}/site_perl     \
             -Dsitearch=/usr/lib/perl5/{{ versions.perl_short }}/site_perl    \
             -Dvendorlib=/usr/lib/perl5/{{ versions.perl_short }}/vendor_perl \
             -Dvendorarch=/usr/lib/perl5/{{ versions.perl_short }}/vendor_perl &&

make         &&
make install &&

cd .. &&
rm -rf perl-{{ versions.perl }}
```
