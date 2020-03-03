Trying to build a debian package
# dzil dhmakeperl

Trying to install dist::zilla and the plugin command dhmakeperl.

Pros:
* Creates files for you
* I managed  to create a package

Cons:
* The scripts, etc and other directories are not packaged

# ExtUtils::MakeMaker;

I copied the file Makefile.PL created by dzil dhmakeperl. It lacked scripts so I added like this:

`EXE_FILES => [ "script/rvd_back", "script/rvd_front"]`

Those got copied to /usr/bin and I coulnd't find a way to copy to /usr/sbin but we at least we have something.

It is not easy to create the config files, I found advice about Module::Build .

# Module::Build

Tried for a while. It looks like it is deprecated, back to square 1

