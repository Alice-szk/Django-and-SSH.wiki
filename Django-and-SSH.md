# SSH

## SSH framework. 
Official statement: SSH is an integrated framework of struts+spring+hibernate and a popular open source framework for web applications. 

SSH is not a framework, but a close combination of multiple frameworks (Struts, Spring, and Hibernate) to build flexible, easy-to-extend multi-tier Web applications. 

The Java EE architecture is roughly divided into the following levels: 

Physical layer (POJO layer). 
Data access layer (DAO layer). 
Business logic layer (Service layer). 
Controller layer (Controller layer). 
Presentation layer (View layer). 
In terms of function, the system of SSH framework can be divided into four layers: presentation layer, business logic layer, data persistence layer and domain module layer (entity layer).

![](http://img.blog.csdn.net/20140827172242775?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvaml1cWl5dWxpYW5n/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

## The business process

The basic business process of building the system by SSH is as follows:
1. In the presentation layer, the interactive interface is firstly realized through the JSP page, which is responsible for sending the Request and receiving the Response. Then, Struts delegates the Request received by the ActionServlet to the corresponding Action according to the configuration file (struts-config.xml).
2. In the business layer, the Spring IoC container that manages the service component is responsible for providing the Action with the business Model component and its collaborating object data processing (DAO) component to complete the business logic, as well as container components such as transaction processing and buffer pools to improve system performance and ensure data integrity.
3. In the persistence layer, it relies on Hibernate's object mapping and database interaction to process the data requested by DAO components and return the processing results.

Using the above development model, not only the view, controller and model are completely separated, but also the business logic layer and the persistence layer are separated.
In this way, no matter how the front end changes, the model layer only needs a few changes, and the changes of the database will not affect the front end, greatly improving the reusability of the system.
Moreover, due to the small coupling degree between different layers, it is beneficial for team members to work in parallel, which greatly improves the development efficiency.