# Welcome to the LeetCode wiki!

# Setting up the project in Eclipse
1. Git Clone the project.
2. In Eclipse. File -> Import....
3. Maven -> Existing Maven Projects.
4. Select the cloned LeetCode folder as the Root Directory and click Finish.
5. Right click on src folder and choose Build Path -> Use as Source Folder.
6. Right click on any test class in test source folder. And select Run as -> TestNG Test.
7. Enjoy!

Trouble shooting:

1. If you see two missing path entries of leetcode/src/main/java and leetcode/src/test/java in project build path (Right click on the leetcode project and select Build Path -> Configure Build Path...), remove them from build path.
2. If you see java.net.SocketException: Software caused connection abort: socket write error when run TestNG test, it is because conflicts found in TestNG library. You can either uninstall the TestNG plugin in your Eclipse, or select Windows -> Preferences. In TestNG settings, untick Use project TestNG jar.

# Setting up the project in IntelliJ IDEA
1. Git Clone the project.
2. Open IntelliJ IDEA. Select Import Project.
3. Browse to the cloned LeetCode folder. Select pom.xml file and click OK.
4. In the next dialog, use the cloned LeetCode folder as the Root Directory and click several Next, then Finish (You need to configure the JDK in one dialog if you haven't configure it).
5. After the project is imported, right click on it and select Open Module Settings.
6. In the sources tab, select src folder and mark as Sources. Then select test folder and mark as Tests. Click OK.
7. Right click on any test class in test folder. And select Run 'xxxx'.
8. Enjoy!
 

