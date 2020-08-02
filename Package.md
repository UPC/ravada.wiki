We are trying to use dist::zilla as a tool to ease the packaging process.

# Dependencies

## Debian dependencies

Install those with sudo apt install _libpackage-name-perl_

* libdevel-checkbin-perl
* libfile-chdir-perl
* libdist-zilla-plugin-changelogfromgit-perl
* libdist-zilla-plugin-githubmeta-perl
* libdist-zilla-plugin-readmefrompod-perl
* libgit-wrapper-perl
* libmodule-build-tiny-perl
* libmoosex-has-sugar-perl
* libsafe-isa-perl
* libset-scalar-perl
* libtest-checkdeps-perl
* libtext-diff-perl
* libtest-fatal-perl
* libtest-most-perl
* libtest-requires-perl
* libtypes-path-tiny-perl

## CPAN deps

Install those with sudo cpanm _Package::Name_

* Dist::Zilla::Plugin::CopyFilesFromBuild
* Pod::Markdown::Github
* Dist::Zilla::PluginBundle::Git

# Test

`$ sudo dzil test`