# One request

`sudo perl -d:NYTProf bin/rvd_back.pl --no-fork --debug --run-request=1483`

# A test

    $ sudo bash
    # export PERL5LIB=/home/frankie/src/ravada/blib/lib
    # perl -w -d:NYTProf t/nodes/60*t

# Reporting

After running the profiler get the reports

    $ nytprofcg
    $ kcachegrind nytprof.callgrind

