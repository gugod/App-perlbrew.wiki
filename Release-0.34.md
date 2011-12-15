Perlbrew Release 0.34
=====================

perlbrew 0.34 is a maintenance release with some fixes, and some new stuffs.

- Awesome URLs:
  - The installer: http://install.perlberw.pl
  - The program: http://get.perlberw.pl
- Fix: remove duplicated items from the output of `perlbrew list`.
- New Command: self-install.
  - This is actually renamed from an undocumented command `install-perlbrew`
  - Plus it gets documented.
- Provide aditional bash completion control helper commands.
- Documentation fixes / typo corrections.
- alter MANPATHs, see GH #173
- Allow the representation like '@lib' te mean "a lib name under current perl.". See GH #153
