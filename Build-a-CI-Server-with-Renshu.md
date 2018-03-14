## Build a Jenkins CI for Renshu

Project: Android Project - Renshu (Github)    
CI Server: Jenkins in Ubuntu 

### Target:
* build android project
* run testing and generate report
* distribute apk automatically 

### Step by step (install software):
1. install **VirtualBox** in Mac
2. install **Ubuntu 16.04.1 LTS** in VirtualBox   
3. install **Jenkins** in Ubuntu (Ref:[Jenkins Doc](https://jenkins.io/doc/book/getting-started/installing/))

    ``` shell
    wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
    sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
    sudo apt-get update
    sudo apt-get install jenkins 
    ```

4. install **git**
    ``` shell
    $ apt-get install git
    ```
    

5. install **OpenJDK** (or OracleJDK)     
Ubuntu have installed JRE and i can't found the javac, so that need to install JDK.     
(Ref:[Javac is not in the jdk path ...](http://askubuntu.com/questions/388083/javac-is-not-in-the-jdk-path-but-java-version-says-jdk-is-installed))
    ``` shell
    sudo apt-get install openjdk-8-jdk
    ``` 

    set JAVA_HOME (/home/takeru/.bashrc)
    ``` shell  
    JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 
    export JAVA_HOME
    PATH=$PATH:$JAVA_HOME
    export PATH
    ``` 

6. install **Gradle** (Ref:[Install Gradle in Ubuntu](http://blog.csdn.net/stwstw0123/article/details/47809189))    
   [Download](https://gradle.org/gradle-download/) choose "Binary only distribution"
    ``` shell
    sudo unzip gradle-3.3-bin.zip -d /usr/lib/gradle/
    ``` 
    set GRADLE_HOME (/home/takeru/.bashrc)
    ``` shell
    GRADLE_HOME=/usr/lib/gradle/3.3 
    export GRADLE_HOME
    PATH=$PATH:$GRADLE_HOME
    export PATH
    ``` 

7. install **Android SDK** (Ref:[ubuntu14.04-command-line-install-android-sdk](https://gist.github.com/wenzhixin/43cf3ce909c24948c6e7))     
  
    download [tools_r25.2.3-linux.zip](https://developer.android.com/studio/index.html) to android folder(/android_sdk)     
    than unzip
    ``` shell
    unzip tools_r25.2.3-linux.zip
    ``` 
    install all SDK packages
    ``` shell
    ./android update sdk --no-ui
    ``` 
    set ANDROID_HOME (/home/takeru/.bashrc)
    ``` shell
    export ANDROID_HOME=/android_sdk
    export PATH=$PATH:/android_sdk/tools
    export PATH=$PATH:/android_sdk/platform-tools
    ``` 

8. Accept andorid linence
   find licenses from your computer from android studio    
   than copy to your android library folder($ANDORID_HOME) (Ubuntu)
   ``` shell
   user/library/android/sdk/licenses (mac)
   ``` 

### Step by step (Setup Jenkins):
1. Configure System
   add environment variable (ANDROID_HOME)
   
   GitHub (create 


   
2. Global Tool Configuration 
   JDK

   Git

   Gradle
   
### Step by step (Setup Jenkins Job):


### Build error
> accept android license

find licenses from your computer
user/library/android/sdk/licenses (mac)

than copy to your android library folder($ANDROID_HOME) (Ubuntu)

> The Sdk directiory (/android_sdk) is not writeable,
  Please update the directory permission.

> Failed to install the following sdk components
  [Android SDK Build-Tools 24.0.3"]
  Please install the missing components using the SDK manager in Android Studio

ANS: 
check your permission of android sdk folder and give permission to jenkins.     
(ex: sudo chmod 777 -R andorid_sdk(sdk folder))   

> com.sun.tools.javac.code.Symbol$CompletionFailure: class file for java.  lang.invoke.MethodType not found

ANS: 
it's a retrolambda error, please remove java home configuration


