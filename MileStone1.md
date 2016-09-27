# MileStone 1
## User Interface
### An User Interface has been provided for Data Ingestor web service, which acts as an entry point in the work flow. The technologies used are HTML, CSS, Javascript and JQuery. UI has a form with NEXRAD Station, Date Picker, Time (Hours), Time (minutes) and Time (Seconds) fields.
###  Response (generated URL) from the Data Ingestor will be displayed in the same page, just below the submit button.

## Service: Data Ingestor
### This takes parameters from UI and sends back a URL. Technologies used: JAVA, JAX-RS


## Service: Registry
### This Service logs the user request and response from all the microservices. The microservices post the logs ###to registry which saves it in a database. Registry also exposes API's to get the logs from the database. Technologies uses: MySql, Java, REST
 

## Service: Storm Detector
### This service detects 3D storm characterized by the reflectivity over a given threshold. But for Milestone1, we are returning dummy data. Technologies used: JAVA, JAX-RS

## Service: Storm Clustering
### This service groups the storm events detected into spatial clusters usingDensity based clustering algorithm. But for Milestone1, we are returning dummy clusters. Technologies used: JAVA, JAX-RS

## Service: Forecast Decision
### Decides whether to run forecast based on the input data received from Storm Clustering. Technologies used: Python, Flask

## Service: Forecast 
### Runs forecast and creates dummy KML file. Technologies used: Python, Flask

