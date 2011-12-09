**Build steps**
kundera uses maven as build tool, so build process is not at all difficult.

You can either build Kundera from source code or directly download Kundera jar from github.

* Build From Source
    **1. Setup Git**
       git config --global user.name "Your user name"
       git config --global user.email "You email ID registered with Github"
    **2. Checkout and build**
      git init
      git remote add origin git@github.com:<your github user ID>/Kundera.git
      git clone git@github.com:impetus-opensource/Kundera.git
      (OR using https: git clone https://github.com/impetus-opensource/Kundera)
      cd Kundera
      git checkout Kundera-2.0.4
      mvn clean install/mvn clean install -Dmaven.test.skip=true (For skipping test cases because they will fail if server is not running)
      mvn eclipse:clean eclipse:eclipse (**generate eclipse project**)

**Download Jar:**

You can download latest Executable Kundera jar from here:

"https://github.com/downloads/impetus-opensource/Kundera/kundera-2.0.4-jar-with-dependencies.jar":https://github.com/downloads/impetus-opensource/Kundera/kundera-2.0.4-jar-with-dependencies.jar

**Using Kundera with any maven project:**

Step1:All you need to do is to point to kundera maven repository as given below **(under repositories section in your pom.xml)**:

<pre>
<code>
 <repository>
   <id>kundera-missing</id>
   <name>Kundera Public Missing Resources Repository</name>
   <url>http://kundera.googlecode.com/svn/maven2/maven-missing-resources</url>
   <releases>
     <enabled>true</enabled>
   </releases>
   <snapshots>
     <enabled>true</enabled>
   </snapshots>
</repository>
<repository>
   <id>riptano</id>
   <name>riptano</name>
   <url>http://mvn.riptano.com/content/repositories/public</url>
</repository>
</code>
</pre>

 Step 2:
 Add dependency for Kundera (as given below) **under dependencies section**
 <pre>
 <code>
 <dependency>
   <groupId>com.impetus</groupId>
   <artifactId>kundera</artifactId>
   <version>2.0.3</version>
 </dependency>
 </code>
 </pre>


[[Home]]