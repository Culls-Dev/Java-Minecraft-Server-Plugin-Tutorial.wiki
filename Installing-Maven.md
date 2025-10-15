# Installing Maven
It super simple! We will go over the multiple steps together!

## 1 MacOS
You can skip to #Installing Maven section if you have Homebrew, Java, and other requirements done!

**Requirements**
- Java
- Homebrew


### 1.1 Checking if maven is already installed!
**Check if Maven is already installed!**


Open your terminal and run the following command:
`mvn -v`

**After it is installed it should show something like this!**
`Apache Maven 3.9.11 (cf0109cc29...)
Maven home: /opt/homebrew/Cellar/maven/3.9.11/libexec
Java version: 17.0.8, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.8/libexec/openjdk.jdk/Contents/Home
Default locale: en_US, platform encoding: UTF-8 OS name: "mac os x", version: "14.2.1", arch: "aarch64", family: "mac"`


### 1.2 Installing Java (required for it to work)!
This uses OpenJDK!


**Update Brew:**
`brew update`


**Installing OpenJDK:**
`brew install openjdk`


**For Zsh (the default shell on modern macOS versions), add the following line to your ~/.zshrc file:**
`export JAVA_HOME=$(/usr/libexec/java_home)`
**If you use Bash, add the same line to your ~/.bash_profile or ~/.bashrc file.**


**Complete the changes!**
`source ~/.zshrc`


**Verify if its installed by:**
`java -version`


### 1.3 Installing Maven
Install this using the Homebrew installer!


**Run this command in your terminal!**
`brew install maven`


## 2. Windows
To install Maven on Windows, we head over to the [Apache Maven site](https://maven.apache.org/download.cgi) to download the latest version and select the Maven zip file, for example, apache-maven-3.8.4-bin.zip.

Then unzip it in the folder or directory you want it in!


### 2.1 Adding Maven!
We add both M2_HOME and MAVEN_HOME variables to the Windows environment using system properties and point them to our Maven folder.


Then, we update the PATH variable by appending the Maven bin folder — %M2_HOME%\bin — so that we can run the Maven command everywhere.

To verify it, we run:
`mvn -version`



**And Congrats on setting Maven up!**

*Some of the tutorial is found [Here](https://www.baeldung.com/install-maven-on-windows-linux-mac)