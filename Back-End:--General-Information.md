# Overview

The back-end technologies Fair Breeze was developed with were chosen in order to a deliver responsive, lightweight, and expandable application. Below is a comprehensive list of the individual technologies that were used to this end. The architecture section contains diagrams to assist in visualizing how they all work together.

# Technologies

## PostgreSQL
PostgreSQL is a general purpose and object-relational database management system, the most advanced open source database system.
PostgreSQL is the first database management system that implements multi-version concurrency control (MVCC) feature, even before Oracle. The MVCC feature is known as snapshot isolation in Oracle.

PostgreSQL is a general-purpose object-relational database management system. It allows you to add custom functions developed using different programming languages such as C/C++, Java, etc.

PostgreSQL is designed to be extensible. In PostgreSQL, you can define your own data types, index types, functional languages, etc. If you don’t like any part of the system, you can always develop a custom plugin to enhance it to meet your requirements e.g., adding a new optimizer.
 
## Hibernate
 Hibernate is a high-performance Object/Relational persistence and query service, which is licensed under the open source GNU Lesser General Public License (LGPL).

 Hibernate not only takes care of the mapping from Java classes to database tables (and from Java data types to SQL data types), but also provides data query and retrieval facilities.

## Spring Boot
Spring Boot is an open source Java-based framework used to create a Microservice. It is developed by Pivotal Team and is used to build stand-alone and production ready spring applications.

Spring Boot is an opinionated, convention-over-configuration focused addition to the Spring platform – highly useful to get started with minimum effort and create stand-alone, production-grade applications.

features:
* Create stand-alone Spring applications
* Embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)
* Provide opinionated 'starter' dependencies to simplify your build configuration
* Automatically configure Spring and 3rd party libraries whenever possible
* Provide production-ready features such as metrics, health checks and externalized configuration
* Absolutely no code generation and no requirement for XML configuration

## Java EE
Java Platform, Enterprise Edition (Java EE) is the standard in community-driven enterprise software. Java EE is developed using the Java Community Process, with contributions from industry experts, commercial and open source organizations, Java User Groups, and countless individuals. Each release integrates new features that align with industry needs, improves application portability, and increases developer productivity.

## Maven
Maven is a project management and comprehension tool that provides developers a complete build lifecycle framework. Development team can automate the project's build infrastructure in almost no time as Maven uses a standard directory layout and a default build lifecycle.

In case of multiple development teams environment, Maven can set-up the way to work as per standards in a very short time. As most of the project setups are simple and reusable, Maven makes life of developer easy while creating reports, checks, build and testing automation setups.

## Sprint Tools Suite
The Spring Tool Suite™ (STS) provides the best Eclipse-powered development environment for building Spring-powered enterprise applications. STS supplies tools for all of the latest enterprise Java and Spring, and comes on top of the latest Eclipse releases.

Included with STS is the developer edition of Pivotal tc Server, the drop-in replacement for Apache Tomcat that’s optimized for Spring. With its Spring Insight console, tc Server Developer Edition provides a graphical real-time view of application performance metrics that lets developers identify and diagnose problems from their desktops.

STS supports application targeting to local, virtual and cloud-based servers. It is freely available for development and internal business operations use with no time limits.

# Architecture

## Spring MVC Architecture
The following is a diagram of the Spring MVC Architecture, which explains the back-end architecture implemented to create Fair Breeze, is thanks to [TERASOLUNA's GitHub profile](https://terasolunaorg.github.io/guideline/1.0.1.RELEASE/en/Overview/SpringMVCOverview.html).

![Spring MVC Architecture](https://terasolunaorg.github.io/guideline/1.0.1.RELEASE/en/_images/RequestLifecycle.png)

TERASOLUNA also provided the following information regarding the numbering of the diagram, and thus the work flow of the back-end and processing of HTTP requests:

1. `DispatcherServlet` receives the request.
2. `DispatcherServlet` dispatches the task of selecting an appropriate controller to `HandlerMapping`. `HandlerMapping` selects the controller which is mapped to the incoming request URL and returns the (`selected Handler`) and Controller to `DispatcherServlet`.
3. `DispatcherServlet` dispatches the task of executing of business logic of `Controller` to `HandlerAdapter`.
4. `HandlerAdapter` calls the business logic process of `Controller`.
5. `Controller` executes the business logic, sets the processing result in `Model` and returns the logical name of view to `HandlerAdapter`.
6. `DispatcherServlet` dispatches the task of resolving the `View` corresponding to the View name to `ViewResolver`. `ViewResolver` returns the View mapped to View name.
7. `DispatcherServlet` dispatches the rendering process to returned `View`.
8. `View` renders `Model` data and returns the response.

## Database Architecture

The following diagram represents the database schema we used to achieve the data storing and processing for the Fair Breeze application.

![Database Schema](https://i.imgur.com/SfvrmVJ.png)

One will immediately notice that some of the fields on a few of the tables contain a (stretch) qualifier. This is intended to indicate that as of the current moment, these features have not been implemented and the fields in the table do not correspond to any real data, and are simply set to null for all entries.
