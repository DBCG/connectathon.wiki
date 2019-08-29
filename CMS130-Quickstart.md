# ****Connectathon Quickstart****

## **How to run the cqf-ruler:**

The CQF Ruler is packaged with an embedded Jetty server, which can be easily started using the  [ Maven Jetty plugin](https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html). The simplest example of spinning up the Jetty server can be done with the following command:

`mvn jetty:run`

After running that command the CQF Ruler will be available at the default endpoint: 

`http://localhost:8080/cqf-ruler`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

## **How to load Measure Content for CMS130:**

Use an HTTP client to load the following Measure resource into your local cqf-ruler instance:

[measure-exm130-FHIR.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/measure/measure-exm130-FHIR.json)

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to post Library Content for CMS130:**

Use an HTTP client to load the following Bundle and Library resource into your local cqf-ruler instance:

[Bundle with common libraries](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/common-library-bundle.json)

Bundle Request:
`POST: http://localhost:8080/cqf-ruler/baseDstu3`

[library-exm130-FHIR3.json](https://raw.githubusercontent.com/DBCG/connectathon/master/resources/fhir3/library/library-exm130-FHIR3.json)

Library Request:
`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/library-exm130-FHIR3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to post Patient Data for CMS130:**

Use an HTTP client to load the following Bundles into your local cqf-ruler instance:

[CMS130 STU3 Test - In.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/fhir3/EXM130/CMS130%20STU3%20Test%20-%20(%2B)N%20(%2B)D.json)

[CMS130 STU3 Test - Out.json](https://raw.githubusercontent.com/DBCG/connectathon/master/tests/fhir3/EXM130/CMS130%20STU3%20Test%20-%20(-)N%20(%2B)D.json)

Bundle Request:
`Post: http://localhost:8080/cqf-ruler/baseDstu3`

For more information on how to load resources into the cqf-ruler, refer to the following [wiki page](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading)

## **How to Evaluate CMS130:**

Once all the content has been loaded (Measure, Libraries and test Bundles), run the following requests from an HTTP client:

Patient in test (included in measure numerator):
`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=a7720bd3-49ab-4b22-aa05-1ed0f8a16d29-1&periodStart=2019-01-01&periodEnd=2019-12-31`

Patient out test (not included in measure numerator):
`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=18019e78-0582-464d-8584-335dc7ba4f95-1&periodStart=2019-01-01&periodEnd=2019-12-31`