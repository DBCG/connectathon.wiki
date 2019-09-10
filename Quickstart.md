# **Introduction**

This Quickstart can be used to:
1. Start a FHIR server 
    * Clone and run cqf-ruler locally
    * Start a cqf-ruler docker container
    * Bring your own FHIR server
2. Load and Run content on FHIR Server
    * CMS130 is used as an example in this Quickstart

**Note:** Requests can be submitted via any tool or client that allows you to interact with an HTTP API. One popular client is Postman, available at https://www.getpostman.com/. 

# Start a FHIR Server

## **Option 1: Clone and run cqf-ruler locally**

Pre-requisites:
* Java JDK installed 
    * https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html
* Apache Maven installed 
    * https://maven.apache.org/install.html
* Maven Jetty plugin installed 
    * https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html
* Clone CQF Ruler 
    * https://github.com/DBCG/cqf-ruler

The [CQF Ruler](https://github.com/DBCG/cqf-ruler) is packaged with an embedded Jetty server, which can be easily started using the  [ Maven Jetty plugin](https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html). The simplest example of spinning up the Jetty server can be done with the following command:

`mvn jetty:run`

After running that command the CQF Ruler will be available at the default endpoint: 

`http://localhost:8080/cqf-ruler`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

## **Option 2: Start a cqf-ruler docker container**

Pre-requisites:
* Docker installed 
    * https://hub.docker.com/

Run the following command in docker:

`docker run -p 8080:8080 contentgroup/cqf-ruler`

After running that command a CQF Ruler container will be available at the default endpoint:

`http://localhost:8080/cqf-ruler`

## **Option 3: Bring your own FHIR server**

FHIR server must implement $evaluate-measure operation (https://www.hl7.org/fhir/measure-operation-evaluate-measure.html)

# Load and Execute Content

These steps can be performed for any Measure. We'll be using the exm130 measure as an example.

## **How to load Library Content for CMS130**

Use an HTTP client to load the following Bundle and Library resource into your local cqf-ruler instance:

[Bundle with common libraries](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/common-library-bundle.json)

Bundle Request:
`POST: http://localhost:8080/cqf-ruler/baseDstu3`

[library-exm130-FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/library-exm130-FHIR3.json)

Library Request:
`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/library-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to load Terminology Content for CMS130**

Use an HTTP client (such as Postman) to load the following Bundle into your local cqf-ruler instance:

[valuesets-bundle-exm130-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/valuesets-bundle-exm130-FHIR.json)

`POST: http://localhost:8080/cqf-ruler/baseDstu3`

Run the following script to update the Code Systems:

[Script to update Code Systems](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/updatecodesystems.sh)

`./updatecodesystems.sh`

## **How to load Measure Content for CMS130**

Use an HTTP client (such as Postman) to load the following Measure resource into your local cqf-ruler instance:

[measure-exm130-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm130-FHIR.json)

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to load Patient Data for CMS130**

Use an HTTP client to load the following Bundle into your local cqf-ruler instance:

[cms130-STU3-both.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/fhir3/EXM130/cms130-STU3-both.json)

Bundle Request:
`Post: http://localhost:8080/cqf-ruler/baseDstu3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to Evaluate CMS130**

Once all the content has been loaded (Measure, Libraries and test Bundles), run the following requests from an HTTP client:

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=a7720bd3-49ab-4b22-aa05-1ed0f8a16d29-1&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=18019e78-0582-464d-8584-335dc7ba4f95-1&periodStart=2019-01-01&periodEnd=2019-12-31`