ReportViewer is a tool to analyze the Dedup report files.

##Required libraries
 - python-matplotlib
 - python-rrdtool

##Starting
``workspace/dedup-systest/tools python reportviewer.py``

ReportViewer will check if there are report files in the current directory.
If there aren't any report files in the current directory, a file dialog will open where you can select the directory of the report files.
Also you can give the report directory as a start parameter like this:

``workspace/dedup-systest/tools python reportviewer.py /home/tmp/test_iscsi_copy_data_2011-08-29_20-15-55/``

##Using ReportViewer
Double-click a report dataset on the left side.
Choose a file at the top.
With a double-click on another report dataset you can change the chosen report.

###The Graphs Modul
Click on Modules and choose Graphs.
Select a file on the top.
Double-click the value that you want to plot.
