This tutorial cover the steps involved to generate EXE file for installation oxd-server as service on windows operating system. Here, we will also see the procedure to install and uninstall oxd-server on windows OS using the EXE file.

## How to generate OXD windows executable installation file (`oxd-server.exe`)

There are 2 ways of generating `oxd-server.exe`. The first one is to generate directly from maven build of [oxd project](https://github.com/GluuFederation/oxd). Another way of generating EXE is by using batch file. The important point we should note here is that EXE file can be only generated in windows OS. We are yet not successful to generate exe in OS other than windows (eg: linux). In this tutorial, we will also discuss the challenges we are facing to generate EXE on linux. So let's see the EXE generation using maven first.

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

If you are not interested in generating EXE using maven build of source code then you can also generate from batch file (`oxd-create-win-service-exe.bat`) in oxd distribution : `https://ox.gluu.org/maven/org/gluu/oxd-server/4.0.b1/oxd-server-4.0.b1-distribution.zip`. Follow below steps to generate EXE using batch file.

#### Prerequisites

1. Windows OS

   We can generate EXE only on Windows OS. Other OS like linux, Mac etc can not be used for EXE generation.

1. JRE 8+

   Install [JRE](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) version 8 or higher. Set `JRE_HOME` environment variable on windows.

1. Inno Setup

   Download and install [Inno Setup](http://www.jrsoftware.org/isdl.php) on Windows OS. Set `INNOSETUP_HOME` environment variable pointing to home folder of Inno Setup installation (eg: `C:\Program Files (x86)\Inno Setup 5`).

#### Steps

1. Extract `oxd-server-4.0.b1-distribution.zip` downloaded from `https://ox.gluu.org/maven/org/gluu/oxd-server/4.0.b1/oxd-server-4.0.b1-distribution.zip` in a directory and then change directory to the `bin` folder of extracted zip.

1. Double click on `oxd-create-win-service-exe.bat` file and this will generate `oxd-server.exe` outside `bin` folder. 

### OXD installation using EXE file

1. To install oxd double click on `oxd-server.exe`.

1. During installation first page that will appear will ask whether install oxd as windows service or not. Select the checkbox to install `oxd as service`.

1. The second page will have license agreement which you need to accept before moving forward.

1. The final page will allow you select installation directory of oxd server.

If installed as `windows service` then the oxd server will start automatically after the windows machine is started and there is no need to start oxd manually.

### OXD uninstall

1. The installed OXD can be uninstalled from `Control Pannel--> Programs-->Uninstall a program`.

2. We can also uninstall OXD using `unins000.exe` file inside oxd installation directory (eg: `C:\Program Files (x86)\oxd-server\unins000.exe`).


### OXD windows executable installation file generation in linux

In linux OS [Inno Setup](http://www.jrsoftware.org/isdl.php) can not installed directly as it is a windows executable file. For oxd EXE generation on linux OS, first we need to extract `Inno Setup` EXE using [Innoextract](http://constexpr.org/innoextract/) then we need to run
`ISCC.exe` (inside the extracted  `Inno Setup`) using [Wine](https://www.winehq.org/). We are getting below error when we are running `ISCC.exe` with wine.Here we also need to provide path of innosetup configuration file for oxd EXE generation (generate-oxd-exe.iss) in wine command. On windows command is working properly.

-- Command Executed
```
wine /tmp/app/ISCC.exe /Foxd-server /tmp/oxd/oxd-server/src/main/bin/generate-oxd-exe.iss
```
-- Error

```
0009:fixme:process:SetProcessDEPPolicy (1): stub
0009:fixme:process:SetProcessDEPPolicy (1): stub
Inno Setup 5 Command-Line Compiler
Unknown option: /tmp/oxd/oxd-server/src/main/bin/generate-oxd-exe.iss
Copyright (C) 1997-2015 Jordan Russell. All rights reserved.
Portions Copyright (C) 2000-2015 Martijn Laan
Inno Setup Preprocessor
Copyright (C) 2001-2004 Alex Yackimoff. All rights reserved.

[ERROR] Command execution failed.
org.apache.commons.exec.ExecuteException: Process exited with an error: 1 (Exit value: 1)
    at org.apache.commons.exec.DefaultExecutor.executeInternal (DefaultExecutor.java:404)
    at org.apache.commons.exec.DefaultExecutor.execute (DefaultExecutor.java:166)
    at org.codehaus.mojo.exec.ExecMojo.executeCommandLine (ExecMojo.java:804)
    at org.codehaus.mojo.exec.ExecMojo.executeCommandLine (ExecMojo.java:751)
    at org.codehaus.mojo.exec.ExecMojo.execute (ExecMojo.java:313)
    at org.apache.maven.plugin.DefaultBuildPluginManager.executeMojo (DefaultBuildPluginManager.java:137)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:210)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:156)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:148)
    at org.apache.maven.lifecycle.internal.LifecycleModuleBuilder.buildProject (LifecycleModuleBuilder.java:117)
    at org.apache.maven.lifecycle.internal.LifecycleModuleBuilder.buildProject (LifecycleModuleBuilder.java:81)
    at org.apache.maven.lifecycle.internal.builder.singlethreaded.SingleThreadedBuilder.build (SingleThreadedBuilder.java:56)
    at org.apache.maven.lifecycle.internal.LifecycleStarter.execute (LifecycleStarter.java:128)
    at org.apache.maven.DefaultMaven.doExecute (DefaultMaven.java:305)
    at org.apache.maven.DefaultMaven.doExecute (DefaultMaven.java:192)
    at org.apache.maven.DefaultMaven.execute (DefaultMaven.java:105)
    at org.apache.maven.cli.MavenCli.execute (MavenCli.java:956)
    at org.apache.maven.cli.MavenCli.doMain (MavenCli.java:288)
    at org.apache.maven.cli.MavenCli.main (MavenCli.java:192)
    at sun.reflect.NativeMethodAccessorImpl.invoke0 (Native Method)
    at sun.reflect.NativeMethodAccessorImpl.invoke (NativeMethodAccessorImpl.java:62)
    at sun.reflect.DelegatingMethodAccessorImpl.invoke (DelegatingMethodAccessorImpl.java:43)
    at java.lang.reflect.Method.invoke (Method.java:498)
    at org.codehaus.plexus.classworlds.launcher.Launcher.launchEnhanced (Launcher.java:289)
    at org.codehaus.plexus.classworlds.launcher.Launcher.launch (Launcher.java:229)
    at org.codehaus.plexus.classworlds.launcher.Launcher.mainWithExitCode (Launcher.java:415)
    at org.codehaus.plexus.classworlds.launcher.Launcher.main (Launcher.java:356)
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  55.111 s
[INFO] Finished at: 2019-08-08T12:42:12Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.codehaus.mojo:exec-maven-plugin:1.6.0:exec (generate-oxd-installer) on project oxd-server: Command execution failed.: Process exited with an error: 1 (Exit value: 1) -> [Help 1]

```
