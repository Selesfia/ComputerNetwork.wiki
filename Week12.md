Question : The requirement is that the VM with no external ip. Steps: Instance Template -> Instance Group (Managed) —> Load Balancer. </br>

Hints: 
1. In the instance template , you need to write some scripts to install apache server 
2. Firewall rules for load balancer to check the health of www servers.

## Create Instance Template
1. Give a name "my-template1" -> Set region "asia-east1" -> Machine configuration "N1" -> Change Boot disk "Ubuntu" -> Allow HTTP traffic -> Network "myvpc1" -> Paste below script at Automation -> Create

```
#! /bin/bash
apt update
apt -y install apache2
cat <<EOF > /var/www/html/index.html
<html><body><p>Linux startup script added directly. $(hostname -I) </p></body></html>
```

## Create Instance Group
1. New managed instance group (stateless) -> Give a name "mygroup1" -> Instance template "my-template1" -> Location "multiple zone" -> Max number of instances "1" -> Min number of instances "3" -> Create health check "instance-group-hc" -> Check interval "10", timeout "10" -> Healthy threshold "3" -> Unhealthy threshold "3" -> Create

## Create Cloud NAT gateway
1. Create new -> Give a name "myvpc1-nat" -> Network "myvpc1" -> Region "asia-east1" -> 

## Create Load Balancer
1. Type of load balancer "Application Load Balancer (HTTP/HTTPS)" -> Public facing or internal "Public facing (external)" -> Global or single region deployment "Best for regional workloads" -> Configure
2. Give a name "mylb" -> Set region "asia-east1" -> Network "myvpc1", Proxy-only subnet: proxy-subnet 10.0.0.0/24 -> Create front end "myfe" -> Create back end "mybe" -> Choose instance group "mygroup1" -> Set port number to "80" -> Create health check "be-hc" -> Save -> Create

## 

**PS : Remember to delete the resources that you created if you don't use it anymore.**

26/11/2024