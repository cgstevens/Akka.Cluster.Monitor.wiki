[Example in action! ControlAkkaServices.mp4](https://github.com/cgstevens/Akka.Cluster.Monitor/raw/master/Help/ControlAkkaServices.mp4)


I have create a new webpage and you can access it by navigating to http://localhost:8088/#/akka/servicestatus.  
This page shows you to see the status of the services and allows you to start or stop the services.  
You can watch the members leave the cluster by view the page http://localhost:8088/#/akka/report.  

You must install the services and I have provided the install and uninstall batch files; you must run as Adminstrator.  
<b>Install:</b> https://github.com/cgstevens/Akka.Cluster.Monitor/blob/master/InstallServices.cmd  
<b>Uninstall:</b> https://github.com/cgstevens/Akka.Cluster.Monitor/blob/master/UnInstallServices.cmd  



Your website must have Administrator privs or you can follow the example to give non admins rights to stop and start services.  
http://stackoverflow.com/questions/4436558/start-stop-a-windows-service-from-a-non-administrator-user-account
<br/>
If you are running your services as a local or domain user that does not have admin privs you will need to grant that user to the service.  
http://craig.dubculture.co.nz/blog/2007/12/07/querying-the-status-of-a-windows-service/

https://www.microsoft.com/en-us/download/details.aspx?id=23510  
* `subinacl /service Lighthouse /grant=mydomain\svc_devuser=s  `
* `subinacl /service Commissions.ServiceTasker /grant=mydomain\svc_devuser=s  `
* `subinacl /service Commissions.ServiceWorker /grant=mydomain\svc_devuser=s   `


<br/>
## Demo of of Lighthouse getting stuck.
I had to add Cluster.Leave(Cluster.SelfAddress); then Thread.Sleep(10000); before it does the _lighthouseSystem.Shutdown(); 
[LighthouseStuckLeaving.mp4](https://github.com/cgstevens/Akka.Cluster.Monitor/blob/master/Help/LighthouseStuckLeaving.mp4)  
Sorry for the long pause as I was originally created the other demo when this happened to me... but you can see that I can force the member down and restart that service.