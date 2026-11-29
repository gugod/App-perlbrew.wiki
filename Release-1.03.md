Perlbrew Release 1.03
=====================

perlbrew 1.03 was released at 2026-11-29T15:09:42+0900 with these  changes:

- Thanks to our contributors: Matthew Persico, Stevan Little, darrenf-adz
- fix: syntax error in the fish integration. PR #854.
- No longer depends on ExtUtils::MakeMaker. PR #856.
- on macOS, detection of CPU arch depends on `uname` command instead of /usr/bin/perl. Github Issue #861.
- Prevent rm aliases from affecting perlbrew switch. PR #878.
- Pin commit id when doing install-{cpm,cpanm,patchperl}. PR #888.


