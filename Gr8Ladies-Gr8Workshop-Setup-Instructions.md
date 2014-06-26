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

* Mac: Select jdk-7u60-macosx-x64.dmg (for "Mac OS X x64") to download. Wait until the download completes. From your downloads, click on jdk-7u60-macosx-x64.dmg (if it says jdk-7u60-macosx-x64.dmg.part, it has not yet completed downloading). Find the window that pops up and double click on the icon. An installer window will open that can be found on the toolbar. Click "Continue" and then "Install." You will be asked to enter a password. This is the password you use to login to your computer. Enter it and hit enter or click "Install Software." When it is finished, you can select "Close" on the Installer window. To test that the install worked, go to your terminal and type `java -version` and hit enter. (Do not type the back-ticks, `). 
    - Set the environment variable for JAVA_HOME. To do this, open the shell. To set java home in the current session you can type **export JAVA_HOME=/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home** and press enter in your terminal.  Replace everything after the equals sign with the location where you installed java.  Every time you restart your terminal, you'll have to reset JAVA_HOME.  To set the location permanently, you will need to edit your shell configuration.  Depending on your terminal, it may be either .profile or .bashrc.  These will likely be located in your user directory (/Users/yourusernamehere).  Since they start with a dot, they may be hidden from view.  Try `ls -al` from the terminal to see all of the files in the current directory.  From there, type vi .profile (or bashrc). vi is a non-graphical text editor. First thing to do is type i. You won't see any i show up on the screen. i is just a command that enters you into edit mode. Now you can type for real (the mouse won't work, so just use backspace and arrows if you mess up): export JAVA_HOME='/System/Library/Frameworks/JavaVM.framework/Home'  The press Esc (press once, don't hold it down) then type :wq and press enter. wq is like the i. It won't show up, it is the command to save and quite vi. Now you will be back at the original screen in the shell. Type source .profile and press enter. To test, type echo $JAVA_HOME and press enter. /Library/Frameworks/JavaVM.framework/Home (or the location or your java installation) should print to the screen.

* PC (before Windows 8): Right-click on the My Computer icon on your desktop and select Properties. Click the Advanced tab. Click the Environment Variables button. Under System Variables, click New. Enter the variable name as JAVA_HOME. Enter the variable value as the installation path for the Java Development Kit. Click OK. Click Apply Changes.

* Window 8.0+: Scroll over the top right corner.  Select the magnifying glass and search for 'environment variables' .  Next, select 'Edit the system environment variables'.  In the window that pops up, select the 'Environment Variables' button.  In the second window from the top, find the row where the variable is 'Path' and click 'edit'.  At the end of the input titled 'Variable value', add a semi-colon if one doesn't exist and then add the path to where you installed Java.  For the suggested jdk7 download, the default is 'C:\Program Files\Java\jdk1.7.6.0_60\bin'.  Also, add a new variable 'JAVA_HOME' if it doesn't exist.  Set this to the same path. Try typing java -version from your terminal.  If java is still not installed, verify your path is set correctly.  Next try 'echo $JAVA_HOME'.  You should see the path to your java installation.  If it's blank, verify your settings.

* Other: Set the environment variable for JAVA_HOME to the location where you install the download.  For help specific to your operating system, search for it on google. 

### GVM
To install Groovy and Grails we suggest gvm, the Groovy enVironment Manager. To install, open the terminal and type **curl -s get.gvmtool.net | bash **  The symbol between .net and bash is the pipe.  This should be achieved by pressing shift along with the key above enter/return.  Then, ignore the output and restart the terminal (this means close all the terminal windows and reopen the terminal). Type **gvm use groovy 2.2.2**  When prompted, type **y** and press enter. Then, type **gvm use grails 2.3.8**  When prompted, type **y** and press enter.  (That is two separate installs, one for groovy and one for grails).  Type **gvm default groovy 2.2.2**  Then, type **gvm default grails 2.3.8**  To verify your installs, type **groovy -version** and press enter. The output should begin with "Groovy Version: 2.2.2."  To verify your grails install, type **grails -version** and press enter. The output should be "Grails version: 2.3.8"

### Version Control
Git is the suggested version control for maintaining code.  If you already downloaded msysgit fo PC, you have git installed already.  Otherwise, please download the correct version for your operating system(os) at http://git-scm.com/downloads and start reading the docs at http://git-scm.com/book/en/Getting-Started-About-Version-Control if you aren’t familiar with version control already.  To host your code, we suggest http://github.com.  Please setup an account before the workshop.  Some of the sessions will require the download of code from repositories hosted on github.

### Need help?
If you get stuck, feel free to email customerservice@gr8ladies.org.  There will also be a little time at the beginning of the day to help with setup.