This quality evaluation walkthrough will use the following test patient:

[Patient-406](http://connectathon22.alphora.com/cqf-ruler/baseDstu3/Patient/Patient-406)

First, take a look at the Colorectal Cancer Screening measure definition as loaded in the server:

[Colorectal Cancer Screening Measure](http://connectathon22.alphora.com/cqf-ruler/baseDstu3/Measure/measure-col)

The Measure resource specifies which CQL expressions to use for the various population criteria, providing the structure for the measure:

[Initial Population](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/stu3/col-logic.cql#L92)

[Numerator](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/stu3/col-logic.cql#L102)

For the numerator, the measure is looking for evidence of a colorectal cancer screening. This is determined by looking for various types of screening procedures and tests, such as FOBT, that have a code in a value set of known FOBT observation codes:

[FOBT Value Set](http://connectathon22.alphora.com/cqf-ruler/baseDstu3/ValueSet/2.16.840.1.113883.3.464.1004.1093.41)

This value set is available from terminology servers, and can also be loaded locally for offline evaluation. The request for procedures in this value set for this patient returns results:

[Procedure in the FOBT value set](http://connectathon22.alphora.com/cqf-ruler/baseDstu3/Procedure?patient=Patient-406&code:in=2.16.840.1.113883.3.464.1004.1093.41)

As a result, the patient is in the numerator, as seen in the result of evaluating the measure:

[COL Measure Evaluation](http://connectathon22.alphora.com/cqf-ruler/baseDstu3/Measure/measure-col/$evaluate-measure?patient=Patient-406&periodStart=2017-01&periodEnd=2017-12)
