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

# App Modernization using Transformation Advisor and Microclimate

In this code pattern, we will use Transformation Advisor to evaluate an on-premise traditional WebSphere application for deployment on public and/or private cloud environments. We'll use Transformation Advisor's integration with Microclimate to deploy the app in a Liberty container running on IBM Cloud Private. We'll also download the generated migration bundle and use its Helm chart to deploy the containerized app to IBM Cloud Kubernetes Service (on IBM Cloud Public).

A sample web app is provided to demonstrate migration from on-premise to the cloud.

When the reader has completed this code pattern, they will understand how to:

* Use Transformation Advisor to create a custom Data Collector
* Run the custom Data Collector to analyze a traditional WebSphere app
* Review the Transformation Advisor reports to see migration complexity, cost, and recommendations
* Generate artifacts to containerize the app
* Move the modernized app to IBM Cloud Private using Microclimate
* Move the modernized app to IBM Cloud Kubernetes Service using a generated migration bundle

# Flow

![](https://github.com/IBM/appmod-resorts/raw/master/doc/source/images/architecture.png)

## Flow
1. Developer downloads a custom Data Collector from Transformation Advisor
2. Developer runs the Data Collector on the traditional WebSphere Application Server host
3. Data Collector analysis is uploaded (automatically or manually)
4. Developer reviews recommendations in Transformation Advisor and creates a migration bundle
5. Transformation Advisor deploys the modernized app as a containerized Liberty app on IBM Private Cloud via Microclimate
6. Developer downloads migration bundle
7. Developer uses Docker to build an image and upload it to IBM Cloud Container Registry
8. Developer uses generated Helm chart to deploy the modernized app as a containerized Liberty app on IBM Cloud Kubernetes Service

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
