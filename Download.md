There are many ways to download and start using PlugFace in your application. 
The easiest one is using a build management tool like **Maven** or **Gradle**.

* Downloads
  * [Maven](https://github.com/MatteoJoliveau/PlugFace/wiki/Download#maven)  
  * [Gradle](https://github.com/MatteoJoliveau/PlugFace/wiki/Download#gradle)  
  * [Jar File](https://github.com/MatteoJoliveau/PlugFace/wiki/Download#jar-file)
  * [Git](https://github.com/MatteoJoliveau/PlugFace/wiki/Download#git)

***
### Maven

PlugFace is accessible from a Nexus repository and is available in both `RELEASE` and `SNAPSHOT` versions.

To download the latest stable release in Maven, add the following snippet to the `repositories` section of your `pom.xml` file:

```xml
<repository>
    <id>plugface-releases</id>
    <name>PlugFace Release Repository</name>
    <url>https://nexus.matteojoliveau.com/repository/maven-releases/</url>
</repository>
```

Then add your dependency as usual:
```xml
<dependency>
    <groupId>com.matteojoliveau.plugface</groupId>
    <artifactId>plugface-core</artifactId>
    <version>${release.version}</version>
</dependency>
```

If you want to try the latest dev build, you can use the snapshot repository.  
To download the latest snapshot in Maven, add the following snippet to your `pom.xml` file:

```xml
<repository>
    <id>plugface-snapshots</id>
    <name>PlugFace Snapshot Repository</name>
    <url>https://nexus.matteojoliveau.com/repository/maven-snapshots/</url>
</repository>
```

Then add your dependency as usual:
```xml
<dependency>
    <groupId>com.matteojoliveau.plugface</groupId>
    <artifactId>plugface-core</artifactId>
    <version>${snapshot.version}</version>
</dependency>
```
***
### Gradle

For Gradle, add the following lines to `build.gradle`:
```gradle
repositories {
    maven {
        url "https://nexus.matteojoliveau.com/repository/maven-releases/"
    }
}
```
Then add:
```gradle
dependencies {
    compile 'com.matteojoliveau.plugface:plugface-core:$RELEASEVERSION'
}
```

And for snapshots:
```gradle
repositories {
    maven {
        url "https://nexus.matteojoliveau.com/repository/maven-snapshots/"
    }
}

dependencies {
    compile 'com.matteojoliveau.plugface:plugface-core:$SNAPSHOTVERSION'
}
```

***
### Jar File
PlugFace can also be downloaded from the GitHub [Release page ](https://github.com/MatteoJoliveau/PlugFace/releases).  
Just download the Jar file most suitable for you and copy it in your classpath.
***
### Git
The third and final way to optain PlugFace is to clone the sourcecode through Git and compile it locally.
Simply clone the repository in a local directory:
```bash
git clone https://github.com/MatteoJoliveau/PlugFace.git
```

PlugFace uses the **Maven** build management tool, compiling and installing is done by launching the command `mvn clean install` in terminal. This will compile PlugFace, run the tests and install the framework in your local maven repository.