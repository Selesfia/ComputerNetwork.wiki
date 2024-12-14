# Access Unmanaged Load Balance without VM External IP
## Create VM1
1. Create new instance -> Give a name "myvm1" -> Set the zone to "asia-east1-a" -> Choose N1 machine type -> Change the OS to "Ubuntu" -> Allow HTTP traffic -> Network interfaces -> choose "myvpc1" -> At automation paste the below script -> Create
```
#! [/bin](tg://bot_command?command=bin)[/bash](tg://bot_command?command=bash)
 apt update
 apt -y install apache2
 cat <<EOF > [/var](tg://bot_command?command=var)[/www](tg://bot_command?command=www)[/html](tg://bot_command?command=html)[/index](tg://bot_command?command=index).html
 <html><body><p>Linux startup script added directly. $(hostname -I) </p></body></html>
```

## Create VM2
1. Create new instance -> Give a name "myvm2" -> Set the zone to "asia-east1-a" -> Choose N1 machine type -> Change the OS to "Ubuntu" -> Allow HTTP traffic -> Network interfaces -> choose "myvpc1" -> At automation paste the below script -> Create
```
#! [/bin](tg://bot_command?command=bin)[/bash](tg://bot_command?command=bash)
 apt update
 apt -y install apache2
 cat <<EOF > [/var](tg://bot_command?command=var)[/www](tg://bot_command?command=www)[/html](tg://bot_command?command=html)[/index](tg://bot_command?command=index).html
 <html><body><p>Linux startup script added directly. $(hostname -I) </p></body></html>
```
## Create Instance Group
1. New unmanaged instance group -> Give a name "mygroup" -> Set the zone "asia-east1-a" -> Network "myvpc1" -> Choose VM instances "myvm1" and "myvm2" -> Create

## Create Load Balancing
1. Type of load balancer "Application Load Balancer (HTTP/HTTPS)" -> Public facing or internal "Public facing (external)" -> Global or single region deployment "Best for regional workloads" -> Configure
2. Give a name "mylb" -> Set region "asia-east1" -> Network "myvpc1", Proxy-only subnet: myvpc1-proxy-subnet 10.0.0.0/24 -> Create front end "myfrontend" -> Create back end "mybackend" -> Choose instance group "mygroup" -> Set port number to 80 -> Create health check "myheathcheck" -> Save -> Create

## Create Firewall Rule
1. Create -> Give a name "myvpc1-allowhttp2" -> Network "myvpc1" -> Target tags "http2" -> Source IPv4 "10.0.0.0/8" -> Port "80" -> Create
2. 1. Create -> Give a name "myvpc1-allow-hc" -> Network "myvpc1" -> Target tags "hc" -> Source IPv4 "35.191.0.0/16", "130.211.0.0/22" -> Port "80" -> Create

## Edit VM
1. Edit myvm1 -> Disable HTTP traffic -> Network tags add "http2", "hc" -> Set external IP to "none" -> Save
2. Edit myvm2 -> Disable HTTP traffic -> Network tags add "http2", "hc" -> Set external IP to "none" -> Save

![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(1).png)

**Result**
![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(2).png)

# Access Managed Load Balance
## Create Instance Template
1. Give a name "my-template1" -> Set region "asia-east1" -> Machine configuration "N1" -> Change Boot disk "Ubuntu" -> Allow HTTP traffic -> Paste below script at Automation -> Create
```
#! [/bin](tg://bot_command?command=bin)[/bash](tg://bot_command?command=bash)
 apt update
 apt -y install apache2
 cat <<EOF > [/var](tg://bot_command?command=var)[/www](tg://bot_command?command=www)[/html](tg://bot_command?command=html)[/index](tg://bot_command?command=index).html
 <html><body><p>Linux startup script added directly. $(hostname -I) </p></body></html>
```

## Create Instance Group
1. New managed instance group (stateless) -> Give a name "mygroup2" -> Instance template "my-template1" -> Location "multiple zone" -> Max number of instances "1" -> Min number of instances "3" -> Create health check "instance-group-hc" -> Check interval "10", timeout "10" -> Healthy threshold "3" -> Unhealthy threshold "3" -> Create
2. SSH to VM that is created by instance template -> `cat /dev/zero > /dev/null`

**Before**
![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(3).png)

**After**
![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(4).png)
![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(5).png)

**If it over than 60%, then it will create more instance**

![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(6).png)

## Create Load Balancer
1. Type of load balancer "Application Load Balancer (HTTP/HTTPS)" -> Public facing or internal "Public facing (external)" -> Global or single region deployment "Best for regional workloads" -> Configure
2. Give a name "mylb2" -> Set region "asia-east1" -> Network "Default", Proxy-only subnet: proxy-subnet 10.0.0.0/24 -> Create front end "myfe" -> Create back end "mybe" -> Choose instance group "mygroup2" -> Set port number to 80 -> Create health check "myhc" -> Save -> Create
3. Access the load balancer ip address

![](https://github.com/Selesfia/ComputerNetwork/blob/main/12-11(7).png)

12/11/2024