# Recent changes:
- Added "The report highlights specific samples facilitates comparing them to historic data" to design goals
- Small changes to description about database and multi-threading

# Introduction
The purpose of UltraQC is to aid in performing analysis on a provided genetic dataset to determine the quality of the genetic sample. This will be done in a Java application based, which will submit the data to a server to generate a versatile and easily transferable web-based report that can be viewed in any modern browser.  
 
# Design goals
Throughout the project we maintain the following design goals:

- #### Provide easy to understand user interface
	To ensure that all users are able to use our application without too much effort, the UI
	should be intuitive and clean. For this we will use existing libraries in our web-based - 
report 
	that have been designed with user friendliness in mind, and allow for quick iteration and 
	implementation of user feedback.

- #### Allow storing of historic data through a command line interface
	It should be trivial to add new data to the database by calling our Java application with 
	nothing more than launch arguments to indicate the path of data to be processed and 
added.

- #### The analysis will allow a well-supported judgement on the sample
	The application should give an indication of what it believes the sample quality is, but 
should focus on giving the user relevant charts and data primarily. These charts and 
numbers must compare datasets with historical data to allow quick and simple user 
analysis.

- #The report highlights specific samples facilitates comparing them to historic data
	Samples that may need further examination must be easily found in the report. They 
should then allow you to compare them to historic data ranges for judgement.


- #### There is no inherent limit to the amount of data that may be processed
	The application should remain quick and fast even with several gigabytes of data are 
stored in the database. This will be done through intelligent database design and careful 
consideration of what data must be stored and retrieved.

- #### The report can be viewed on every operating system
	We should seek to maximize compatibility with operating systems and mobile devices. 
This is trivial to do with a web-based report, as these can be opened on any modern 
device. By using response design, making it work on mobile devices will be equally simple.

# Software architecture views
### Subsystem decomposition (sub-systems and dependencies between them)


1. The Java application is launched with an input path as argument. This may be done automatically whenever new data is available.
1. The data is read and analysed. During analysis, the sample will receive relevant scores and labels to help the user determine the quality of the sample. 
1. The data is submitted to the database, likely over a simple HTTP request. For this, the data will need to be formatted (in Java), encoded in JSON.
1. The web server receives the data and stores it in the database. 
1. The user can request to see relevant samples, and compare these to historic sample data to determine the quality. All of this data is retrieved from the database and should be displayed clearly and interactively.

### Hardware/software mapping (mapping of sub-systems to processes and computers, communication between computers)
Stage A will be able to run on any computer, although it will require access to the server in Stage B. There are no strict requirements beyond supporting Java.

Stage B is a web server with a database. These will likely have to run on a permanent server solution to ensure access to the reports and to allow for uploading of new sample data at any time. This server will also require Node.js and a MySQL database.
Stage A and Stage B will have to communicate to store data in the database. As this is done through simple HTTP requests, it should be no problem for them to be on entirely different networks. However, if they are not on a local network, encryption and authentication should be used to ensure the data is not intercepted or manipulated by malicious actors.

 

### Persistent data management (file/ database, database design)
To store the historic sample data, a database will be required. We have opted for a MySQL database, as this is a simple traditional relational database with good support for different platforms. The database will have the sample name, when the sample got added, sample data and quality. 


### Concurrency (processes, shared resources, communication between processes, deadlocks prevention)
Our application uses multi-threading to accelerate the data analysis step. The main bottleneck in the application will be the I/O speed of the storage medium used to read in the data.


# Glossary
- #### MultiQC
	Quality control application currently in use to determine the sample quality.

- #### HTML
	Hypertext Markup Language is the standard markup language for creating web pages and web applications on wikipedia. HTML. Retrieved April 30, 2018 from https://en.wikipedia.org/wiki/HTML 

- #### I/O
	Input/output



