# Basic
Installing mYm.

Go to http://bote.wikidot.com/mysql-install

Click on the link to download mYm and the Windows .msi setup file. This will be mym version 1.0.8, not the latest version.

Alternatively,
To Install MySQL on MacOSX with Matlab interface

1.  D/L MySQL
2.  D/L XCode
3.  D/L Matlab
4.  D/L mym (Matlab interface kit for MySQL)
4.  Setup Matlab compiler - change the
/Applications/MATLAB_R2011b.app/bin/mexopts.sh
references to g++-4.2 and gcc-4.2 to just be g++ and gcc
5.  mex compile the mym library as such
%this worked at first, and then later on did not work
%mex -I/Volumes/Server HD/usr/local/mysql/include -L/Volumes/Server HD/usr/local/mysql/lib -lz -lmysqlclient mym.cpp

%this worked last time I tried... go figure
mex -I/usr/local/mysql/include -L/usr/local/mysql/lib -lz -lmysqlclient mym.cpp
6.  copy libmysqlclient.18.dylib from the mysql/lib directory to a directory in Matlab's search path

# Advanced

Advanced SEV features utilize a MySQL database.  Apache's MySQL may be downloaded for free from the mysql website.

## Mac OS X
To Install MySQL on MacOSX with MATLAB interface

1.  D/L MySQL
2.  D/L XCode
3.  D/L Matlab
4.  D/L mym (Matlab interface kit for MySQL)
4.  Setup Matlab compiler - change the 
/Applications/MATLAB_R2011b.app/bin/mexopts.sh 
references to g++-4.2 and gcc-4.2 to just be g++ and gcc
5.  mex compile the mym library as such

  _This worked at first, and then later on did not work_
  - mex -I/Volumes/Server HD/usr/local/mysql/include -L/Volumes/Server HD/usr/local/mysql/lib -lz -lmysqlclient mym.cpp

 _This worked last time I tried... go figure_
  - mex -I/usr/local/mysql/include -L/usr/local/mysql/lib -lz -lmysqlclient mym.cpp
6.  Copy libmysqlclient.18.dylib from the mysql/lib directory to a directory in MATLAB's search path


## Windows 
Windows users should use http://dev.mysql.com/downloads/windows/

Click on the first link, "MySQL Installer."
Download the version that best fits your system (in my case, it was the 32-bit installer).
You can bypass signing up for an Oracle account by clicking, "No thanks, just start my download" at the bottom.

Open the installer file and follow the dialog boxes.
### My install choices:
* Developer Default
* Everything checked except for Visual Studio 2008, 2010, 2012

### MySQL Server Configuration
* Development Machine
* Port number 3306
* No advanced options

Pick a root password and a Windows Service Name. Choose Standard System Account.



