Dedupv1 uses a couple of Libraries for different purpose. Some are just bindings (e.g. different types of indices), some are only for testing and some are used all over dedupv1d. This page tries to seperate the libs by their usage and describes what of the different libraries is used.

## System wide used Libs

### apache Log4Cxx

C++ version of Log4J. This library is not used in release builds as it is not stable. We have seen it causing segmentation faults.

Links:

* [[http://logging.apache.org/log4cxx/index.html]] (Homepage)

Files in thirdparty:

* apache-log4cxx-0.10.0.tar.gz
* apache-log4cxx-0.10.0.patch
* apache-log4cxx-configure-mac.patch

Installed by:

* install_libs.py
  * log4cxx
  * In any mode on any OS

### google gflags

This library makes it easy to create CLIs with options and parameters.

Links:

* [[http://code.google.com/p/google-gflags/]] (Homepage)
* [[http://google-gflags.googlecode.com/svn/trunk/doc/gflags.html]] (Documentation)

Files in thirdparty:

* gflags-1.3.tar.gz (Is it needed any more? We install 1.4 and the patch)
* gflags-1.4.tar.gz
* gflags_stripped_help.patch

Installed by:

* install_libs.py
  * gflags
  * In any mode on any OS

### google perftools

This labrary gives a improved malloc, which works much faster then the normal one. It also includes a heap-checker, heap-profiler and cpu-profiler. More on this topic is explained in [[Profiling]].

Links:

* [[http://code.google.com/p/google-perftools/]] (Homepage)

Files in thirdparty:

* google-perftools-1.6.tar.gz

Installed by:

* install_libs.py
  * tcmalloc
  * In any mode on OS Linux

### Google Protobuffer

This library allows it to generate classes representing network messages. Using a simple syntax it is possible to describe the required and optional fields of each message and to give it an identifier. Dedupv1d uses it e.g. for serialisation for the indices. (Perhaps we should put it in indices.)

Links:

* [[http://code.google.com/p/protobuf/]] (Homepage)

Files in thirdparty:

* protobuf-2.3.0.tar.gz

Installed by:

* install_libs.py
  * protobuf
  * In any mode on any OS

### protobuf Json

Serialize Probuf messages as JSon. Used in dedupv1_support.

Links:

* [[http://code.google.com/p/protobuf-json/]] (Homepage)

Files in thirdparty:

* protobuf-json.tar.gz

Installed by:

* install_libs.py
  * protobuf_json
  * In any mode on any OS

### Json CPP

A library to read/write JSon-compatible data in C++.

Links:

* [[http://jsoncpp.sourceforge.net/]] (Homepage)

Files in thirdparty:

* jsoncpp-src-0.5.0.tar.gz
* jsoncpp.patch

Installed by:

* install_libs.py
  * jsoncpp
  * In any mode on any OS

### Regular Expressions Engine for C++

Fast Regular Expressions in C++.

Links:

* [[http://code.google.com/p/re2/]] (Homepage) **check please!**

Files in thirdparty:

* re2-5e488cdeff79.tar.gz
* re2-Makefile.patch

Installed by:

* install_libs.py
  * re2
  * In any mode on any OS

### SCST

Linux SCSI Framework. We use it to generate our iSCSI devices and (for testing) to generate local devices.

Links:

* [[http://scst.sourceforge.net/]] (Homepage)

Files in thirdparty:

* scst.tar.gz
* scst_iscsi_cmnd_tx_end.patch
* scst_iscsi_initd.patch
* scst_local_debug.patch
* scst_perm.patch

Installed by:

* install_libs.py
  * scst
  * In any mode on OS Linux

### Threading Building Blocks

Very powerfull library from Intel. It gives us atomic accessible variables and datastructures accessible concurrently. What else doe we use of this lib?

Links:

Files in thirdparty:

* tbb30_131oss_src.tgz

Installed by:

* install_libs.py
  * tbb
  * In any mode on any OS

### Google Sparsehash

This libraray gives two hashtable and set implementations, one of each designed to consume few memory and one to be fast.

Links:

* [[http://code.google.com/p/google-sparsehash/]] (Homepage)
* [[http://google-sparsehash.googlecode.com/svn/trunk/doc/index.html]] (Documentation)

Files in thirdparty:

* sparsehash-1.7.tar.gz

Installed by:

* install_libs.py
  * sparsehash
  * In any mode on any OS

### Apache Portable Runtime

A Library with a couple of usefull classes, e.g. for resource and thread managing. We use the resource management e.g. for the Chunk-Object, so there is a number of pre existing objects which are filled and we do not generate new ones. This is faster then using new. 

Links:

* [[http://apr.apache.org/]] (Homepage)

Files in thirdparty:

* apr-1.3.8.tar.gz
* apr-util-1.3.9.tar.gz

Installed by:

* install_libs.py
  * apr and apr_util
  * In any mode on any OS

### cryptopp

Crypto Library for C++. We use the SHA1-Implementation for the fingerprints.

Links:

* [[http://www.cryptopp.com/]] (Homepage)

Files in thirdparty:

* cryptopp561.zip
* cryptopp_algparam.h.patch
* cryptopp_algparam.h.patch_2
* cryptopp_misc.h.patch

Installed by:

* install_libs.py
  * cryptopp
  * In any mode on any OS

### Lib Micro HTTP Deamon

With this library it is possible to generate a very tiny http deamon. Used to make the Monitors available from outside.

Links:

* [[http://www.gnu.org/software/libmicrohttpd/]] (Homepage)

Files in thirdparty:

* libmicrohttpd-0.9.4.tar.gz
* libmicrohttpd_macosx.patch

Installed by:

* install_libs.py
  * mhd
  * In any mode on any OS

### simplejson

JSon support for python. At least beginning at python 2.6.6 it is part of python under the name json. This lib is used to access the monitors by anything in dedupv1_util.

Links:

* [[https://github.com/simplejson/simplejson]] (Homepage)
* [[http://docs.python.org/library/json.html]] (Documentation of json)

Files in thirdparty:

* simplejson-2.0.9.tar.gz

Installed by:

* install_libs.py
  * simplejson
  * In any mode on any OS

### libunwind

This Library allows to detect the call-chain a process is in. this way we could not only print error-messages pointing to the line where the error happend, but also the whole call chain. We do not use this lib, bit google perftools does.

Links:

* [[http://www.nongnu.org/libunwind/]] (Homepage)

Files in thirdparty:

* libunwind-0.99-beta.tar.gz

Installed by:

* install_libs.py
  * libunwind
  * In mode on OS Linux

## Indices

### bzip2

bzip2 is library for data compression used by some indices (e.g. tocyo cabinett). Even if this lib is available on nearly every system we bring our own version. This way we are able to controll which verion it is, that we use.

Links:

* [[http://www.bzip.org/]] (Homepage)

Files in thirdparty:

* bzip2-1.0.5.tar.gz

Installed by:

* install_libs.py
  * bz2
  * In any mode on any OS

### Snappy

Compression library of google designed to be very fast with lower compression ratio. Can be used to compress Container Storage.

Links:

* [[http://code.google.com/p/snappy/]] (Homepage)

Files in thirdparty:

* snappy-1.0.1.tar.gz

Installed by:

* install_libs.py
  * snappy
  * In any mode on any OS

### Kyoto Cabinett

Kyoto Cabinet is a Database implementation designed for mutithreaded access.

This Library is only used in research, as it is GPL. A comercial version is available, but it seems that we do not use this kind of index as it has no advantages for us.

Links:

* [[http://fallabs.com/kyotocabinet/]] (Homepage)

Files in thirdparty:

* kyotocabinet-1.2.55.tar.gz

Installed by:

* install_libs.py
  * kc
  * in research

### SQLite

Sqlite is a in-process database, which is very efficient. It can be used e.g. as block index.

Links:

* [[http://www.sqlite.org/]] (Homepage)

Files in thirdparty:

* sqlite-autoconf-3070602.tar.gz

Installed by:

* install_libs.py
  * sqlite
  * In any mode on any OS

### Tokyo Cabinett

Tokyo Cabinett offers an in-process database, which is quite fast. It seems to be less efficient as sqlite, as it produces more IO per write access as sqlite. It can be used e.g. as block index.

Links:

* [[http://fallabs.com/tokyocabinet/]] (Homepage)

Files in thirdparty:

* tokyocabinet-1.4.46.tar.gz

Installed by:

* install_libs.py
  * tc
  * In any mode on any OS

### py-tcdb

Python bindings for Tokio Cabinett library. Used by dedupv1_support to check tokio cabinet indices.

Links:

Files in thirdparty:

* py-tcdb-0.3.tar.gz
* py-tcdb.patch

Installed by:

* install_libs.py
  * tcb_py
  * In any mode on any OS

## Compile

### Scons

Scons build system is something similar to make, but better configureable using python. I think on nearly every system we use the integrated version of scons.

Links:

* [[http://www.scons.org/]] (Homepage)

Files in thirdparty:

* scons-2.0.0.final.0.tar.gz

Installed by:

* manually (normally using a package for the OS)

### localversion_fix.patch

Ubuntu 10.4. had a bug in the name of the kernel. This patch repairs it. Used in [[Howto-compile-and-patch-Linux-2.6.35]].

Links:

Files in thirdparty:

* localversion_fix.patch

Installed by:

* not installed

## Testing

### google test

Google Test is a unit testing library for C++, similar to JUnit for Java.

Links:

* http://code.google.com/p/googletest/ (Homepage)
* http://code.google.com/p/googletest/wiki/Documentation (Documentation, begin with Primer)

Files in thirdparty:

* gtest-1.5.0.tar.gz

Installed by:

* install_libs.py
  * gtest
  * In mode test on any OS
  * gtest_prod is installed in any other mode and on any OS and installs only a dummy header

### googlemock

Google Mock is used inside testing to create Mock-Objects. This objects have the same interface as an other object (e.g. an index) but use only dummy implementation. Using a mock object it is possible to describe in the testcases which method calls with which parameters are expected and what the Mock-Object shall reply. 

Links: 

* [[http://code.google.com/p/googlemock]] (Homepage)
* [[http://code.google.com/p/googlemock/wiki/ForDummies]] (Introduction)

Files in thirdparty:

* gmock-1.5.0.tar.gz

Installed by:

* install_libs.py
  * gmock
  * In mode test on any OS

### dmeister-unittest-xml-reporting

Generates reports that jenkins understands out of the python unit and system tests.

Links:

Files in thirdparty:

* dmeister-unittest-xml-reporting-1.0.3-9-gb6b1ce5.tar.gz

Installed by:

* install_libs.py
  * xmlreporting
  * In mode test on any OS

### Valgrind

Valgrind allow us to scan for memory while running dedupv1d. This is only usable in quite small runs, as it slows down the system dramatically. **I do not know why and where we need the headers...**

Links:

* [[http://valgrind.org/]] (Homepage)

Files in thirdparty:

* valgrind-header.tar.gz

Installed by:

* install_libs.py
  * valgrind
  * In any mode on any OS

### cpplint

Style Check for C++ Code.

Links:

* http://google-styleguide.googlecode.com/svn/trunk/cpplint/cpplint.py (File at google)

Files in thirdparty:

* cpplint (directory)

Installed by:

* not installed, directly used by hudson

### dmeister-linenoise

Makes it possible to build o programm offering an own command line. This is patched by dirk. Used by dedupv1_debug.

Links:

* [[https://github.com/dmeister/linenoise]] (GitHub project of Dirk)

Files in thirdparty:

* dmeister-linenoise-17b7547.tar.gz

Installed by:

* install_libs.py
  * linenoise
  * In any mode on any OS

### duma

Library to detect buffer overruns and underruns in C/C++. Has never delivered good results and can be removed.

Links:

* http://duma.sourceforge.net/ (Homepage)

Files in thirdparty:

* duma-2.5.15.tar.gz

Installed by:

* install_libs.py
  * duma
  * In mode testing on OS Linux

## System Tests

### compilebench

File System Benchmark by simulating the IO-Behaviour of a Linux Kernel Compilation.

Links:

* [[http://oss.oracle.com/~mason/compilebench/]] (Homepage)

Files in thirdparty:

* compilebench-0.6.tar.bz2

Installed by:

* install_libs.py
  * compilebench
  * In mode test on any OS

### fspopulate

Populates a file system with random data in different sized files.

Links:

* [[http://linuxgazette.net/153/pfeiffer.html]] (Description in Linux Gatette) **ask Björn if this is right**

Files in thirdparty:

* fspopulate.tar.gz

Installed by:

* install_libs.py
  * fspopulate
  * In mode test on OS Linux

## Documentation

### doxygen

Generates API Documentation of base, core and dedupv1d. Using Doxyfile.fullDiagramms in repository also call graphs and dependency graphs are generated.

Links:

* [[http://www.stack.nl/~dimitri/doxygen/]] (Homepage)
* [[http://www.stack.nl/~dimitri/doxygen/commands.html]] (List of the commands known by doxygen)

Files in thirdparty:

* doxygen-1.7.1.src.tar.gz

Installed by:

* manually (most properbal using a package for the used OS)

## To be removed

### pyserial

No more used. **Remove it**

Links:

Files in thirdparty:

* pyserial-2.5-rc2.tar.gz

Installed by:

* **unknown**

### elementtree

No more used. **Remove it**

Links:

Files in thirdparty:

* elementtree-1.2.6-20050316.tar.gz

Installed by:

* **unknown**

### linux-headers for SCST

**Can be removed**

Links:

Files in thirdparty:

* linux-headers-2.6.28-15-scst.tar.gz

Installed by:

* **unknown**
