Perlbrew Release 0.21
=====================

perlbrew 0.21 features these major changes:

- Improved `perlbrew list` command

## perlbrew list command improvements

The output of `perlbrew list` is slightly improved. A version number is displayed for those installations which cannot be told the version numbers from their names. For example:

    > perlbrew list
    * perl-5.12.3
      perl-5.13.10
      perl-5.14.0-RC2
      perl-blead (5.14.0)
      perl-v5.14.0-RC1-8-g2cf7ccf
      /usr/bin/perl (5.10.0)

The version number is accquired from `perl -e 'print $]'`, therefore it does not contain any RC number or git commit sha1.
