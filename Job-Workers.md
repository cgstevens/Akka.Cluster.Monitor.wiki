This example stems from the [Webcrawler](https://github.com/petabridge/akkadotnet-code-samples/tree/master/Cluster.WebCrawler) project which demonstrates ASP.NET and Windows Service Microservices with Akka.Cluster.

I needed to accomplish the following:  
  * Schedule a set of jobs and have them repeat every x seconds.  
    The work being performed will be getting a set of records and then process those records. 
  * Create a "Job" and have all the work that job needs to do would be completed on the same server.  
  * needed to report back what the status of each job and need a way for the client to subscribe to the running jobs. 
 

![](https://github.com/cgstevens/Akka.Cluster.Monitor/blob/master/pics/JobWorkerExample.PNG)