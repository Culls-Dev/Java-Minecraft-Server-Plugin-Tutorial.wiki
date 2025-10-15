# Installing Maven
It super simple! We will go over the multiple steps together!

## MacOS
You can skip to installing Maven section if you have Homebrew, Java, and other requirements done!

**Requirements**
- Java
- Homebrew

### Checking if maven is already installed!
**Check if Maven is already installed!**

Open your terminal and run the following command:
`mvn -v`

**It should show you:**
`Apache Maven 3.9.11 (cf0109cc29...)`
`Maven home: /opt/homebrew/Cellar/maven/3.9.11/libexec`
`Java version: 17.0.8, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.8/libexec/openjdk.jdk/Contents/Home`
`Default locale: en_US, platform encoding: UTF-8`
`OS name: "mac os x", version: "14.2.1", arch: "aarch64", family: "mac"`

### Installing Java (required for it to work)!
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

### Installing Maven
Install this using the Homebrew installer!

**Run this command in your terminal!**
`brew install maven`

## Windows

