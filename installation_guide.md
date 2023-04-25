# Installation guide for Java developers

## Prerequisite

Tested with Eclipse Photon

JDK = 8
<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

<hr/>

## 1. Clone CartAGen on your computer, for instance using Git shell, or [Github Desktop](https://desktop.github.com/)

## 2. Create a keystore for HTTPS servers

CartAGen is built with Maven, a tool that manages dependencies to external libraries.

But some dependencies of CartAGen (e.g. JTS, or GeoTools) are stored on different maven repositories, and the repositories are auto-certified. In order to bypass the Maven security checks for https repositories, the repository certificate has to be locally imported in a Java "keystore", which will be used by Maven.

There are several repositories to certify: 
* https://repo.maven.apache.org/maven2/
* https://repo.osgeo.org/repository/release/
* https://maven.jzy3d.org/snapshots/
* https://maven.scijava.org/content/repositories/public/
* https://maven.geo-solutions.it/
* https://repo1.maven.org/maven2/

The tutorial is written for the osgeo repository, but the operations should be repeated for each of these repositories.

You have to create the keystore and import the certificate into the keystore using the _keytool_ tool from the JDK. In Linux, keytool is in the PATH, but in Windows, you have to use the full path of the JDK in the command line, e.g.: 
> C:\Program Files\Java\jre8\bin\keytool

### Create a keystore

Download the certificate from your web browser (the operation might slightly differ according to your web browser):

- Open your browser and go to page <https://repo.osgeo.org/repository/release/>

- In the navigation navigation, click on the small lock icon

- Click on “More informations”

- Click on “Display certificate”

- Click on “details”

- Click on “Export”

- Save your certificate on your hard drive. For instance: D:\certificate\osgeo.cert 

<img src="images/CertificatJava.png" width=300 />


The following command line imports the certificate into a file called trust.jks

```sh
keytool -v -alias osgeo -import -file D:\certificate\osgeo.cert -keystore trust.jks
```

- Choose and type a password, for instace “cartagen” in this guide

- Accept the certificate

Some JDK can cause errors with keytool: 
```sh
erreur keytool : java.util.IllegalFormatConversionException: d != java.lang.String
```
It can be bypassed by adding the following option in the command line "-J-Duser.language=en": 
```sh
keytool -J-Duser.language=en -v -alias osgeo -import -file \
          D:\certificate\osgeo.cert -keystore trust.jks
```

### Use the file trust.jks in Eclipse/Maven

In Eclispe, in the menu Window > Preferences > Java > Installed JRE

<img src="images/JavaConfiguration.png" width=500 />

Select your current JDK and click on Edit. Add the following line in the Default VM arguments. Be careful to select the good directory that contains the file trust.jks to change the password ("cartagen" here) by the one you chose.

<img src="images/CertificatVariableEnvironnement.png" width=700 />

```sh
 -Djavax.net.ssl.trustStore=D:\certificate\trust.jks -Djavax.net.ssl.trustStorePassword=cartagen
```

<hr/>

## 3. Create a local repository for the dependencies not located in web repositories

Unfortunately, not all the dependencies required to compile and run CartAGen are available on open repositories like maven central. In particular, GeOxygene, one of the main dependencies of CartAGen is now only provided in the "external_jars" folder at the root of the CartAGen Github project. To make sure maven smoothly uses these dependencies while compiling, they have to be added in a local maven repository. You can find below a tutorial on how to do it.

As you can see, the following lines are included in the pom.xml file at the root of the CartAGen project. It means that in addition to the external repositories used to find the dependencies (maven central, osgeo, etc.), maven will use a folder named local-maven-repo at the root of the project.

```
<repositories>
    <repository>
        <id>local-maven-repo</id>
        <url>file:///${project.basedir}/local-maven-repo</url>
    </repository>
</repositories>

```

But when you clone the project on your computer from Github, this folder does not exist, and does not contain the required dependencies. This is why you will have to add them one by one using maven in command line. 

First, you have to make sure that maven is available as a command line tool. In your PATH environment variable, add {path-where-you-installed-maven}/bin.

Then, open your command line in the root folder of the project, and for each jar file in the "external-jars" folder, run the following command line (here we install the campskeleton-1.0.jar file):

```
mvn org.apache.maven.plugins:maven-install-plugin:3.1.0:install-file -Dfile={path-to-your-project}\external-jars\campskeleton-1.0.jar -DgroupId=twak -DartifactId=campskeleton -Dversion=1.0 -Dpackaging=jar -DlocalRepositoryPath=local-maven-repo
```

For the different geoxygene dependencies follow the template below (this command line is for geoxygene-util, but you just have to replace "util" by "semio" to obtain the command line for the geoxygene-semio dependency):

```
mvn org.apache.maven.plugins:maven-install-plugin:3.1.0:install-file -Dfile={path-to-your-project}\external-jars\geoxygene-util-1.10-SNAPSHOT.jar -DgroupId=fr.ign.cogit -DartifactId=geoxygene-util  -Dversion=-1.10-SNAPSHOT -Dpackaging=jar -DlocalRepositoryPath=local-maven-repo
```
For the owlapi dependency, please run the following command line:

```
mvn org.apache.maven.plugins:maven-install-plugin:3.1.0:install-file -Dfile={path-to-your-project}\external-jars\owlapi-3.0.0.jar -DgroupId=org.semanticweb -DartifactId=owlapi  -Dversion=-3.0.0 -Dpackaging=jar -DlocalRepositoryPath=local-maven-repo
```

## Preferences

### Proxy

If your working behind a proxy, modify the Eclipse parameters in Preferences > General > Network Connections:

<img src="images/proxy3.png" width=500 />

-   set Active Provider to "manual"
-   then edit the values of "Proxy Entries" for http and https.

<img src="images/proxy1.png" width=500 />

### Coding style

In Preferences > General > Workspace: 
-   Text File encoding -> UTF8
-   New text file line delimiter -> Unix

<img src="images/encodage.png" width=300 />

In Preferences > General > Editors > Text Editors, you can tick:
-   Insert spaces for tabs
-   Show line numbers

Then, you can import the coding style from IGN France that can be found here:
<https://github.com/IGNF/geoxygene/blob/master/src/main/resources/java_cogit_formatting_conventions_v1.xml>

In Preferences > Java > Code Style > Formatter: Import

<img src="images/ConfigEclipseConventionCodage_1.png" width=300 />

Then select the style as Active Profile :

<img src="images/ConfigEclipseConventionCodage_2.png" width=300 />

<hr />

## Maven parameters if using a Proxy

If you are using a proxy, the last step is to make Maven able to use the proxy. You have to add a settings.xml file at Maven home directory (where your local Maven repository is). This directory is located at:
 - Windows: 	C:\Users\username\.m2\
 - Linux: 	~/.m2/

Here is a template for your settings.xml that uses the proxy parameters from IGN:
```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
    <interactiveMode>true</interactiveMode>
    <usePluginRegistry>false</usePluginRegistry>
    <offline>false</offline>
    
    <proxies>
        <proxy>
            <active>true</active>
            <port>[proxy port]</port>
            <host>[proxy address]</host>
            <nonProxyHosts>localhost</nonProxyHosts>
        </proxy>
    </proxies>
    
</settings>
```

<hr />

## Import CartAGen in Eclipse

CartAGen is a Java Maven project.
To import it in Eclipse, go to File > Import, then:
-   in the Maven folder "Existing Maven Projects", then "Next", then "Finish"
-   now you have to wait a little :)
