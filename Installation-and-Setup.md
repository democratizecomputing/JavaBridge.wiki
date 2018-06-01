1. Install the latest version python
2. Install the latest version of java
3. Install the latest version of googleclound sdk
4. Install "ant" using homebrew
5. Clone JavaBridge using 'git clone url-to-download-JB'
6. Create a '.bash_profile' with the location to the path
     * Path="$PATH:/filepath/appengine-java-sdk-versionnumber/bin"
7. Switch to javaBridge branch from the master branch using 'git checkout branchname'
8. Run 'git submidule update --init'
9. 'cd' to appinventor in order to run the build.xml file using 'ant'
#Problems finding and running the 'java_dev_appserver.sh'
#10. After successful execution, 'cd' back to JavaBridge directory to run 'java_dev_appserver.sh'
#11. On chrome preferably: go to localhost:8888
#12. Now you can play with appinventor locally instead of the live version