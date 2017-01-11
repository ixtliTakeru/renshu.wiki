> Build a Jenkins CI for Android App <

1. install VirtualBox in Mac
2. install "Ubuntu 16.04.1 LTS" in VirtualBox
3. install Jenkins in Ubuntu (using con)

wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins

https://jenkins.io/doc/book/getting-started/installing/

sudo su
cd directory

https://stackoverflow.com/questions/8221820/cd-into-directory-without-having-permission

4. install git
5. install openjdk (or Oracle JDK)
http://askubuntu.com/questions/388083/javac-is-not-in-the-jdk-path-but-java-version-says-jdk-is-installed
Ubuntu內建只有JRE缺少javac，所以需要再安裝jdk
sudo apt-get install openjdk-8-jdk

6. install gradle and set GRADLE_HOME
http://blog.csdn.net/stwstw0123/article/details/47809189

7. install android sdk
https://gist.github.com/wenzhixin/43cf3ce909c24948c6e7 

download tools: https://developer.android.com/studio/index.html
"tools_r25.2.3-linux.zip" to opt folder

unzip tools_r25.2.3-linux.zip

install all sdk packages
./android update sdk --no-ui

6. add env varible to jenkins
ANDROID_HOME 
/opt (sdk folder)

7. accept andorid linence
find licenses from your computer
user/library/android/sdk/licenses (mac)

than copy to your android library folder($ANDORID_HOME) (Ubuntu)

8. some build error
> The Sdk directiory (/android_sdk) is not writeable,
  Please update the directory permission.

> Failed to install the following sdk components
  [Android SDK Build-Tools 24.0.3"]
  Please install the missing components using the SDK manager in Androud Studio

ANS: sudo chmod 777 -R andorid_sdk(sdk folder)

> com.sun.tools.javac.code.Symbol$CompletionFailure: class file for java.  lang.invoke.MethodType not found

ANS: it's a retrolambda error, please remove java home configuration


