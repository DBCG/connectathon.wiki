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

`mvn jetty:run -am --projects cqf-ruler-dstu3`

After running that command the CQF Ruler will be available at the default endpoint: 

`http://localhost:8080/cqf-ruler-dstu3`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

## **Option 2: Start a cqf-ruler docker container**

Pre-requisites:
* Docker installed 
    * https://hub.docker.com/

Run the following command in docker:

`docker run -p 8080:8080 contentgroup/cqf-ruler`

After running that command a CQF Ruler container will be available at the default endpoint:

`http://localhost:8080/cqf-ruler-dstu3`

## **Option 3: Bring your own FHIR server**

FHIR server must implement $evaluate-measure operation (https://www.hl7.org/fhir/measure-operation-evaluate-measure.html)

# Load and Execute Content

These steps can be performed for any Measure. We'll be using the exm130 measure as an example.  Don't forget to set the Body Content-Type to "JSON (application/json)" when doing a PUT or a POST.  You'll get an error like the following if you have the wrong Content-Type:

`Incorrect Content-Type header value of "text/plain" was provided in the request. A FHIR Content-Type is required for "EXTENDED_OPERATION_SERVER" operation.`

## **How to load Library Content for CMS130**

Use an HTTP client to load the following Bundle and Library resource into your local cqf-ruler instance:

[Bundle with common libraries](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/common-library-bundle.json)

Bundle Request:
`POST: http://localhost:8080/cqf-ruler-dstu3/fhir`

[EXM130_FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/EXM130_FHIR3.json)

Library Request:
`PUT: http://localhost:8080/cqf-ruler-dstu3/fhir/Library/library-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to load Terminology Content for CMS130**

Use an HTTP client (such as Postman) to load the following Bundle into your local cqf-ruler instance:

[valuesets-bundle-exm130-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/valuesets-bundle-exm130-FHIR.json)

`POST: http://localhost:8080/cqf-ruler-dstu3/fhir`

Use an HTTP client (such as Postman) to execute the updateCodeSystems operation to update the Code Systems in your local cqf-ruler instance:

`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/$updateCodeSystems`

## **How to load Measure Content for CMS130**

Use an HTTP client (such as Postman) to load the following Measure resource into your local cqf-ruler instance:

[measure-exm130-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm130-FHIR.json)

`PUT: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to load Patient Data for CMS130**

Use an HTTP client to load the following Bundle into your local cqf-ruler instance:

[cms130-STU3-both.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/FHIR-3.0.0/EXM130_FHIR3-7.2.000/cms130-STU3-both.json)

Bundle Request:
`Post: http://localhost:8080/cqf-ruler-dstu3/fhir`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to Evaluate CMS130**

Once all the content has been loaded (Measure, Libraries and test Bundles), run the following requests from an HTTP client:

* Patient "out" test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=18019e78-0582-464d-8584-335dc7ba4f95-1&periodStart=2019-01-01&periodEnd=2019-12-31`

The expected result is:

[cms130-STU3-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM130/cms130-STU3-numer.json)

Initial Population: true (count: 1)

Numerator: false (count 0)

Denominator: true (count 1)

Denominator Exclusion: false (count 0)

* Patient "in" test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=a7720bd3-49ab-4b22-aa05-1ed0f8a16d29-1&periodStart=2019-01-01&periodEnd=2019-12-31`

The expected result is:

[cms130-STU3-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM130/cms130-STU3-denom.json)

Initial Population: true (count: 1)

Numerator: true (count 1)

Denominator: true (count 1)

Denominator Exclusion: false (count 0)

## **How to Evaluate Other Measures**

Follow the same steps above to load content for other measures and evaluate.  

You don't have to repeat the first step, "Bundle with common libraries".  For the other steps, just replace the measure number with the measure you would like to run.

The options are:

### 124

* Library: [EXM124_FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/EXM124_FHIR3.json)

* Valueset: [valuesets-bundle-exm124-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/valuesets-bundle-exm124-FHIR.json)

* Measure: [measure-exm124-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm124-FHIR.json)

* Patient Data: [cms124-STU3-both.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/FHIR-3.0.0/EXM124_FHIR3-7.2.000/cms124-STU3-both.json)

* Expected Results: [cms124-STU3-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM124/cms124-STU3-numer.json), [cms124-STU3-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM124/cms124-STU3-denom.json)

### 125

* Library: [EXM125_FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/EXM125_FHIR3.json)

* Valueset: [valuesets-bundle-exm125-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/valuesets-bundle-exm125-FHIR.json)

* Measure: [measure-exm125-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm125-FHIR.json)

* Patient Data: [cms125-STU3-both.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/FHIR-3.0.0/EXM125_FHIR3-7.2.000/cms125-STU3-both.json)

* Expected Results: [cms125-STU3-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM125/cms125-STU3-numer.json), [cms125-STU3-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM125/cms125-STU3-denom.json)

### 165

* Library: [EXM165_FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/EXM165_FHIR3.json)

* Valueset: [valuesets-bundle-exm165-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/valuesets/valuesets-bundle-exm165-FHIR.json)

* Measure: [measure-exm165-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm165-FHIR.json)

* Patient Data: [cms165-STU3-both.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/FHIR-3.0.0/EXM165_FHIR3-8.5.000/cms165-stu3-both.json)

* Expected Results: [cms165-STU3-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM165/cms165-STU3-numer.json), [cms165-STU3-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/output/mrp/fhir3/EXM165/cms165-STU3-denom.json)

In addition to replacing the measure number, you also need to specify different patients when running the tests:

124

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3/$evaluate-measure?patient=5649e34d-df03-498f-9c82-4087bb5a2a46-1&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3/$evaluate-measure?patient=98ce13ee-450b-43ca-9fbe-08b05999532b-1&periodStart=2019-01-01&periodEnd=2019-12-31`


125

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm125-FHIR3/$evaluate-measure?patient=cbb3375f-0962-4f31-8681-c7e6f29968dd-1&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm125-FHIR3/$evaluate-measure?patient=e57e9bae-ee0e-4374-9453-d185a74800ab-1&periodStart=2019-01-01&periodEnd=2019-12-31`


165

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm165-FHIR3/$evaluate-measure?patient=f4bd2b01-bf58-494b-85be-842e4961a3a5-1&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm165-FHIR3/$evaluate-measure?patient=bc4159a4-6ff2-4a5b-be3a-d9c4778642c2-1&periodStart=2019-01-01&periodEnd=2019-12-31`
