# Google Cloud
* Go to https://cloud.google.com
* Login > console > Menu Bar Left Side
* In menu > compute engine -- should show VM instances
* Create Instance
* Name: flaskapi
* Select smallest RAM / CPU possible for demo
* Bootdisk: any Ubuntu
* Firewall: Allow HTTP and HTTPS traffic
* Click create

Next, we need to allow network access to the VM. For learning purposes, we will allow all IP addresses the option to connect. 
* Menu Bar Left Side > VPC Network
* Create VPC network
* Subnets > automatic