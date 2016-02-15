You can obtain red5 open source media server from its github repository:
GITHUB PAGE: https://github.com/Red5/red5-server. This page is actively developed and maintained by the red5 team and posts all references to get your RED5 up and running.


**NOTE: This guide will deal with red5 open source media server installation. Red5pro information can be found here:**
[https://www.red5pro.com/docs/](https://www.red5pro.com/docs/)



#### RED5 SYSTEM REQUIREMENTS


[TO DO]


#### RED5 ESSENTIAL CHECKLIST


[TO DO]


====

You can choose one of the following methods for setting up Red5 open source media server on your system.



* [RUNNING RED5 FROM ZIP](#running-red5-from-zip) : Download the zip which contains platform independent files for running the server.

* [INSTALLING RED5 USING INSTALLER](#installing-red5-using-installer) : Download a platform specific installer for simple GUI driven installation. **This method is deprecated as installers are no longer published for latest Red5 versions**

* [BUILD RED5 FROM SOURCE](#build-red5-from-source) : Download source from GITHUB and build the server from code on your system.

* [INTEGRATE RED5 IN YOUR PROJECT USING JAR](INTEGRATE RED5 IN YOUR PROJECT USING JAR)

](#integrate-red5-in-your-project-using-jar) : Integrate red5 in your projects using the distributed JAR

======


### RUNNING RED5 FROM ZIP

***


Latest stable builds are zipped and listed on the github page for download. You can find them here https://github.com/Red5/red5-server#latest-releases


* You can download the tarball (linux) or zip (windows and mac) as per your needs. 

* Extract the contents of the archive toa executable directory location on your system.

* Browse to the extracted content {red5-folder}/

* Run the file red5-debug.bat or red5-debug.sh to get your server started. Depending on your platform security you may need to ensure that the bat/sh have executable permissions.

You should then be able to see startup logs, which help you understand the startup process. It takes a few seconds for red5 to get ready.


[STARTUP SCREENSHOT]

======


### INSTALLING RED5 USING INSTALLER

***



To make your setup simpler and user friendly, Red5 provides installer packages. Currently only windows is supported for the open source version, but you can expect installers for other platforms soon.

Installers are also listed on the GITHUB repository page: 
[https://github.com/Red5/red5-server#latest-releases](https://github.com/Red5/red5-server#latest-releases)



* Download your red5 installer from https://builds.apache.org/view/M-R/view/OpenMeetings/job/red5-installer/

* Double click to start installation

* Provide destination for installation when asked. (Make sure to provide a folder which has executable permissions.)

* Click next to finalize installation

* If required you can run the installer with administrative permissions by right clicking and selecting “run as administrator” option.

[INSTALLER-SCREENSHOT]

==========


### BUILD RED5 FROM SOURCE

***




The Red5 project is currently a maven project. So you build red5 from source you will need to first install maven

Guide to maven: [https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)


Next install the maven plugin for your editor if it isn't already there. ie: maven eclipse plugin

Once maven is installed you can import the project into your ide using the standard import process for maven projects in your IDE.

Maven will then automatically download all dependencies for the red5 server project from maven repository.After the downloading is finished you should see no errors in your imported project. (Warnings are ok)


**You can find more instructions at the links given below**

[https://github.com/Red5/red5-server#build-from-source](https://github.com/Red5/red5-server#build-from-source)

[https://github.com/Red5/red5-server#eclipse](https://github.com/Red5/red5-server#eclipse)

=====


### INTEGRATE RED5 IN YOUR PROJECT USING JAR

***


If you have a larger project and wish to integrate RED5 in your project or a part of red5 functionality, you can do so by downloading the red5 jar from here:



**Red5 Auto Builds**
[https://builds.apache.org/view/M-R/view/OpenMeetings/job/Red5-server/](https://builds.apache.org/view/M-R/view/OpenMeetings/job/Red5-server/)


These are auto-builds created from red5 source automatically at regular intervals. Copy the jar file to your build path and it should be accessible in your editor right away.


If you are using a maven / gradle based project scaffold consider obtaining resources from red5 maven repository for simplicity and finer granularity. 

**Red5 Maven REPO:**
[http://mvnrepository.com/artifact/org.red5](http://mvnrepository.com/artifact/org.red5)