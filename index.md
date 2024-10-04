# Perlbrew

perlbrew is an admin-free perl installation management tool. The latest version
is 1.00, read the release note: [[Release 1.00]]. Also, check out the special releasse notes: [[Perlbrew 1.00]].

For a quick installation, do this:

    \curl -L https://install.perlbrew.pl | bash

Check the document of [[Installation]] for more descriptions and options.

## Quickstart

After installing perlbrew itself, now it is time to install some versions of perl

To install the latest stable release, and use it as default in the current shell and in all future shell sessions.

    perlbrew install perl-5.36.1
    perlbrew switch perl-5.36.1

To play with the bleeding-edge version, but only in the current shell:

    perlbrew install perl-blead
    perlbrew use perl-blead

Runs `myprogram.pl` against all installations of perl, especially helpful when running tests:

    perlbrew exec perl myprogram.pl

For basic usage cheatsheet:

    perlbrew -h

For more descriptions about commands,

    perlbrew help

## What is perlbrew

perlbrew is a tool to manage multiple perl installations in your
`$HOME` directory (or wherever you specify). They are completely
isolated perl universes, and has no relationship with system perl, or
between each others.

This approach has many benefits:

- No need to run `sudo` to install CPAN modules, any more.
- Try the monthly released new perls with ease and learn new language features.
- Test your code against different perl versions.
- Avoid some usual hazards when using verndor perl (the one that comes with OS) for running your app, for example:
  - Vendor perl usually serves its own purposes, and it might be a bad idea to mess it up too much. upgrade CPAN modules provided by vendor might already be a bad idea.
  - Upgrading vendor perl usually comes with upgrade of all CPAN modules that comes with it -- which may not be desired.
  - Some vendors [introduced their own perl bugs](http://web.archive.org/web/20110809020042/http://perlnews.org/2011/04/dealing-with-xcode-4-and-cpan-breakage/), [twice](http://www.theregister.co.uk/2009/02/16/apple_update_perl_breakage/)!
- For hacking perl internals, and thus required to install multilpe versions from specific commits in perl5.git
- Just to keep up with fashion and use the latest perl release all the time.

You may optionally chose alternative places for installation, or even let multiple uses share the whole perlbrew environment.

## Articles

- [[perlbrew install skaji-relocatable-perl]]
- [[Perlbrew 1.00]]
- [[Installation]]
- [[The Discussion forum of perlbrew project]]
- [[Deploying Perl bindings from tools installed with Homebrew on OS X]]
- [[Perlbrew Configuration]]
- [[Reinstall All Modules On New Perl]]
- [[Install a sitecustomize.pl file with perlbrew]]
- [[Perlbrew 中文簡介]]
- [[Perlbrew development and the git flow]]
- [[Perlbrew In Shell Scripts]]
- [[Perlbrew and Friends]]
- [[perlbrew ing on $OS]]
- [[FixLion]] Read this if you having issue build new perl on Mac OS X 10.7 (Lion)

## More Articles

- [How to install Perlbrew on Fedora 20 and use it with (m)ksh](https://logicgrimoire.wordpress.com/2014/12/30/how-to-install-perlbrew-on-fedora-20-and-use-it-with-mksh/)
- [インストール: Perl | Perlbrewでお手軽インストール](https://senooken.jp/post/2020/10/14/)
- [Runing a perl program via cron](http://johnbokma.com/blog/2019/03/08/running-a-perl-program-via-cron.html) by [@john_bokma](https://twitter.com/john_bokma)
- [Bootstrapping Perl](https://altreus.blogspot.com/2017/02/bootstrapping-perl.html) by Altreus
- [FreeBSD9 に Perl 環境をインストール](http://oooooooo.hatenablog.com/entry/2013/12/03/224109) by oooooooo
- [How to Install Perlbrew and Manage Multiple Versions of Perl 5 on CentOS 7 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-perlbrew-and-manage-multiple-versions-of-perl-5-on-centos-7)
- [perlbrewで構築するPerl環境](https://qiita.com/suesan/items/008da775f066a323bddb) by [@suesan](https://qiita.com/suesan)
- [Getting started with Perlbrew](https://opensource.com/article/18/7/perlbrew)
- [Managing Multiple Perl 5 Installations with Perlbrew (BSD Magazine, Volume 12, n. 1, issue 01/2018)](https://bsdmag.org/download/build-scalable-monitoring-system-grafana-influxdb-riemann/)

## Development

perlbrew has always been improving, it is an open source project for
everyone to participate. There are currently over
[145 contributors](https://github.com/gugod/App-perlbrew/contributors) and
growing.  The code repository is located on
[github](https://github.com/gugod/App-perlbrew). Feel free to send a
bug report, a pull request, or a beer. Everything helps :)
