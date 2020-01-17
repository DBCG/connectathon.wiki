# **Introduction**

This Quickstart can be used to:
1. Start a FHIR server 
    * Clone and run cqf-ruler locally
    * Start a cqf-ruler docker container
    * Bring your own FHIR server
***
Alternatively, you can use the sandbox FHIR Servers provided for the Connectathon at http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/ and http://cqm-sandbox.alphora.com/cqf-ruler-r4/fhir/.  The Postman collection provided defaults to these sandbox instances.  The _refresh scripts for the Connectathon repository also default to these sandbox instances.  **Don't forget to update them if you are editing content locally and running a local FHIR Server.**
***

2. Load and Run content on FHIR Server
    * CMS130 is used as an example in this Quickstart

3. Develop content locally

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
    * https://github.com/DBCG/cqf-ruler/tree/develop

**Note:** The develop branch is currently being used for the CQF Ruler, pending a merge into master. Once that is done the reference will be switched to the master branch. Please monitor this link for updates.

The [CQF Ruler](https://github.com/DBCG/cqf-ruler/tree/develop) is packaged with an embedded Jetty server, which can be easily started using the  [ Maven Jetty plugin](https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html). The simplest example of spinning up the Jetty server can be done with the following command:

FHIR Stu3 Measures
`mvn jetty:run -am --projects cqf-ruler-dstu3`

FHIR R4 Measures
`mvn jetty:run -am --projects cqf-ruler-r4`

After running that command the CQF Ruler will be available at the default endpoint: 

FHIR Stu3 Measures
`http://localhost:8080/cqf-ruler-dstu3`

FHIR R4 Measures
`http://localhost:8080/cqf-ruler-r4`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

## **Option 2: Start a cqf-ruler docker container**

Pre-requisites:
* Docker installed 
    * https://hub.docker.com/

Run the following command in docker:

```bash
docker pull contentgroup/cqf-ruler:develop
docker run -p 8080:8080 contentgroup/cqf-ruler:develop
```

**Note:** The container for the develop branch of the CQF Ruler is currently being used, pending a merge into master.  Once that is done the reference above will be switched to the master container.  Please monitor this page for updates.

After running that command a CQF Ruler container will be available at the default endpoint:

FHIR Stu3 Measures
`http://localhost:8080/cqf-ruler-dstu3`

FHIR R4 Measures
`http://localhost:8080/cqf-ruler-r4`

## **Option 3: Bring your own FHIR server**

FHIR server must implement $evaluate-measure operation (https://www.hl7.org/fhir/measure-operation-evaluate-measure.html)

# Load and Execute Content

These steps can be performed for any Measure. We'll be using the exm130 measure as an example.  Don't forget to set the Body Content-Type to "JSON (application/json)" when doing a PUT or a POST.  You'll get an error like the following if you have the wrong Content-Type:

`Incorrect Content-Type header value of "text/plain" was provided in the request. A FHIR Content-Type is required for "EXTENDED_OPERATION_SERVER" operation.`

**Note:** Instead of loading the content separately, as described below, you can access a premade Postman collection by clicking here:
[![Run in Postman](https://run.pstmn.io/button.svg)](https://www.getpostman.com/collections/0bf8f50f99a6240c7883).

As of the time of the posting of the Postman collection, the following Measures return expected results.  The remaining entries are provided for convenience.  As the Postman collection may get out of sync with the repository, please check with the track lead for the current status.

Returning expected results from Postman collection:
* DSTU3
    * EXM104
    * EXM105
    * EXM108
    * EXM124
    * EXM125
    * EXM130
    * EXM161
    * EXM165
    * EXM349
* R4
    * EXM104
    * EXM124
    * EXM125

## **How to load Content for CMS130 DSTU3**

Use an HTTP client to load the following Bundle into your local cqf-ruler instance:

[EXM130 Bundle](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM130_FHIR3-7.2.000/EXM130_FHIR3-7.2.000-bundle.json)

Bundle Request:
`POST: http://localhost:8080/cqf-ruler-dstu3/fhir`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

The bundle linked above includes:
* The [Measure](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/resources/measure/measure-EXM130_FHIR3-7.2.000.json) resource for the definition of the EXM130 eCQM
* The [Primary Library](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/resources/library/library-EXM130_FHIR3-7.2.000.json) resource for the population criteria of the EXM130 eCQM
* Dependent libraries referenced by the Primary Library necessary to evaluate the population criteria
* ValueSet resources referenced by the primary library or any dependent libraries necessary to evaluate the population criteria
* Test Cases in the form of MeasureReport and example patient data resources

To view the loaded resources, use an HTTP client to issue the following requests:

```
GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM130-FHIR3-7.2.000
GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Library/library-EXM130-FHIR3-7.2.000
GET: http://localhost:8080/cqf-ruler-dstu3/fhir/ValueSet
GET: http://localhost:8080/cqf-ruler-dstu3/fhir/MeasureReport
```

## **Ensuring Terminology Content is consistent for CMS130 DSTU3**

The CQF Ruler uses the build-in terminology server in the HAPI FHIR reference implementation to support terminology evaluation used by the measure reporting. To ensure this terminology server has the information it needs for code systems referenced by the value sets used, the CQF Ruler has an updateCodeSystems operation.

Use an HTTP client (such as Postman) to execute the updateCodeSystems operation to update the Code Systems in your local cqf-ruler instance:

`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/$updateCodeSystems`

## **How to Evaluate CMS130 DSTU3**

Once all the content has been loaded (Measure, Libraries and test Bundles), run the following requests from an HTTP client:

* Patient "out" test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM130-FHIR3-7.2.000/$evaluate-measure?patient=denom-EXM130-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

The expected result is:

[measurereport-EXM130-FHIR3-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/denom-EXM130-FHIR3/measurereport-EXM130-FHIR3-7.2.000-denom.json)

Initial Population: true (count: 1)

Numerator: false (count 0)

Denominator: true (count 1)

Denominator Exclusion: false (count 0)

* Patient "in" test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM130-FHIR3-7.2.000/$evaluate-measure?patient=numer-EXM130-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

The expected result is:

[measurereport-EXM130-FHIR3-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/numer-EXM130-FHIR3/measurereport-EXM130-FHIR3-7.2.000-numer.json)

Initial Population: true (count: 1)

Numerator: true (count 1)

Denominator: true (count 1)

Denominator Exclusion: false (count 0)

## **How to Evaluate Other Measures**

Follow the same steps above to load content for other measures and evaluate.  To evaluate for other measures, just replace the measure number with the measure you would like to run and the id of the test patient for the test case.

    ***Denominator and Numerator Test Cases are included in the Bundle,
     they are listed below for convenience***

## **The full list of options are:**

### **FHIR DSTU3**

### 104

* Bundle (includes all individual bundles): [EXM104-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM104_FHIR3-8.1.000/EXM104_FHIR3-8.1.000-bundle.json)

* Denominator Test Case: [denom-EXM104-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM104_FHIR3-8.1.000/denom-EXM104-FHIR3/Patient/denom-EXM104-FHIR3.json)

* Numerator Test Case: [numer-EXM104-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM104_FHIR3-8.1.000/numer-EXM104-FHIR3/Patient/numer-EXM104-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM104-FHIR3-8.1.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM104_FHIR3-8.1.000/denom-EXM104-FHIR3/measurereport-EXM104-FHIR3-8.1.000-denom.json)

* Expected Numerator Results: [measurereport-EXM104-FHIR3-8.1.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM104_FHIR3-8.1.000/numer-EXM104-FHIR3/measurereport-EXM104-FHIR3-8.1.000-numer.json)

### 105

* Bundle (includes all individual bundles): [EXM105-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM105_FHIR3-8.0.000/EXM105_FHIR3-8.0.000-bundle.json)

* Denominator Test Case: [denom-EXM105-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM105_FHIR3-8.0.000/denom-EXM105-FHIR3/Patient/denom-EXM105-FHIR3.json)

* Numerator Test Case: [numer-EXM105-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM105_FHIR3-8.0.000/numer-EXM105-FHIR3/Patient/numer-EXM105-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM105-FHIR3-8.0.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM105_FHIR3-8.0.000/denom-EXM105-FHIR3/measurereport-EXM105-FHIR3-8.0.000-denom.json)

* Expected Numerator Results: [measurereport-EXM105-FHIR3-8.0.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM105_FHIR3-8.0.000/numer-EXM105-FHIR3/measurereport-EXM105-FHIR3-8.0.000-numer.json)

### 108

* Bundle (includes all individual bundles): [EXM108-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM108_FHIR3-7.4.000/EXM108_FHIR3-7.4.000-bundle.json)

* Denominator Test Case: [denom-EXM108-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM108_FHIR3-7.4.000/denom-EXM108-FHIR3/Patient/denom-EXM108-FHIR3.json)

* Numerator Test Case: [numer-EXM108-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM108_FHIR3-7.4.000/numer-EXM108-FHIR3/Patient/numer-EXM108-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM108-FHIR3-7.4.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM108_FHIR3-7.4.000/denom-EXM108-FHIR3/measurereport-EXM108-FHIR3-7.4.000-denom.json)

* Expected Numerator Results: [measurereport-EXM108-FHIR3-7.4.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM108_FHIR3-7.4.000/numer-EXM108-FHIR3/measurereport-EXM108-FHIR3-7.4.000-numer.json)

### 124

* Bundle (includes all individual bundles): [EXM124-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM124_FHIR3-7.2.000/EXM124_FHIR3-7.2.000-bundle.json)

* Denominator Test Case: [denom-EXM124-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM124_FHIR3-7.2.000/denom-EXM124-FHIR3/Patient/denom-EXM124-FHIR3.json)

* Numerator Test Case: [numer-EXM124-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM124_FHIR3-7.2.000/numer-EXM124-FHIR3/Patient/numer-EXM124-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM124-FHIR3-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM124_FHIR3-7.2.000/denom-EXM124-FHIR3/measurereport-EXM124-FHIR3-7.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM124-FHIR3-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM124_FHIR3-7.2.000/numer-EXM124-FHIR3/measurereport-EXM124-FHIR3-7.2.000-numer.json)

### 125

* Bundle (includes all individual bundles): [EXM125-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM125_FHIR3-7.2.000/EXM125_FHIR3-7.2.000-bundle.json)

* Denominator Test Case: [denom-EXM125-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM125_FHIR3-7.2.000/denom-EXM125-FHIR3/Patient/denom-EXM125-FHIR3.json)

* Numerator Test Case: [numer-EXM125-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM125_FHIR3-7.2.000/numer-EXM125-FHIR3/Patient/numer-EXM125-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM125-FHIR3-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM125_FHIR3-7.2.000/denom-EXM125-FHIR3/measurereport-EXM125-FHIR3-7.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM125-FHIR3-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM125_FHIR3-7.2.000/numer-EXM125-FHIR3/measurereport-EXM125-FHIR3-7.2.000-numer.json)

### 130

* Bundle (includes all individual bundles): [EXM130-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM130_FHIR3-7.2.000/EXM130_FHIR3-7.2.000-bundle.json)

* Denominator Test Case: [denom-EXM130-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/denom-EXM130-FHIR3/Patient/denom-EXM130-FHIR3.json)

* Numerator Test Case: [numer-EXM130-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/numer-EXM130-FHIR3/Patient/numer-EXM130-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM130-FHIR3-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/denom-EXM130-FHIR3/measurereport-EXM130-FHIR3-7.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM130-FHIR3-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM130_FHIR3-7.2.000/numer-EXM130-FHIR3/measurereport-EXM130-FHIR3-7.2.000-numer.json)

### 161

* Bundle (includes all individual bundles): [EXM161-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM161_FHIR3-8.0.0/EXM161_FHIR3-8.0.0-bundle.json)

* Denominator Test Case: [denom-EXM161-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM161_FHIR3-8.0.0/denom-EXM161-FHIR3/Patient/denom-EXM161-FHIR3.json)

* Numerator Test Case: [numer-EXM161-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM161_FHIR3-8.0.0/numer-EXM161-FHIR3/Patient/numer-EXM161-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM161-FHIR3-8.0.0-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM161_FHIR3-8.0.0/denom-EXM161-FHIR3/measurereport-EXM161-FHIR3-8.0.0-denom.json)

* Expected Numerator Results: [measurereport-EXM161-FHIR3-8.0.0-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM161_FHIR3-8.0.0/numer-EXM161-FHIR3/measurereport-EXM161-FHIR3-8.0.0-numer.json)

### 165

* Bundle (includes all individual bundles): [EXM165-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM165_FHIR3-8.5.000/EXM165_FHIR3-8.5.000-bundle.jsonn)

* Denominator Test Case: [denom-EXM165-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM165_FHIR3-8.5.000/denom-EXM165-FHIR3/Patient/denom-EXM165-FHIR3.json)

* Numerator Test Case: [numer-EXM165-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM165_FHIR3-8.5.000/numer-EXM165-FHIR3/Patient/numer-EXM165-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM165-FHIR3-8.5.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM165_FHIR3-8.5.000/denom-EXM165-FHIR3/measurereport-EXM165-FHIR3-8.5.000-denom.json)

* Expected Numerator Results: [measurereport-EXM165-FHIR3-8.5.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM165_FHIR3-8.5.000/numer-EXM165-FHIR3/measurereport-EXM165-FHIR3-8.5.000-numer.json)

### 349

* Bundle (includes all individual bundles): [EXM349-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM349_FHIR3-2.9.000/EXM349_FHIR3-2.9.000-bundle.json)

* Denominator Test Case: [denom-EXM349-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM349_FHIR3-2.9.000/denom-EXM349-FHIR3/Patient/denom-EXM349-FHIR3.json)

* Numerator Test Case: [numer-EXM349-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM349_FHIR3-2.9.000/numer-EXM349-FHIR3/Patient/numer-EXM349-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM349-FHIR3-2.9.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM349_FHIR3-2.9.000/denom-EXM349-FHIR3/measurereport-EXM349-FHIR3-2.9.000-denom.json)

* Expected Numerator Results: [measurereport-EXM349-FHIR3-2.9.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM349_FHIR3-2.9.000/numer-EXM349-FHIR3/measurereport-EXM349-FHIR3-2.9.000-numer.json)

***

The following are currently under construction. The CQL file may contain details.  Results may vary.

### 117

* Bundle (includes all individual bundles): [EXM117-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM117_FHIR3-1.0.1/EXM117_FHIR3-1.0.1-bundle.json)

* Denominator Test Case: [denom-EXM117-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM117_FHIR3-1.0.1/denom-EXM117-FHIR3/Patient/denom-EXM117-FHIR3.json)

* Numerator Test Case: [numer-EXM117-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM117_FHIR3-1.0.1/numer-EXM117-FHIR3/Patient/numer-EXM117-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM117-FHIR3-1.0.1-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM117_FHIR3-1.0.1/denom-EXM117-FHIR3/measurereport-EXM117-FHIR3-1.0.1-denom.json)

* Expected Numerator Results: [measurereport-EXM117-FHIR3-1.0.1-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM117_FHIR3-1.0.1/numer-EXM117-FHIR3/measurereport-EXM117-FHIR3-1.0.1-numer.json)

### 506

* Bundle (includes all individual bundles): [EXM506-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/bundles/EXM506_FHIR3-2.0.000/EXM506_FHIR3-2.0.000-bundle.json)

* Denominator Test Case: [denom-EXM506-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM506_FHIR3-2.0.000/denom-EXM506-FHIR3/Patient/denom-EXM506-FHIR3.json)

* Numerator Test Case: [numer-EXM506-FHIR3](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM506_FHIR3-2.0.000/numer-EXM506-FHIR3/Patient/numer-EXM506-FHIR3.json)

* Expected Denominator Results: [measurereport-EXM506-FHIR3-2.0.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM506_FHIR3-2.0.000/denom-EXM506-FHIR3/measurereport-EXM506-FHIR3-2.0.000-denom.json)

* Expected Numerator Results: [measurereport-EXM506-FHIR3-2.0.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir3/tests/EXM506_FHIR3-2.0.000/numer-EXM506-FHIR3/measurereport-EXM506-FHIR3-2.0.000-numer.json)

***
**In addition to replacing the measure number, you also need to specify different patients when running the tests:**

104

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM104-FHIR3-8.1.000/$evaluate-measure?patient=denom-EXM104-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM104-FHIR3-8.1.000/$evaluate-measure?patient=numer-EXM104-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

105

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM105-FHIR3-8.0.000/$evaluate-measure?patient=denom-EXM105-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM105-FHIR3-8.0.000/$evaluate-measure?patient=numer-EXM105-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

108

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM108-FHIR3-7.4.000/$evaluate-measure?patient=denom-EXM108-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM108-FHIR3-7.4.000/$evaluate-measure?patient=numer-EXM108-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

124

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM124-FHIR3-7.2.000/$evaluate-measure?patient=denom-EXM124-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM124-FHIR3-7.2.000/$evaluate-measure?patient=numer-EXM124-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

125

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM125-FHIR3-7.2.000/$evaluate-measure?patient=denom-EXM125-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM125-FHIR3-7.2.000/$evaluate-measure?patient=numer-EXM125-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

130

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM130-FHIR3-7.2.000/$evaluate-measure?patient=denom-EXM130-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM130-FHIR3-7.2.000/$evaluate-measure?patient=numer-EXM130-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

161

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM161-FHIR3-8.0.0/$evaluate-measure?patient=denom-EXM161-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM161-FHIR3-8.0.0/$evaluate-measure?patient=numer-EXM161-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

165

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM165-FHIR3-8.5.000/$evaluate-measure?patient=denom-EXM165-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM165-FHIR3-8.5.000/$evaluate-measure?patient=numer-EXM165-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

349

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM349-FHIR3-2.9.000/$evaluate-measure?patient=denom-EXM349-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-EXM349-FHIR3-2.9.000/$evaluate-measure?patient=numer-EXM349-FHIR3&periodStart=2019-01-01&periodEnd=2019-12-31`


### **FHIR R4**

### 104

* Bundle (includes all individual bundles): [EXM104-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM104_FHIR4-8.1.000/EXM104_FHIR4-8.1.000-bundle.json)

* Denominator Test Case: [denom-EXM104-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM104_FHIR4-8.1.000/denom-EXM104-FHIR4/Patient/denom-EXM104-FHIR4.json)

* Numerator Test Case: [numer-EXM104-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM104_FHIR4-8.1.000/numer-EXM104-FHIR4/Patient/numer-EXM104-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM104-FHIR4-8.1.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM104_FHIR4-8.1.000/denom-EXM104-FHIR4/measurereport-EXM104-FHIR4-8.1.000-denom.json)

* Expected Numerator Results: [measurereport-EXM104-FHIR4-8.1.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM104_FHIR4-8.1.000/numer-EXM104-FHIR4/measurereport-EXM104-FHIR4-8.1.000-numer.json)

### 124

* Bundle (includes all individual bundles): [EXM124-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM124_FHIR4-8.2.000/EXM124_FHIR4-8.2.000-bundle.json)

* Denominator Test Case: [denom-EXM124-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM124_FHIR4-8.2.000/denom-EXM124-FHIR4/Patient/denom-EXM124-FHIR4.json)

* Numerator Test Case: [numer-EXM124-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM124_FHIR4-8.2.000/numer-EXM124-FHIR4/Patient/numer-EXM124-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM124-FHIR4-8.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM124_FHIR4-8.2.000/denom-EXM124-FHIR4/measurereport-EXM124-FHIR4-8.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM124-FHIR4-8.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM124_FHIR4-8.2.000/numer-EXM124-FHIR4/measurereport-EXM124-FHIR4-8.2.000-numer.json)

### 125

* Bundle (includes all individual bundles): [EXM125-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM125_FHIR4-7.2.000/EXM125_FHIR4-7.2.000-bundle.json)

* Denominator Test Case: [denom-EXM125-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM125_FHIR4-7.2.000/denom-EXM125-FHIR4/Patient/denom-EXM125-FHIR4.json)

* Numerator Test Case: [numer-EXM125-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM125_FHIR4-7.2.000/numer-EXM125-FHIR4/Patient/numer-EXM125-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM125-FHIR4-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM125_FHIR4-7.2.000/denom-EXM125-FHIR4/measurereport-EXM125-FHIR4-7.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM125-FHIR4-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM125_FHIR4-7.2.000/numer-EXM125-FHIR4/measurereport-EXM125-FHIR4-7.2.000-numer.json)

***

The following are currently under construction. The CQL file may contain details.  Results may vary.

### 105

* Bundle (includes all individual bundles): [EXM105-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM105_FHIR4-8.1.000/EXM105_FHIR4-8.1.000-bundle.json)

* Denominator Test Case: [denom-EXM105-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM105_FHIR4-8.1.000/denom-EXM105-FHIR4/Patient/denom-EXM105-FHIR4.json)

* Numerator Test Case: [numer-EXM105-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM105_FHIR4-8.1.000/numer-EXM105-FHIR4/Patient/numer-EXM105-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM105-FHIR4-8.1.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM105_FHIR4-8.1.000/denom-EXM105-FHIR4/measurereport-EXM105-FHIR4-8.1.000-denom.json)

* Expected Numerator Results: [measurereport-EXM105-FHIR4-8.1.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM105_FHIR4-8.1.000/numer-EXM105-FHIR4/measurereport-EXM105-FHIR4-8.1.000-numer.json)

### 108

* Bundle (includes all individual bundles): [EXM108-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM108_FHIR4-8.2.000/EXM108_FHIR4-8.2.000-bundle.json)

* Denominator Test Case: [denom-EXM108-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM108_FHIR4-8.2.000/denom-EXM108-FHIR4/Patient/denom-EXM108-FHIR4.json)

* Numerator Test Case: [numer-EXM108-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM108_FHIR4-8.2.000/numer-EXM108-FHIR4/Patient/numer-EXM108-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM108-FHIR4-8.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM108_FHIR4-8.2.000/denom-EXM108-FHIR4/measurereport-EXM108-FHIR4-8.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM108-FHIR4-8.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM108_FHIR4-8.2.000/numer-EXM108-FHIR4/measurereport-EXM108-FHIR4-8.2.000-numer.json)

### 130

* Bundle (includes all individual bundles): [EXM130-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM130_FHIR4-7.2.000/EXM130_FHIR4-7.2.000-bundle.json)

* Denominator Test Case: [denom-EXM130-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM130_FHIR4-7.2.000/denom-EXM130-FHIR4/Patient/denom-EXM130-FHIR4.json)

* Numerator Test Case: [numer-EXM130-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM130_FHIR4-7.2.000/numer-EXM130-FHIR4/Patient/numer-EXM130-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM130-FHIR4-7.2.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM130_FHIR4-7.2.000/denom-EXM130-FHIR4/measurereport-EXM130-FHIR4-7.2.000-denom.json)

* Expected Numerator Results: [measurereport-EXM130-FHIR4-7.2.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM130_FHIR4-7.2.000/numer-EXM130-FHIR4/measurereport-EXM130-FHIR4-7.2.000-numer.json)

### 165

* Bundle (includes all individual bundles): [EXM165-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/bundles/EXM165_FHIR4-8.5.000/EXM165_FHIR4-8.5.000-bundle.jsonn)

* Denominator Test Case: [denom-EXM165-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM165_FHIR4-8.5.000/denom-EXM165-FHIR4/Patient/denom-EXM165-FHIR4.json)

* Numerator Test Case: [numer-EXM165-FHIR4](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM165_FHIR4-8.5.000/numer-EXM165-FHIR4/Patient/numer-EXM165-FHIR4.json)

* Expected Denominator Results: [measurereport-EXM165-FHIR4-8.5.000-denom.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM165_FHIR4-8.5.000/denom-EXM165-FHIR4/measurereport-EXM165-FHIR4-8.5.000-denom.json)

* Expected Numerator Results: [measurereport-EXM165-FHIR4-8.5.000-numer.json](https://raw.githubusercontent.com/DBCG/connectathon/master/fhir4/tests/EXM165_FHIR4-8.5.000/numer-EXM165-FHIR4/measurereport-EXM165-FHIR4-8.5.000-numer.json)


***
**In addition to replacing the measure number, you also need to specify different patients when running the tests:**

104

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM104-FHIR4-8.1.000/$evaluate-measure?patient=denom-EXM104-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM104-FHIR4-8.1.000/$evaluate-measure?patient=numer-EXM104-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

105

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM105-FHIR4-8.2.000/$evaluate-measure?patient=denom-EXM105-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM105-FHIR4-8.2.000/$evaluate-measure?patient=numer-EXM105-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

108

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM108-FHIR4-8.2.000/$evaluate-measure?patient=denom-EXM108-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM108-FHIR4-8.2.000/$evaluate-measure?patient=numer-EXM108-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

124

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM124-FHIR4-8.2.000/$evaluate-measure?patient=denom-EXM124-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM124-FHIR4-8.2.000/$evaluate-measure?patient=numer-EXM124-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

125

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM125-FHIR4-7.2.000/$evaluate-measure?patient=denom-EXM125-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM125-FHIR4-7.2.000/$evaluate-measure?patient=numer-EXM125-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

130

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM130-FHIR4-7.2.000/$evaluate-measure?patient=denom-EXM130-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM130-FHIR4-7.2.000/$evaluate-measure?patient=numer-EXM130-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

165

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM165-FHIR4-8.5.000/$evaluate-measure?patient=denom-EXM165-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler-r4/fhir/Measure/measure-EXM165-FHIR4-8.5.000/$evaluate-measure?patient=numer-EXM165-FHIR4&periodStart=2019-01-01&periodEnd=2019-12-31`

# Develop Content Locally
1. Clone the Connectathon repository: `https://github.com/DBCG/connectathon`.

2. Navigate to the desired FHIR version.

3. Edit content in the `cql` directory (or any of the other content, except Library resources.  Those are maintained by the tooling).

4. Once your edits are complete:
    * Navigate to the root of the desired FHIR version.
    * If you haven't already, run `_updateRefresh` to get the refresh tooling.
    * Run `_refresh` to update the local content with your changes
    * The results will be posted to the configured FHIR Server (the Connectathon sandbox, by default).
        * Alternatively, you can navigate to the `bundles` directory and manually employ the associated files.




