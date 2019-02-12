# Installation guide for Java developers

## Prerequisite

Tested with Eclipse Photon

JDK = 8
<http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

<hr/>

## 1. Clone CartAGen on your computer, for instance using Git shell, or [Github Desktop](https://desktop.github.com/)

## 2. Create a keystore for HTTPS servers

CartAGen is built with Maven, a tool that manages dependencies to external libraries.

But some dependencies of CartAGen (e.g. [GeOxygene](https://github.com/IGNF/geoxygene)) are stored on a maven repository located at IGN France (<https://forge-cogit.ign.fr/nexus/#welcome>), and the repository is auto-certified. In order to bypass the Maven security checks for https repositories, the IGN certificate has to be locally imported in a Java "keystore", which will be used by Maven.

You have to create the keystore and import the certificate into the keystore using the _keytool_ tool from the JDK. In Linux, keytool is in the PATH, but in Windows, you have to use the full path of the JDK in the command line, e.g.: 
> C:\Program Files\Java\jre8\bin\keytool

### Create a keystore

Download the certificate from your web browser:

- Open your browser and go to page <https://forge-cogit.ign.fr/nexus/#welcome>

- In the navigation navigation, click on the small lock icon

- Click on “More informations”

- Click on “Display certificate”

- Click on “details”

- Click on “Export”

- Save your certificate on your hard drive. For instance: D:\certificate\forge-cogit.crt 

<img src="images/CertificatJava.png" width=300 />


The following command line imports the certificate into a file called trust.jks

```sh
keytool -v -alias forgecogit -import -file D:\certificate\forge-cogit.crt -keystore trust.jks
```

- Choose and type a password, for instace “cartagen” in this guide

- Accept the certificate

Some JDK can cause errors with keytool: 
```sh
erreur keytool : java.util.IllegalFormatConversionException: d != java.lang.String
```
It can be bypassed by adding the following option in the command line "-J-Duser.language=en": 
```sh
keytool -J-Duser.language=en -v -alias forgecogit -import -file \
          D:\certificate\forge-cogit.crt -keystore trust.jks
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
 - Windows: 	C:\Users\Augusta\.m2\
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
            <port>3128</port>
            <host>proxy.ign.fr</host>
            <nonProxyHosts>localhost</nonProxyHosts>
        </proxy>
    </proxies>
    
    <profiles>
        <profile>
            <id>cogit</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
        </profile>
    </profiles>
    
</settings>
```

<hr />

## Import CartAGen in Eclipse

CartAGen is a Java Maven project.
To import it in Eclipse, go to File > Import, then:
-   in the Maven folder "Existing Maven Projects", then "Next", then "Finish"
-   now you have to wait a little :)
