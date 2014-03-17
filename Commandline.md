# Windows Commandline

* start windows control panels from run or console:  
http://ss64.com/nt/run.html  
http://pcsupport.about.com/od/tipstricks/a/control-panel-command-line.htm  

* recursively delete all files and folders
```
for /f %i in ('dir /s/a/b .*') do del %i /q/s
for /f %i in ('dir /s/a/b .*') do rmdir %i /q/s
```

* build all maven projects in a sub directory called ...Build
```
for /f %i in ('dir /b/a:d *Build') do pushd . && cd %i & mvn clean install & popd
```
* build maven projects from Directory list
```
for /d %i in (dirA dirB) do pushd . && cd %i & mvn clean install & popd
```
### export smart card certificates in WIN7.

1. open mmc.exe
2. File > Add/Remove Snapin 
3. select "Certificates" > "Add" > OK
4. select "Console Root\Certificates - Current User\Personal\Certificates
5. choose the certifcate
6. click on certificate with right mouse button 
7. all tasks > export
8. enter path where to store file to 
9. ok
