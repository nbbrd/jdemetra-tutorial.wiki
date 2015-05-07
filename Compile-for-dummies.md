###Compiling JDemetra+
This wiki shows the different steps to install and compile the complete JDemetra+ sofwtare. It is intended to occasional developers or to beginners, who just want to compile the software, without contributing directly to its development.

#####Step 1. Download and install NetBeans and the corresponding Java JDK.

Though developers can use several tools for compiling JDemetra+, Netbeans is the more natural one, because JDemetra+ is built on the framework of Netbeans.

The Java JDK (1.7.45 or higher) and the Netbeans ide (8.0.1 or higher) can be downloaded and installed separately (JDK before Netbeans). We provide below a link for a common installation of the JDK and of Netbeans.

![JDK and Netbeans link](./Images/download1.png)

#####Step 2. Download the source code of JDemetra+

JDemetra+ is split into two main parts. The first one (jdemetra-core) contains the core routines and some peripheral modules, without any graphical components. It is completely independent of Netbeans. The second one (jdemetra-app) contains the graphical interface, based on Netbeans.

The two parts must be downloaded and unzipped (in a folder called JD+_2 in our example). See below.
 
![JDemetra link](./Images/download2.png)


#####Step 3. Open the projects with Netbeans

In Netbeans, open the two projects (_File -> Open Projects..._ menu item).

![Projects](./Images/projects.png)

#####Step 4. Build JDemetra+

Build JDemetra+ and then NbDemetra-Parent. You should have access to the internet for building the software the first time (many dependencies will be automatically downloaded).

![Build](./Images/build.png)

#####Step 5. Run JDemetra+

The main application is NbDemetra. Double click on it to open it.

![NbDemetra](./Images/nbdemetra.png)

and run it through (for instance) the menu item _Run -> Run Project (NbDemetra)_.