# Short title

Build a chatbot

# Long title

Build a chatbot that uses Watson Assistant and Elasticsearch

# Author

* Max Shapiro <MaxShapiro32@ibm.com>

# URLs

### Github repo

* https://github.com/IBM/elasticsearch-chatbot

# Summary

This Code Pattern, creates a Node.js chatbot application that uses Watson Assistant and Elasticsearch. The application can run on either Kubernetes or Cloud Foundry.

# Technologies

* Containers
* Conversation
* Node.js

# Description

This code pattern is based on the chatbot that is being used for the [IBM Developer mobile application](https://itunes.apple.com/us/app/ibm-developer/id1450996651). Similarly to the chatbot used for that application, the chatbot for this code pattern also utilizes Watson Assistant and Elasticsearch. The chatbot for this code pattern uses TV shows data from [TV Maze](http://www.tvmaze.com/api) to make recommendations and provide show information.

After completing this pattern, you will understand how to:

* Create a chatbot end to end
* Deploy and run a Node.js application on Kubernetes and/or Cloud Foundry

# Flow

## Kubernetes

![](https://github.com/IBM/elasticsearch-chatbot/blob/master/readme_images/kube_architecture.png)

## Cloud Foundry

![](https://github.com/IBM/elasticsearch-chatbot/blob/master/readme_images/cf_architecture.png)

1. User interacts with chatbot from the React UI of the mobile application by asking question via text.
2. React UI sends User's message to the Node.js backend on Cloud Foundry. 
3. The Node.js backend sends the message to Watson Assistant to determine the intent and entities of the User's message.
4. The Node.js backend querys the Elasticsearch database based on the intents and entities processed by Watson Assistant.
5. The response and results are sent to the React UI.

# Instructions

> Find the detailed steps for this pattern in the [readme file](https://github.com/IBM/elasticsearch-chatbot/blob/master/README.md). The steps will show you how to:

1. Deploy to the cloud using either Kubernetes or Cloud Foundry.

# Components and services

* Cloud Foundry
* Docker
* IBM Cloud
* Kubernetes
* Watson Assistant
* Elasticsearch

# Runtimes

* javascript/node
