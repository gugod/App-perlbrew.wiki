# Perlbrew

perlbrew is an admin-free perl installation management tool. The latest version
is 0.91, read the release note: [[Release 0.91]].

## Install, quickly

Copy & Paste this line into your terminal:

    \curl -L https://install.perlbrew.pl | bash

Or, if your system does not have curl but something else:

    # Linux
    \wget -O - https://install.perlbrew.pl | bash
    
    # FreeBSD
    \fetch -o- https://install.perlbrew.pl | sh

If you prefer to install with cpan, there are two steps:

    sudo cpan App::perlbrew
    perlbrew init

If it is installed with cpan, the perlbrew executable should be installed as
`/usr/bin/perlbrew` or `/usr/local/bin/perlbrew`. For all users who want to use
perlbrew, a prior `perlbrew init` needs to be executed.

The default perlbrew root directory is `~/perl5/perlbrew`, which can be changed
by setting `PERLBREW_ROOT` environment variable before the installation and
initialization. For more advanced installation process, please read [the
perlbrew document](http://metacpan.org/module/App::perlbrew).

### Install, other ways

If you use [Sparrow](https://metacpan.org/pod/Sparrow) there is sparrow plugin named [perlbrew](https://github.com/melezhik/perlbrew) to install perlbrew. It's poorly tested but proved to be working for Ubuntu/Debian platforms.

If you are using Windows, please take a look at [Berrybrew](https://github.com/stevieb9/berrybrew)

## What is perlbrew

perlbrew is a tool to manage multiple perl installations in your
`$HOME` directory. They are completely isolated perl universes.
This approach has many benefits:

- No need to run `sudo` to install CPAN modules, any more.
- Try the monthly released new perls with ease and learn new language features.
- Test your code against different perl versions.
- Leave vendor perl (the one that comes with OS) alone and avoid multiple hazards
  - Vendor perl usually serves its own purposes, and it might be a bad idea to mess it up too much.
  - Especially PITA when trying to upgrade system perl.
  - Some vendors [introduced their own perl bugs](http://web.archive.org/web/20110809020042/http://perlnews.org/2011/04/dealing-with-xcode-4-and-cpan-breakage/), [twice](http://www.theregister.co.uk/2009/02/16/apple_update_perl_breakage/)!
- Hacking perl internals.
- Just to keep up with fashion.

You may optionally chose alternative places for installation, or even let multiple uses share the whole perlbrew environment.

## perlbrew is simple

To install the latest stable release, and use it from now on:

    perlbrew install perl-5.16.0
    perlbrew switch perl-5.16.0

To play with the bleeding-edge version, but only in the current shell:

    perlbrew install perl-blead
    perlbrew use perl-blead

Runs `myprogram.pl` against all installations of perl, especially helpful when running tests:

    perlbrew exec perl myprogram.pl

For basic usage cheatsheet:

    perlbrew -h

For more descriptions about commands,

    perlbrew help

## Articles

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
[80 contributors](https://github.com/gugod/App-perlbrew/contributors) and
growing.  The code repository is located on
[github](https://github.com/gugod/App-perlbrew). Feel free to send a
bug report, a pull request, or a beer. Everything helps :)
