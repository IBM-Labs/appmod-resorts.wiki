# Short Name

App Modernization using Transformation Advisor and Microclimate

# Short Description

Transform your traditional on-premise application and deploy it as a containerized app on public or private cloud environments

# Offering Type

Cloud

# Introduction

If you have existing on-premise WebSphere Application Server apps and can benefit by moving them to the cloud, this code pattern is for you. We'll use a simple app to show you how to run a custom Data Collector to analyze an app and provide recommendations, cost estimates, and detailed reports to help with any transformation project. Transformation Advisor will automatically generate the artifacts you need to get your application deployed and running in a Liberty container on the cloud. We'll use Microclimate to deploy the sample app to IBM Cloud Private or use a generated migration bundle and Helm chart to deploy the app to IBM Cloud Kubernetes Service (on public IBM Cloud).

# Author

By Dana Price, Dan Banta, Daniel Xu, Mark Sturdevant

# Code

* https://github.com/IBM/appmod-resorts

# Demo

* N/A

# Video

* TODO

# Overview

Migrating a traditional WAS application from on-premise to running in a Liberty container on IBM Cloud Private. Using Transformation Advisor and Microclimate to move the application and then enhancing the application to leverage Watson services available on ICP.

When the reader has completed this code pattern, they will understand how to:

* goal 1
* goal 2

# Flow

![](https://github.com/IBM/appmod-resorts/raw/master/doc/source/images/architecture.png)

## Flow
1. Build custom Data Collector in Transformation Advisor
2. Download and run custom Data Collector on-premise
3. Upload results and binaries
5. Review analysis
6. Modernize and migrate app

## Included components
* [Transformation Advisor](https://www.youtube.com/watch?v=yBZVb0KfPlc): Not every workload should move to cloud. The right choice can yield large cost savings and speed time to market. The Transformation Advisor tool can help you decide.
* [Microclimate](https://microclimate-dev2ops.github.io/videos/Microclimateoverview.mp4): Create, build, test and deploy applications in one seamless experience to help development teams modernize existing applications.
* [IBM Cloud Kubernetes Service](https://console.bluemix.net/docs/containers/container_index.html): IBM Cloud Kubernetes Service manages highly available apps inside Docker containers and Kubernetes clusters on the IBM Cloud.
* [WebSphere Liberty](https://developer.ibm.com/wasdev/websphere-liberty): A dynamic and easy-to-use Java EE application server, with fast startup times, no server restarts to pick up changes, and a simple XML configuration.

## Featured technologies
* [IBM Cloud Private](https://www.ibm.com/cloud/private): Drive innovation. Transform your enterprise. IBM Cloud Private: speed of public, control of private. IBM Cloud. The cloud for smarter business.
* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.
* [Containers](https://www.ibm.com/cloud-computing/bluemix/containers): Virtual software objects that include all the elements that an app needs to run.
* [Java](https://java.com/): A secure, object-oriented programming language for creating applications.

# Blog

## Blog Title

## Blog Author

## Blog Content

# Links
* [Transformation Advisor introductory video](https://www.youtube.com/watch?v=yBZVb0KfPlc)
* [IBM Microclimate demo video](https://microclimate-dev2ops.github.io/videos/Microclimateoverview.mp4)
* [Microclimate learning resources and documentation](https://microclimate-dev2ops.github.io/)
* [Deploying Transformation Advisor](https://developer.ibm.com/recipes/tutorials/deploying-transformation-advisor-into-ibm-cloud-private/)
* [Tutorial: Deploying apps into Kubernetes clusters](https://console.bluemix.net/docs/containers/cs_tutorials_apps.html#cs_apps_tutorial)
