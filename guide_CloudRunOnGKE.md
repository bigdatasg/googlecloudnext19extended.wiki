## Google CloudRun on GKE - Concise workshop guide
#### Created: 19 May 2019
#### Added: 20 May 2019
  ———————————————————————
### Steps (To be performed on Google Cloud Platform)
#### 1. Create a GKE Cluster with CloudRun Enabled
```
*gcloud beta container clusters create run-gke \
--addons HorizontalPodAutoscaling,HttpLoadBalancing,Istio,CloudRun \
--scopes cloud-platform \
--zone us-central1-a \
--machine-type n1-standard-4 \
--enable-stackdriver-kubernetes \
--no-enable-ip-alias*
```
**<PUT SCREENSHOT HERE>**

#### 2. Deploy a service to CloudRun on GKE

**Deploy your container to the cluster you just created**
Steps:
1. Navigation menu > CloudRun > Create Service
2. Settings to apply here:
  - **Sample Container Image:** *`gcr.io/cloudrun/hello`*
  - **Service Name:** *`hello-run-gke`*
  - **Location (dropdown):** *`select the cluster you created`*
  - **Namespace:** *`default`*
  - **Connectivity Choice:** *`External`*
**<PUT SCREENSHOT HERE>**
3. Wait for green check to appear - to indicate service created
4. Copy paste the URL indicated on top of this page (required later).
  - Example of URL: *`http://hello-run-gke.default.example.com`*

#### 3. Access your deployed service
1. Go to *Navigation Menu > Kubernetes Engine > Services*. This displays the list of services. Scroll down to the istio-ingressgateway service and copy the IP address (shown next to Load balancer)
  - Example of IP Address: *`104.154.29.72:80`*
**<PUT SCREENSHOT HERE!>**
2. From CloudShell use curl to access the service. This command has the format: 
`*curl -v -H "Host: <Service URL>" http://<IP Address>*`
- Example of curl request:
`*curl -v -H "Host: hello-run-gke.default.example.com" http://104.154.29.72:80*`
In response you should see HTTP 200 alongwith a congratulations message 
**<Put SCREENSHOT HERE>**
Notes for above 2 steps:
- We use **_curl_** to send a request and verify the service is working using the cluster's IP address
- To avoid setting up DNS, we send the request to **_Istio Ingress Gateway_** with the target host that should handle the request as an HTTP header. (The hostname should be the URL copied in the previous step). Note: Hostname should be of the form: 
*`http://*service-name*.*namespace*.example.com`*

#### 4. Clean up actions
- **Why?** - Save the costs and be a good cloud citizen.
1. You must delete the cluster to stop the CloudRun on GKE components from running. Note: This will permanently delete the workloads on the cluster and cluster state.
2. Go to *Menu > GKE > your cluster > delete button*
**<Put Screenshot Here>**

#### Appendix: Useful commands:

- **List active account name (currently in use)**:
  - *gcloud auth list*

- **List Project ID (currently in use)**:
  - *gcloud config list project*
