# Overview

The DevOps technologies used to develop Fair Breeze were chosen so that the deployment of the application itself and the communication between the client side and server side were made as lightweight and quick as possible. The ability to scale this project was our primary motivator in many of our technological decisions; below is a list of the technologies used and a description of each. The architecture section contains diagrams to assist in visualizing how they all work together.

# Technologies

## AWS/EC2
AWS EC2 (Amazon Web Services: Elastic Compute Cloud), according to Amazon, "... is a web service that provides secure, resizable compute capacity in the cloud."
<br>
<br>
The main purpose of EC2 is to provide developers with complete control of their computing resources. It is called "Elastic" because the capacity of the service scales with the needs of the developer.

## GitHub
GitHub is a remote repository used for storing projects and version control. Since it is a remote repository, a users projects can be accessed from anywhere as long as they have access to their account. Furthermore, it allows multiple developers to have access to a project as well as organize tasks and keep up with the most recent version of the project.

## Jenkins
Jenkins assists in the DevOps process by providing users with an open-source software tool that obviates the need to manually manage certain details of the continuous integration (CI) practice. Written in the Java language, it accomplishes this by automating testing procedures and reporting on changes in real time once they are pushed to a remote repository such as GitHub.

## Tomcat
Tomcat is a web container developed by ASF, the Apache Software Foundation. A web container is simply the part of the web server that interacts with the Java servlet classes and handles requests thereto.

## Maven
Maven, also developed by ASF, is a project management tool. Through the use of the .pom (Project Object Model) file, Maven is able to manage the building process of a project, the reporting of changes, and the project documentation. In summary, Maven provides useful information regarding the project it manages.

## Webhooks
A webhook is nothing more than an HTTP POST request, that allows a user to post data when some event occurs.

## Mockito
Mockito is an open-source framework for Java that facilitates the testing of Java code using automated unit tests, and is generally used in the practice of TDD (Test-Driven Development). Test-Driven Development is a development style in which the tests for a given collection of Java code are written first, and then the actual code is written to pass the previously written tests.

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
