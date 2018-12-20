### If problems
If you get an error starting services:
 - You need to stop the others containers that are running first:
```
docker ps
```
```
docker stop $(docker ps -a -q) // Stopping environments
```
 -  And share the folder in docker in the settings "File sharing"
```
lando rebuild 
```