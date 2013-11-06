Advanced SEV features support MySQL database interactions.  Users wishing to utilize this must install MySQL and the MATLAB/MySQL driver **_mym__**.  Both are available for free.  

Instructions for downloading and installing Apache's MySQL server are provided below for [Mac OS X](#macosx) and [Windows](#windows) operating system. 

Instructions for downloading **_[mym](#mym)_** are directly below.


# <a name="mym"></a>mym Installation

Go to http://bote.wikidot.com/mysql-install

Click on the link to download mYm and the Windows .msi setup file. This will be mym version 1.0.8, not the latest version.


# MySQL Installation


## <a name="macosx"></a>Mac OS X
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


## <a name="windows"></a>Windows 

Windows users should use http://dev.mysql.com/downloads/windows/

Click on the first link, "MySQL Installer."
Download the version that best fits your system (in my case, it was the 32-bit installer).
You can bypass signing up for an Oracle account by clicking, "No thanks, just start my download" at the bottom.

Open the installer file and follow the dialog boxes.

### Jason's install choices:
* Developer Default
* Everything checked except for Visual Studio 2008, 2010, 2012

### Jason's MySQL Server Configuration
* Development Machine
* Port number 3306
* No advanced options

Pick a root password and a Windows Service Name. Choose Standard System Account.