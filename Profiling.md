# Profiling

## Monitors

See [[Profile Monitor]]

## Perftools Profiling

 * Compile the test suite/app with --perftools-profile
 * Before starting the app to be profiles define the Variable `CPUPROFILE` pointing to a not existing file to take the profiling output:

```
CPUPROFILE=/var/log/profile.prof
```

 * After stopping the app call `pperf` to evaluate the output. If you have choosen the outputfile as mentioned before and if have mesaured /opt/dedupv1/bin/dedupv1d then call

```
pperf /opt/dedupv1/bin/dedupv1d /var/log/profile.prof
```

 * In the interactive perf shell you can type `help` to get a list of known commands. If you want a call graph, just type `gv`. You need to have the programm `gv` to be installed to do so.

 * You can get more information at 
   * [[http://code.google.com/p/google-perftools/]] (Google Perftools Homepage)
   * [[http://google-perftools.googlecode.com/svn/trunk/doc/cpuprofile.html]] (Profiling CPU)
   * [[http://google-perftools.googlecode.com/svn/trunk/doc/heapprofile.html]] (Profiling Memory)
   * [[http://google-perftools.googlecode.com/svn/trunk/doc/heap_checker.html]] (Profiling Heap)

### Profile dedupv1d

 * Compile dedupv1d with `--perftools-profile` flag
 * Become user dedupv1d
 * Set `CPUPROFILE` envirioment flag
 * Start as app with `dedupv1_support start-app`
 * Register dedupv1d at SCST with `dedupv1_support register-all`
 * _Do whatever you want to do_
 * Stop via `bin/dedupv1_adm stop` or `bin/dedupv1_mon status change-state=stop`

## GNU Profiling

 * Compile the test suite/app with --gnu-profile
 * Execute the test suite/app
 * The execution should have generated an gmon.out file (e.g. in common/unit_test)
 * Analyze the gmon.out file using gprof. "Link":http://www.cs.utah.edu/dept/old/texinfo/as/gprof.html#SEC4
```
gprof build/debug/dedupv1_common_test/dedupv1_common_test common/test/gmon.out > dedupv1_common_test_profile.txt
```
