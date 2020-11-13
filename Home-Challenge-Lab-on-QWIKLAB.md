Welcome to the GCP-Learning wiki!

Getting Started: Create and Manage Cloud Resources: Challenge Lab GSP313

Created by Dev Kumar Verma

https://www.qwiklabs.com/focuses/10258?parent=catalog

# Topics tested:

* Create an instance

* Create a 3-node Kubernetes cluster and run a simple service

* Create an HTTP(s) load balancer in front of two web servers

* The challenge contains 3 compulsory tasks:

* Create a project jumphost instance (zone: us-east1-b);

* Create a Kubernetes service cluster;

* Setup an HTTP load balancer to create the web server frontend.

## Task 1: Create a project jumphost instance
You will use this instance to perform maintenance for the project.

Requirements:

Name the instance nucleus-jumphost.

Use an f1-micro machine type.

Use the default image type (Debian Linux).

Hint: Refer and modify the procedures in the lab GSP001 Creating a Virtual Machine.

gcloud auth list

gcloud config list project

In the Cloud Console, on the Navigation menu (), click Compute Engine VM Instances.

This may take a minute to initialize for the first time.

To create a new instance, click Create.

Name the instance nucleus-jumphost.

Use an f1-micro machine type.

Use the default image type (Debian Linux).

## Task 2: Create a Kubernetes service cluster
The team is building an application that will use a service running on Kubernetes. You need to:

Create a cluster (in the us-east1-b zone) to host the service.

Use the Docker container hello-app (gcr.io/google-samples/hello-app:2.0) as a place holder; the team will replace the container with their own work later.

Expose the app on port 8080.

Hint: Refer and modify the procedures in the lab GSP100 Kubernetes Engine: Qwik Start.

To set your default compute zone to us-east1-b, start a new session in Cloud Shell, and run the following command:


gcloud config set compute/zone us-east1-b
To create a cluster, run the following command, replacing [CLUSTER-NAME] with the name you choose for the cluster (for example:my-cluster).


gcloud container clusters create [CLUSTER-NAME]
gcloud container clusters create nucleus-cluster

To authenticate the cluster, run the following command, replacing [CLUSTER-NAME] with the name of your cluster:


gcloud container clusters get-credentials [CLUSTER-NAME]
gcloud container clusters get-credentials nucleus-cluster

To create a new Deployment hello-server from the hello-app container image, run the following kubectl create command:


kubectl create deployment hello-server --image=gcr.io/google-samples/hello-app:2.0
To create a Kubernetes Service, which is a Kubernetes resource that lets you expose your application to external traffic, run the following kubectl expose command:


kubectl expose deployment hello-server --type=LoadBalancer --port 8080
In this command:

--port specifies the port that the container exposes.

type="LoadBalancer" creates a Compute Engine load balancer for your container.


To inspect the hello-server Service, run kubectl get:


kubectl get service
To view the application from your web browser, open a new tab and enter the following address, replacing [EXTERNAL IP] with the EXTERNAL-IP for hello-server.


http://[EXTERNAL-IP]:8080
 

gcloud config set compute/zone us-east1-bgcloud container clusters create nucleus-jumphost-webserver1gcloud container clusters get-credentials nucleus-jumphost-webserver1kubectl create deployment hello-app --image=gcr.io/google-samples/hello-app:2.0kubectl expose deployment hello-app --type=LoadBalancer --port 8080kubectl get service

 

**## Task 3: Set up an HTTP load balancer**
You will serve the site via nginx web servers, but you want to ensure that the environment is fault-tolerant. Create an HTTP load balancer with a managed instance group of 2 nginx web servers. Use the following code to configure the web servers; the team will replace this with their own configuration later.

Hint: Refer and modify the procedures in the lab GSP007 Set Up Network and HTTP Load Balancers.

Make sure you:

create the instance-group with –size 2;

create the backend-services to the zone us-east1-b.

cat << EOF > startup.sh #! /bin/bash apt-get update apt-get install -y nginx service nginx start sed -i -- 's/nginx/Google Cloud Platform - '"\$HOSTNAME"'/' /var/www/html/index.nginx-debian.html EOF

You need to:

Create an instance template.

Create a target pool.

Create a managed instance group.

Create a firewall rule to allow traffic (80/tcp).

Create a health check.

Create a backend service, and attach the managed instance group.

Create a URL map, and target the HTTP proxy to route requests to your URL map.

Create a forwarding rule.

Creating an instance template:


gcloud compute instance-templates create nginx-template \
--metadata-from-file startup-script=startup.sh
Creating a 

target pool:


gcloud compute target-pools create nginx-pool
This command will ask you the location where you want to create the target pool. If it’s not us-east1, type “n”.

Select the number corresponding to us-east1 in the list. In my case it was 18. Type 18 and hit Enter.

Creating a 

managed instance group:


gcloud compute instance-groups managed create nginx-group \
--base-instance-name nginx \
--size 2 \
--template nginx-template \
--target-pool nginx-poolgcloud compute instances list
Creating a 

firewall rule to allow traffic (80/tcp):


gcloud compute firewall-rules create www-firewall --allow tcp:80gcloud compute forwarding-rules create nginx-lb \
--region us-east1 \
--ports=80 \
--target-pool nginx-poolgcloud compute forwarding-rules list
Creating a 

health check:


gcloud compute http-health-checks create http-basic-checkgcloud compute instance-groups managed \
set-named-ports nginx-group \
--named-ports http:80
Creating a 

backend service and attach the manged instance group:


gcloud compute backend-services create nginx-backend \
--protocol HTTP --http-health-checks http-basic-check --globalgcloud compute backend-services add-backend nginx-backend \
--instance-group nginx-group \
--instance-group-zone us-east1-b \
--global
Creating a 

URL map and target HTTP proxy to route requests to your URL map:


gcloud compute url-maps create web-map \
--default-service nginx-backendgcloud compute target-http-proxies create http-lb-proxy \
--url-map web-map
Creating a 

forwarding rule:


gcloud compute forwarding-rules create http-content-rule \
--global \
--target-http-proxy http-lb-proxy \
--ports 80gcloud compute forwarding-rules list