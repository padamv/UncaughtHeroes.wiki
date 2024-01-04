# Background
JRebel is a tool, that speeds up the process of redeploying Jar files to local environments. 

You can read the JRebel documentation [here.](https://manuals.jrebel.com/jrebel/)

The current workflow consists of making changes in the code, rebuilding the docker image and then restarting the application.
It doesn't matter if we change 1 line or 1000 lines, we have to do all the steps, and this can take 2 or so minutes every time, which adds up quickly in the development timeline. With JRebel, this process takes seconds instead of minutes.

# Setup
1. Open IntelliJ and go to "Settings" menu, select "Plugins" and search for the "JRebel and XRebel" plugin and install it:
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/716db44e-4b8f-4950-9310-db49e743bf7e)
2. Once the plugin is installed, go to the "Help" menu in IntelliJ, select "JRebel" and select "Activation":
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/2c3d6d79-fdd6-40a9-9db2-e6d2541ff44f)
3. Activate JRebel with the Team URL and with your email address and click on "Activate JRebel"
4. To connect JRebel to our application, go to "Settings" menu, select "JRebel & XRebel" and click on "JRebel Remote Servers" and add `http://localhost:12345`as a server URL. The port can be changed, if you also modify docker-compose.yml and the Dockerfile-backend files.
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/89d8ca17-440f-49b3-9674-4f95c13d3ebb)

# Usage
1. On the left side of IntelliJ, click on the JRebel icon and check the two checkboxes. If this is your first time using JRebel on this project, this action will create a rebel.xml and rebel-remote.xml files inside the resources folder of the project.
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/f95cdd5e-c144-4bdc-8504-d0684d2a26f2)
2. Create a new docker image with the newly added xml files and start the application
3. After the application starts, you can make modifications to the code, and start any Maven lifecycle apart from clean. JRebel should detect the changes, and your changes will be applied to the application. Inside the JRebel console, you can see the latest updates:
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/08e7be40-d5ae-4c45-8a0f-2bd3bb95ac35)
You should also see the updates in the Docker logs:
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/99027310-e093-4b84-b149-5bb76f4bbaba)
4. You can also start the synchronization with the dedicated synchronization button in IntelliJ
![image](https://github.com/padamv/UncaughtHeroes/assets/25488211/9aeb744e-c664-4381-877a-95ca952405f7)







