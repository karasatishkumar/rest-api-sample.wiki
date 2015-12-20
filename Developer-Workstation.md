## Prerequisites

You need the following packages to be installed in windows:

1. [Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html)
2. [Tomcat 7](https://tomcat.apache.org/download-70.cgi)
3. [Maven 3.0.5](https://maven.apache.org/download.cgi)
4. [Git 2.6.4](https://git-scm.com/)
5. [MySql 5.5.47](https://dev.mysql.com/downloads/mysql/5.5.html)
6. Eclipse/ STS

Linux, Ubuntu and Mac need the above packages from respective distributions.

## github.com Profile Setup

We are assuming you have your `github.com` account created and your email id had been verified for the same. You can use the git bash in windows to run the following commands.

Following commands to setup your identity in your local repository

```phython
    $ git config --global user.name "John Doe"
    $ git config --global user.email "johndoe@example.com"
```

Verify your identity with the following commands 

```python
    $ git config --global user.name
    $ git config --global user.email
```