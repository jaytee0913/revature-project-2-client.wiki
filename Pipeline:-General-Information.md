# Overview

The DevOps technologies used to develop Fair Breeze were chosen so that the deployment of the application itself and the communication between the client side and server side were made as lightweight and quick as possible. The ability to scale this project was our primary motivator in many of our technological decisions; below is a list of the technologies used and a description of each. The architecture section contains diagrams to assist in visualizing how they all work together.

# Technologies

## AWS/EC2

## GitHub

## Jenkins

## Tomcat

## Maven

## Webhooks

## Mockito

# Architecture

The following diagram represents the DevOps pipeline.

![Imgur](https://i.imgur.com/jMryYgn.png)

We now give a brief description of each of the numbered steps.

1. A user pushes code from their PC to GitHub.
2. A webhook (or simply a request sent over the web) is sent from GitHub to the EC2 instance, where it is directed to Jenkins.
3. Jenkins sends a clone request for the remote repository back to GitHub.
4. GitHub sends the requested clone back to Jenkins.
5. Jenkins, using Maven, builds the project.
6. Maven builds a .war file.
7. Jenkins deploys the .war file to the Tomcat web container in the EC2 instance.
8. Jenkins sends a status update to Slack.
