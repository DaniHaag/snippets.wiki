# Windows Commandline

* start windows control panels from run or console:  
http://ss64.com/nt/run.html  
http://pcsupport.about.com/od/tipstricks/a/control-panel-command-line.htm  

* recursively delete all files and folders
```cmd 
for /f %i in ('dir /s/a/b .*') do del %i /q/s
for /f %i in ('dir /s/a/b .*') do rmdir %i /q/s
```

* build all maven projects in a sub directory called ...Build
```cmd 
for /f %i in ('dir /b/a:d *Build') do pushd . && cd %i & mvn clean install & popd
```
* build maven projects from Directory list
```cmd 
for /d %i in (dirA dirB) do pushd . && cd %i & mvn clean install & popd
```

* poor man's cron/AT every x seconds (kill ie every second)
```cmd 
for /L %i in (0,1,100) do ping 192.168.1.1 -w 1000 -n 1 > nul || taskkill /f /im "iexplore.exe"
```

* poor man's print a whole directory with pdf
```cmd 
for /f "delims=\" %i in ('dir /o:n /b *.pdf') do "C:\Program Files (x86)\Adobe\Reader 11.0\Reader\AcroRd32.exe" /t "%~fi" && sleep 10
```

* poor man's network scanner
```cmd 
for /l %i in (1,1,255) do echo off &&  ping -n 1 192.168.0.%i > null && echo  192.168.0.%i
```
```powershell 
    $port = 3389
    1..255 | foreach { $IPS = "10.20.1.$_"
    $Res = Test-NetConnection $IPS -Port $port
        if ($Res.TcpTestSucceeded) 
        {
            Write-Host $Res.ComputerName port $port open $Res.TcpTestSucceeded
        }
    }
```
```bash
for ip in 192.168.120.{1..254}; do (ping -c1 -W1 ${ip} > /dev/null && echo ${ip} &) done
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


### powershell

open a tcp port in powershell (returns if successful fails if not successfull)

```powershell
(New-Object System.Net.Sockets.TcpClient).Connect('<remote server>', <port>)
```

e.g. `(New-Object System.Net.Sockets.TcpClient).Connect("127.0.0.1", 80)`
alternatively:
Test-NetConnection google.com -Port 80

wget alternative on powershell. (download a file to the local filesystem)

```powershell
(new-object System.Net.WebClient).DownloadFile( '<url>', '<path>')
(new-object System.Net.WebClient).DownloadFile( 'http://localhost:8080/test.html', $home+'\Downloads\test.html')
```