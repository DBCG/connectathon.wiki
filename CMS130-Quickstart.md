# ****Connectathon Quickstart****

## **How to run the cqf-ruler:**

The CQF Ruler is packaged with an embedded Jetty server, which can be easily started using the  [ Maven Jetty plugin](https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html). The simplest example of spinning up the Jetty server can be done with the following command:

`mvn jetty:run`

After running that command the CQF Ruler will be available at the default endpoint: 

`http://localhost:8080/cqf-ruler`

You can change the port with the jetty.http.port property:

`mvn -Djetty.http.port=8081 jetty:run`

It is possible to customize the endpoint using the protocolAndHost maven property:

`mvn -DprotocolAndHost=http://measure.eval.kanvix.com jetty:run`


## **Additonal Content you will need:**

You will need to make sure that you have the following content loaded. 

[SupplementalDataElements_FHIR3-1.0.0.cql](https://github.com/DBCG/connectathon/blob/master/cql/fhir3/SupplementalDataElements_FHIR3-1.0.0.cql)

[MATGlobalCommonFunctions_FHIR3-2.0.000.cql](https://github.com/DBCG/connectathon/blob/master/cql/fhir3/MATGlobalCommonFunctions_FHIR3-2.0.000.cql)

[Hospice_FHIR3-1.0.000.cql](https://github.com/DBCG/connectathon/blob/master/cql/fhir3/Hospice_FHIR3-1.0.000.cql)

[FHIRHelpers-3.0.0.cql](https://github.com/DBCG/connectathon/blob/master/cql/fhir3/FHIRHelpers-3.0.0.cql)

[AdultOutpatientEncounters_FHIR3-1.1.000.cql](https://github.com/DBCG/connectathon/blob/master/cql/fhir3/AdultOutpatientEncounters_FHIR3-1.1.000.cql)

[library-fhir-helpers.json](https://github.com/DBCG/connectathon/blob/master/resources/fhir3/library/library-fhir-helpers.json)

If the content is already set up in Library you will only need to load the content by using the following URL request: 

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/id`

If the content is not in a JSON file you will need to do the following: 

1. Take the RAW file and encode it.
2. Copy and past the encoded copy into a JSON file as such 

'{
 	"resourceType": "Library",
	"id": "library-NAME",
 	"name": "NAME HERE",
	"version": "X.X.X", 
 	"content": [
		{
 			"contentType":"text/cql",
			"data": "ENCODED DATA HERE"
		}	
	]
}'

3. Place in API and run the following Request URL: 

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/id`

## **How to post Measure Content for CMS130:**

You first will need to get the measures JSON file:

[measure-exm130-FHIR.json](https://github.com/DBCG/connectathon/blob/master/resources/fhir3/measure/measure-exm130-FHIR.json)

Once you have that, copy and paste it into your API then run the following request URl,

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3`



## **How to post Library Content for CMS130:**

You will first need the library JSON file: 

[library-exm130-FHIR3.json](https://github.com/DBCG/connectathon/blob/master/resources/fhir3/library/library-exm130-FHIR3.json)

After you copy this JSON file over to your API, you will need to run the following URL Request: 

`PUT: http://localhost:8080/cqf-ruler/baseDstu3/Library/library-exm130-FHIR3`

## **How to post Patient Data for CMS130:**

To Post the Patients data you will need the JSON files for the Bundle:

[CMS130 STU3 Test - In.json](https://github.com/DBCG/connectathon/blob/master/tests/fhir3/EXM130/CMS130%20STU3%20Test%20-%20In.json)

[CMS130 STU3 Test - Out.json](https://github.com/DBCG/connectathon/blob/master/tests/fhir3/EXM130/CMS130%20STU3%20Test%20-%20Out.json)

Once you have that, copy it over to your API, then run the following Request URL: 

`Post: http://localhost:8080/cqf-ruler/baseDstu3`



## **How to Evaluate CMS130:**

Once you have the all 3 Contents loaded (Measure, Bundle and Library) you will need to evaluate the measure. To do that you will need to run the following URL request in your API: 

`GET: http://localhost:8080/cqf-ruler/baseDstu3/Measure/measure-exm130-FHIR3/$evaluate-measure?patient=Patient&periodStart=2018-01-01&periodEnd=2018-12-31`
