####Here you start all of the projects up.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/AllMembersUp.png)

####Find the Lighthouse in your running services and end task it; which will cause it to be unreachable.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/EndTaskOnLightHouse.png)	


####At this point if you wanted to you could force the unreachable member to leave or be down.  
####Go ahead and start a new debug instance for Lighthouse and watch it join again.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/StartNewLighthouseInstance.png)	


####Now the member is considered down because the new lighthouse joining is being reincarnated.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/LighthouseInstanceReincarnated.png)

####Now lighthouse is considered to be removed.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/MemberRemovedFromUnreachable.png)	


####Now lighthouse is joining and backup.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://raw.githubusercontent.com/cgstevens/Akka.Cluster.Monitor/master/pics/NewLighthouseInstanceRejoined.png)	