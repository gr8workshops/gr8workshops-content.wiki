## Prerequisites
A working laptop with power cord.  Internet access.

## Overview
We’ll need a few developments tools to get setup.  You are welcome to substitute the equivalent of your choice, but we have suggestions for each category if you don’t have a preference.

1. Text Editor
2. Shell program
3. Java
4. Groovy
5. Grails
7. Git

### Text Editor 
* For the ‘New to Coding’ level, sublime text is sufficient and runs on most operating systems.  Sublime can be downloaded from http://www.sublimetext.com/2. 

* For ‘New to Groovy’ learners, we suggest the IDE IntelliJ from JetBrains.  You can download it at http://www.jetbrains.com/idea/.  The community edition is available for free and sufficient for the scope of this course.  Alternatively, you could use Eclipse or Netbeans for Groovy, but we might not be able to help you with IDE issues.

### Shell Program
* Mac: The shell program is built in and no installation is necessary.  It is called the 'Terminal' and can be found by opening the Finder and going to Applications -> Utilities -> Terminal.  

* PC: we suggest downloading msysgit.  The program Git Bash will serve as the terminal and it will also have git, curl, and other useful tools.  Download from http://msysgit.github.io/  Please run as administrator to avoid issues with permissions.  When installing, choose "use from bash only." Then, choose "Checkout Windows style commit unix-style endings."

### Java 
You will need to install the java jdk.  To check if this is already installed, try typing ‘java -version’ (remove the quotes) from the terminal. You should see something like this:

(find a place to host the image...)

Java 1.5 or higher is fine.  If there isn't a java jdk on your machine, download the jdk7 for your operating system.  Go to http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html and accept the license agreement.

* Mac: Select jdk-7u60-macosx-x64.dmg (for "Mac OS X x64") to download. Wait until the download completes. From your downloads, click on jdk-7u60-macosx-x64.dmg (if it says jdk-7u60-macosx-x64.dmg.part, it has not yet completed downloading). Find the window that pops up and double click on the icon. An installer window will open that can be found on the toolbar. Click "Continue" and then "Install." You will be asked to enter a password. This is the password you use to login to your computer. Enter it and hit enter or click "Install Software." When it is finished, you can select "Close" on the Installer window. To test that the install worked, go to your terminal and type `echo $JAVA_HOME` and hit enter. (Do not type the back-ticks, `). Set the environment variable for JAVA_HOME. To do this, open the shell. Type vi .profile. vi is a non-graphical text editor. First thing to do is type i. You won't see any i show up on the screen. i is just a command that enters you into edit mode. Now you can type for real (the mouse won't work, so just use backspace and arrows if you mess up): export JAVA_HOME='/System/Library/Frameworks/JavaVM.framework/Home'  The press Esc (press once, don't hold it down) then type :wq and press enter. wq is like the i. It won't show up, it is the command to save and quite vi. Now you will be back at the original screen in the shell. Type source .profile and press enter. To test, type echo $JAVA_HOME and press enter. /Library/Frameworks/JavaVM.framework/Home should print to the screen.

* PC: Right-click on the My Computer icon on your desktop and select Properties. Click the Advanced tab. Click the Environment Variables button. Under System Variables, click New. Enter the variable name as JAVA_HOME. Enter the variable value as the installation path for the Java Development Kit. Click OK. Click Apply Changes.

* Other: Set the environment variable for JAVA_HOME to the location where you install the download.  For help specific to your operating system, search for it on google. 

For Windows 8.1, search for 'environment variables' and select 'Edit the system environment variables'.  In the window that pops up, select the 'Environment Variables' button.  In the second window from the top, find the row where the variable is 'Path' and click 'edit'.  At the end of the input titled 'Variable value', add a semi-colon if one doesn't exist and then add the path to where you installed Java.  For the suggested jdk7 download, the default is 'C:\Program Files\Java\jdk1.7.6.0_60\bin'.  Also, add a new variable 'JAVA_HOME' if it doesn't exist.  Set this to the same path. Try java -version from your terminal.  If java is still not installed, verify your path is set correctly.  Next try 'echo $JAVA_HOME'.  You should see the path to your java installation.  If it's blank, verify your settings.

### GVM
To install Groovy and Grails we suggest, the Groovy enVironment Manager(GVM).  The website fro gvm is http://gvmtool.net/ To install, open the terminal and type curl -s get.gvmtool.net | bash  (include the | bash on that line). Then, ignore the output and restart the terminal (this means close all the terminal windows and reopen the terminal). If you have never installed gvm before, type type gvm default groovy 2.2.2 followed by gvm default grails 2.3.8 and follow the prompts.  If you already had gvm and use other version of Groovy and/or Grails, you can type gvm use groovy 2.2.2 and gvm use grails 2.3.8 but will have to re-run this command every time you restart the terminal.

### Groovy
It is not necessary to download Groovy separately if you just did the gvm step. If you did not install gvm, Groovy, the programming language, can be downloaded via Groovy enVironment Manager (GVM) or directly at http://groovy.codehaus.org/Download .  Please use Groovy 2.2.2 or earlier. When it asks to set groovy 2.2.2 as default, type y and press enter.

### Grails
It is not necessary to download Grails separately if you just did the gvm step. If you did not install gvm, Grails, can be downloaded from https://grails.org/download.  Please use Grails 2.3.8 (or any 2.3.x version if already installed). When it asks to set grails 2.3.8 as default, type y and press enter.

### Version Control
Git is the suggested version control for maintaining code.  If you already downloaded msysgit fo PC, you have git installed already.  Otherwise, please download the correct version for your operating system(os) at http://git-scm.com/downloads and start reading the docs at http://git-scm.com/book/en/Getting-Started-About-Version-Control if you aren’t familiar with version control already.  To host your code, we suggest http://github.com.  Please setup an account before the workshop.  Some of the sessions will require the download of code from repositories hosted on github.

### Need help?
If you get stuck, feel free to email customerservice@gr8ladies.org.  There will also be a little time at the beginning of the day to help with setup.