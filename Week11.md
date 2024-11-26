# Create VM without Public IP
1. Go to google cloud console -> VM instances -> create new instance
2. Give it a name "vm-no-publicip" -> Choose region "asia-east1(Taiwan)"
3. Change to "N1" machine and change the boot disk to "Ubuntu"
4. In the Network interfaces section, under the External IP column, select None.
5. SSH and Ping 8.8.8.8

![](https://github.com/Selesfia/ComputerNetwork/blob/main/19-11(1).png)

# Collect Apache web server metrics with the Ops Agent
[Reference](https://cloud.google.com/monitoring/monitor-compute-engine-virtual-machine?hl=en)

1. Go to google cloud console -> VM instances -> create new instance
2. Give it a name "vm1-tw" -> Choose region "asia-east1(Taiwan)"
3. Change to "N1" machine and change the boot disk to "Ubuntu" -> Enable HTTP traffic
4. Go to Advanced Option -> Management -> Automation -> and paste the below script -> Create

```
#! [/bin](tg://bot_command?command=bin)[/bash](tg://bot_command?command=bash)
 apt update
 apt -y install apache2
 cat <<EOF > [/var](tg://bot_command?command=var)[/www](tg://bot_command?command=www)[/html](tg://bot_command?command=html)[/index](tg://bot_command?command=index).html
 <html><body><p>Linux startup script added directly. $(hostname -I) </p></body></html>
```

5. Click your VM -> Observability -> install ops agent. PS: Make sure to enable the Compute Engine, Cloud Monitoring, and Cloud Logging APIs.
6. Go to "Monitoring" -> Alerting -> Add your email address
7. SSH -> paste the below script

```
# Configures Ops Agent to collect telemetry from the app and restart Ops Agent.

set -e

# Create a back up of the existing file so existing configurations are not lost.
sudo cp /etc/google-cloud-ops-agent/config.yaml /etc/google-cloud-ops-agent/config.yaml.bak

# Configure the Ops Agent.
sudo tee /etc/google-cloud-ops-agent/config.yaml > /dev/null << EOF
metrics:
  receivers:
    apache:
      type: apache
  service:
    pipelines:
      apache:
        receivers:
          - apache
logging:
  receivers:
    apache_access:
      type: apache_access
    apache_error:
      type: apache_error
  service:
    pipelines:
      apache:
        receivers:
          - apache_access
          - apache_error
EOF

sudo service google-cloud-ops-agent restart
sleep 60
```
8. To test the traffic paste the following script to your VM. `timeout 120 bash -c -- 'while true; do curl localhost; sleep $((RANDOM % 4)) ; done'`
9. Go to Alerting -> Create policy -> Select metric -> VM instance -> Apache -> Workload/apache.cpu.load -> Rolling window "1 minute" -> Threshold value "0.1" -> Choose your email -> Create
10. If the traffic exceed the threshold that is configured then you will receive email

![](https://github.com/Selesfia/ComputerNetwork/blob/main/19-11(3).png)

11. Create new VM based on USA to compare the log time -> On cloud shell run `curl -o /dev/null -s -w 'Total: %{time_total}\n' http://38.81.232.65/` , `curl -o /dev/null -s -w 'Total: %{time_total}\n' http://34.57.50.150/` . Change the ip address to your VM external ip.

![](https://github.com/Selesfia/ComputerNetwork/blob/main/19-11(4).png)

Command : `cat /dev/zero > /dev/null` to increase traffic

19/11/2024