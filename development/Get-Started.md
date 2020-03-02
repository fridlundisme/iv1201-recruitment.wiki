This will be a guide to how to set up your system to be able to further develop this project.

When you have installed all of the products, move on to the [Frameworks](Frameworks) site

## Installations

These are the minimum installations needed to keep developing the product.

### Java

We use Java JDK 8 for this project.
Because Oracle provides better information than we hope to do, we kindly ask you to follow their instructions for installing Java.


*You will need an Oracle account to download this (free of charge)*
[Download Java](https://www.oracle.com/java/technologies/javase-downloads.html)
[Install Java](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)

### Maven

If you use Ubuntu distributions you can u se this command
```
sudo apt-get install maven
```

To install Maven on Windows you first need to visit their website https://maven.apache.org/download.cgi for the download.

When you installed via the installer you need to add both M2_HOME and MAVEN_HOME variables to the Windows environment using system properties, and point it to your Maven folder.

Update the PATH variable by appending the Maven bin folder – %M2_HOME%\bin, so that you can run the Maven’s command everywhere.

### Heroku CLI

The commandline interface for Heroku is (almost) optional but will help your production immensly with working with pushing to heroku, using the postgresql connection to manage the database.

[Heroku CLI Installation Guide](https://devcenter.heroku.com/articles/heroku-cli)

### Postgresql

To manage the databse you need to install Postgresql since that's the database that Heroku uses. Without it, you won't be able to check the content since Heroku currently doesn't provide a graphical interface.

[Postgresql Download](https://www.postgresql.org/download/)
[Postgresql Installation](https://www.postgresql.org/docs/9.3/installation.html)

