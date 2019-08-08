This tutorial cover the steps involved to generate exe file to install oxd-server as service on windows operating system. Then we will also see the procedure to install and uninstall oxd server from windows OS using the exe file.

## How to generate oxd-server.exe

We can generate `oxd-server.exe` directly from maven build of (oxd project)[https://github.com/GluuFederation/oxd]. Another way of generating exe is by using batch file. The point we should note here is that exe file can be only generated in windows OS. We are yet not successful to generate exe in OS other than windows (eg: linux). We will also discuss the challenges we are facing to generate EXE on linux. So let's see the EXE generation using maven first.

### EXE generation using maven

#### Prerequisites

1. Windows OS

We can generate EXE only on Windows OS. Other OS like linux, Mac etc can not be used for EXE generation.

1. Java 8+

Install [Java Standard Edition](http://www.oracle.com/technetwork/java/javase/downloads/2133151) version 8 or higher. Set `JRE_HOME` environment variable on windows.

1. Maven 3+

Download [maven](https://maven.apache.org/download.cgi) and follow the simple installation instructions. Ensure the `bin` directory is added to your PATH.

1. Git

Download and install [git](https://git-scm.com/).

1. Inno Setup

Download and install [Inno Setup](http://www.jrsoftware.org/isdl.php) on Windows OS. Set `INNOSETUP_HOME` environment variable pointing to home folder of Inno Setup installation (eg: `C:\Program Files (x86)\Inno Setup 5`).

#### Steps

1. Clone 4.0 version of oxd project from [Github](https://github.com/GluuFederation/oxd)

If you have `git` installed, just open a console and run below command to clone the project.
```
git clone https://github.com/GluuFederation/oxd.git
git checkout version_4.0
```

1. Open file ${OXD_HOME}/oxd-server/pom.xml and to generate exe using maven build set `skip.exe.generation` property to `false` and set path of `ISCC.exe` inside home folder of Inno Setup installation (eg: `C:\Program Files (x86)\Inno Setup 5\ISCC.exe`) in `inno.setup.path` property.

```
<skip.exe.generation>false</skip.exe.generation>
<inno.setup.path>C:/Program Files (x86)/Inno Setup 5/ISCC.exe</inno.setup.path>
```

1. Issue the below command to build oxd project
```
mvn clean install -Dmaven.test.skip=true
```
Depending on connection speed and computer performance, it may take a couple of minutes to download all required dependencies and build the project.

1. Once the project build is completed `oxd-server.exe` will be generated in `${OXD_HOME}/oxd-server/target` folder.

### EXE generation using batch file

If you are not interested in generating EXE using maven build of source code then exe file can be also generate from batch file (`oxd-create-win-service-exe.bat`) in oxd distribution : `https://ox.gluu.org/maven/org/gluu/oxd-server/4.0.b1/oxd-server-4.0.b1-distribution.zip`.

#### Prerequisites

1. Windows OS

We can generate EXE only on Windows OS. Other OS like linux, Mac etc can not be used for EXE generation.

1. Java 8+

Install [JRE](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) version 8 or higher. Set `JRE_HOME` environment variable on windows.

1. Inno Setup

Download and install [Inno Setup](http://www.jrsoftware.org/isdl.php) on Windows OS. Set `INNOSETUP_HOME` environment variable pointing to home folder of Inno Setup installation (eg: `C:\Program Files (x86)\Inno Setup 5`).

#### Steps

1. Extract `oxd-server-4.0.b1-distribution.zip` downloaded from `https://ox.gluu.org/maven/org/gluu/oxd-server/4.0.b1/oxd-server-4.0.b1-distribution.zip` in a directory and then change directory to bin folder of extracted zip.

1. Double click on `oxd-create-win-service-exe.bat` and this will generate `oxd-server.exe` outside `bin` folder. 

### OXD installation using exe file

1. To install oxd double click on `oxd-server.exe`.

1. The first page that will appear will ask whether install oxd as windows service or not. Select the checkbox to install OXD as service.

1. The second page will have license agreement which you need to accept before moving forward.

1. The final page will allow you select installation directory of oxd server.

If oxd is installed as windows server then the oxd server will start automatically after the windows machine is started and there is no need to start oxd manually.

### OXD uninstall

1. The installed OXD can be uninstalled from `Control Pannel--> Programs-->Uninstall a program`.

2. We can also uninstall OXD using `unins000.exe` inside oxd installation directory (eg: `C:\Program Files (x86)\oxd-server\unins000.exe`)

