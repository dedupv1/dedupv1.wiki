# Create a new service with supervise

On the firmware, daemontools with svscan/supervise is used for services.

Official documentation:
http://cr.yp.to/daemontools/faq/create.html

##The easy way
1. Copy /var/service/cron to /ramfs/your-new-service-name
1. Edit your-new-service-name/run and enter the steps which are needed to start the new program
1. **VERY IMPORTANT: THE PROGRAM MAY NOT DETATCH ITSELF FROM THE TERMINAL, IT HAS TO BE ON FOREGROUND OR SVSCAN WILL START THE SERVICE ENDLESS**
1. check your-new-service-name/log/run for commands where the stdio from the program should go to (most of the time, to the logger). Expand the example for your needs.
1. move your-new-service-name to /var/service/your-new-service-name

That's it.

## How do I create a service directory?

Answer: The only required component of your service directory is an executable file, ./run, that runs your daemon in the foreground, exiting when your daemon exits. Normally ./run is mode 755, and the directory itself is mode 755.

Typically ./run is a shell script. For example:

     #!/bin/sh
     echo starting
     exec clockspeed

The exec here tells sh to replace itself with clockspeed. This lets the system administrator use svc to send signals directly to clockspeed.

You can use envdir to set environment variables according to files in a specified directory, typically ./env:

     #!/bin/sh
     exec envdir ./env ./run2

This provides a convenient, easily automated mechanism for daemon configuration.

Other useful tools for ./run: envuidgid, setuidgid, softlimit, and setlock.

It is generally not a good idea to use shell pipelines:

     #!/bin/sh
     generate-crucial-data | log-crucial-data

If log-crucial-data fails to start up, any data already written to the pipe by generate-crucial-data will be discarded. To fix this problem, use a separate log. 

##How do I create a service directory with a log?

Answer: Make your service directory sticky (mode 1755), for compatibility with daemontools versions before 0.75. Create a ./log subdirectory of the service directory. Create a ./log/run script that runs the logging program.

svscan will create a pipe from your daemon to the logging program. For example, if ./run contains

     #!/bin/sh
     exec generate-crucial-data

and ./log/run contains

     #!/bin/sh
     exec log-crucial-data

then output from generate-crucial-data will be fed to log-crucial-data. Each program is separately supervised: log-crucial-data will be restarted if it dies, and generate-crucial-data will be restarted if it dies.

A common choice of logging program for ./log/run is multilog:

     #!/bin/sh
     exec multilog t ./main

This example adds a timestamp to each line and saves the results to an automatically rotated log directory, ./log/main.

You can use setuidgid to run the logging program under a non-root account:

     #!/bin/sh
     exec setuidgid cruxlog multilog t ./main

You will have to create a ./log/main directory owned by that account; multilog will not have permission to create ./log/main.

If your daemon sends log messages to descriptor 2, you should redirect descriptor 2 to descriptor 1 in ./run:

     #!/bin/sh
     exec 2>&1
     exec envuidgid tinydns envdir ./env softlimit -d300000 /usr/local/bin/tinydns
