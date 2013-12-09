## Dev Setup
  
  * Clone project into local, 

   ```
    git clone git@github.com:AntStudio/moon.git
   ```
  
 * Build eclipse project(first need install [maven](http://maven.apache.org/run-maven/index.html))
   open command shell, go to the moon folder,then do:
   ```
     mvn eclipse:eclipse
   ``` 

 * Import project into eclipse
   right click on the 'Project Explorer', then select import-->Existing Projects into Workspace-->select the moon project path

 * Right click the moon project--> Properties-->Deployment Assembly
   click add button --> Java Build Path Entries --> Maven dependencies

 * Then add to server,and run moon,go to http://localhost:8080/moon