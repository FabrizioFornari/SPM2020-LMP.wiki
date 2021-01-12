# Project Structure and Design

The project follows the client-server paradigm and it is divided in two main parts: the **front-end**, which defines and manages the interaction between the application and the user, and the **back-end**, whose role is to provide and to manage data. 

The diagram below shows the principal actors and components of the project.

![](https://i.ibb.co/JkhFSpg/Untitled-Diagram.png)

## Front-end

The front-end follows the **Single-Page Application** design pattern, which provides a web application that interacts with the user by dynamically rewriting the current web page with new data from the web server, instead of the default method of the browser loading entire new pages. The goal is faster transitions that make the website feel more like a native app.

### Component

A component is an element that manages a single page of the application: it contains the information about the layout of the page (Html), the styling (CSS) and the logic for the interactions of the user (Javascript or Typescript).

### Service

A service is an element that provides data to one or more components. In this project, services are in charge of getting and sending data from/to the back-end. We can think about a service in terms of a _module_: each service provides a certain functionality and a component can use one or more services based on its aim.

## Back-end

The back-end provides data to the client through the HTTP protocol using the **Representational State Transfer (REST)** software architecture. 

### Rest Controller

A Rest Controller is an element that defines all the functions associated to each endpoint. Each function accepts a certain HTTP method (GET, POST, PUT...), it executes the defined operations and returns an HTTP response with a status based on the result of the execution (200 OK, 404 NOT FOUND...). 

### Database

The database is in charge of storing all the necessary data of the application. The type of data used by the application is best managed by a NoSQL database, which does not rely on SQL relationships. Specifically, _MongoDB_ is a document-based database that permits to store and manage data in an easy way using JSON objects.

### MongoDB Repository

A Repository is the one that manages a certain collection of documents inside the database. It is the interface between the back-end and the database and it is used by Rest Controllers to perform CRUD operations to the database. It contains all the queries that the back-end can perform in a certain collection.
