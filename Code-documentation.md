Dedupev1 is separated in different packages to separate the different layers of the Software:

* base: Here you find the basic data structures used in Dedupev1. None of the classes here have a special binding to Dedupev1, most of the things can also be used (and usefull) in other C++ projects. Here are e.g. bindings to the different types of databases placed, which can be used by block and chunk index.
* core: This are the dadupe core entities, which are designed to be used by the Dedupev1 Deamon and other components. In fact also parts of the deamon are used in other areas, as we often start more or less a whole dedup e.g. to repair things.
* dedupv1d: Here is the Dedupe deamon with the located. The code is separated in special classes to control the different areas, as virtual volumes, users or targets. Also the monitors, to read and write configurations, are placed here.
* contrib: Here you find the command line utilities, which are implemented in C++. These are mostly utilities to work on the data of a not running dedup.
* dedupv1_util: This ire the CLI-Tools to configure a running dedup (e.g. to change virtual devices…).
Before going into detail of the different parts of the source code, we need to understand some design patterns used in Dedupv1.


To be integrated:

* [[Atomic Commit for disk hash index]]
* [[Container Storage]] and [[Extending Container Storage]]
* [[Deprecated Ideas]]
* [[Fault Injection]]
* [[File Overview]]
* [[Firmware Tricks]]
* [[Lock ordering]]
* [[Logging]]
* [[Object lifecycle]]
* [[Profiling]]
* [[Raw SCST]]
* [[Target Params]]
