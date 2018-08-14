Welcome to the learning-center-management wiki!  This is a page in construction.  For the moment, we have a demo gif that will help you use the command line interface program, main2.sh

![Alt Text](https://github.com/dnaneet/learning-center-management/blob/master/demo.gif)

### Operation
The following files should be in the same directory:
* main2.sh: This is the main script that "runs" things.
* 24.sh: This is the script that receives user input and saves in daily .csv files
* info.sh: Script that provides information about the program.  More like an "About us" file.
* user_input.sh: Receives user input or feedback and writes to daily .csv files.

### Back-up data to cloud
It is recommended to use [dropbox-uploader](https://github.com/andreafabrizi/Dropbox-Uploader) or some such other script to back-up any daily data collected to the cloud, via a scheduled cron job.

