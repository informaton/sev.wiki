Advanced SEV features support MySQL database interactions.  Users wishing to utilize this must install MySQL and the MATLAB/MySQL driver **_mym_**.  Both are available for free.  

Instructions for downloading and installing Apache's MySQL server are provided below for [Mac OS X](#macosx) and [Windows](#windows) operating system. 

Instructions for downloading **_[mym](#mym)_** are directly below.

# <a name="mym"></a>mym Installation

**_mym_** is a MATLAB-MySQL connector.

1. Download [mym](http://sourceforge.net/projects/mym/) from the source forge site.
Windows users can go to the Github [repository](https://github.com/datajoint/mym)

2. Setup MATLAB compiler to compile mym.
MATLAB's mex compiler requires a C/C++ compiler on the operating system.  These C/C++ compilers are freely available for Linux, Mac OS X, and Windows operating systems.
Note: Macintosh users may need to make the following changes if mex does not work correctly within MATLAB: change the /Applications/MATLAB_R2011b.app/bin/mexopts.sh 
references to g++-4.2 and gcc-4.2 to just be g++ and gcc
For Windows users who downloaded the Github repository, type "mymSetup" in MATLAB. This will automatically cleanup duplicate versions of mym and compile the mym library.

3. The zlib package is required for compilation as well.  This can be found at http://www.zlib.net/
Linux users can use `yum install zlib-devel` to install the RPM package.

4. mex compile the mym library

  _Option 1_
 - mex -I/Volumes/Server HD/usr/local/mysql/include -L/Volumes/Server HD/usr/local/mysql/lib -lz -lmysqlclient mym.cpp

  _Option 2_ (If Option 1 fails)
 - mex -I/usr/local/mysql/include -L/usr/local/mysql/lib -lz -lmysqlclient mym.cpp

5. Copy **libmysqlclient.18.dylib** from the _mysql/lib_ directory to a directory in MATLAB's search path

Note: The directory containing mym.m must be in MATLAB's search path.  Instruction to add a folder to MATLAB's path can be found at http://www.mathworks.com/help/matlab/ref/addpath.html
It is also possible to add a path using the correct selection from MATLAB's menubar.

Windows users following the Github instructions: The mymSetup.m script generated a directory called "build". Copy the files in there to the same directory as your mym.m file.

# MySQL Installation

To Install MySQL on MacOSX with MATLAB interface 

Download and install [MySQL](http://dev.mysql.com/downloads/)

Note: <b>You can bypass signing up for an Oracle account by clicking, "No thanks, just start my download" at the bottom.</b>

Configuration notes can be found at http://bote.wikidot.com/mysql-install

## <a name="windows"></a>Windows 

Windows users should use http://dev.mysql.com/downloads/windows/

Click on the first link, "MySQL Installer."
Download the version that best fits your system (in my case, it was the 32-bit installer).

Open the installer file and follow the dialog boxes.

### Minimum Installation choice
The following configuration is for users who only want to use MySQL with SEV on their own system.

* Installation: Setup type: Server Only
* Configuration: Config Type: select Development
* Configuration: Uncheck TCP/IP support
* MySQL Server Configuration root password: <b>root</b>

### Jason's install choices:
* Server Only

### Jason's MySQL Server Configuration
* Development Machine
* Port number 3306
* No advanced options

Pick a root password (like '1234', we will change it immediately). Choose Standard System Account.

To remove password, connect to mysql as user root (use one of the two following methods)

    login as root and start mysql using mysql -p, enter current root password<br>
    login as self and start mysql using mysql -u root -p, enter current root password
>mysql> set password = password('');


## <a name="macosx"></a>Mac OS X

# Starting MySQL server

The MySQL database must be running before any database functionality can be used.  A good solution is to ensure that MySQL is configured to start up during your operating system's boot-up process.  

## Windows

* To start MySQL server after installation: http://dev.mysql.com/doc/refman/5.1/en/windows-server-first-start.html

* To configure MySQL to startup with Windows as a service: http://dev.mysql.com/doc/refman/5.1/en/windows-start-service.html

## Mac OS X

Mac OS X users access MySQL start-up preferences from the System Preferences panel.  

1. Click on the apple in the top left corner of the desktop

1. Select <b>System Preferences</b>

1. Select <b>MySQL</b> from the <b>Other</b> category in the System Preferences home window.

1. If MySQL is not running, click <b>Start MySQL Server</b>

1. Check the box <i>Automatically Start MySQL Server on Startup</i> to have MySQL start automatically on startup.

1. Close the System Preferences panel.

# Test your setup