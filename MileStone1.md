# MileStone 1
## User Interface
### An User Interface has been provided for Data Ingestor web service, which acts as an entry point in the work flow. The technologies used are HTML, CSS, Javascript and JQuery. UI has a form with NEXRAD Station, Date Picker, Time (Hours), Time (minutes) and Time (Seconds) fields.
###  Response (generated URL) from the Data Ingestor will be displayed in the same page, just below the submit button.

## Service: Data Ingestor
### Service one
###    

## Registry
### This Service logs the user request and response from all the microservices. The microservices post the logs ###to registry which saves it in a database. Registry also exposes API's to get the logs from the database. 
###Technologies uses: MySql, Java, REST
###    

## Storm Detector
### Service two
###    

## Storm Clustering
### Service three
###

## Forecast Decision
### service four
### Decides whether to run forecast based on the input data received from Storm Clustering
###Technology: Flask
###

## Forecast 
### last service
###Runs forecast and creates dummy KML file
### Technology: Flask
