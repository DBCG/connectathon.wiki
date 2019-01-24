This quality evaluation walkthrough will use the following test patient:

[Patient-1153](http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Patient/Patient-1153)

First, take a look at the Breast Cancer Screening measure definition as loaded in the server:

[Breast Cancer Screening Measure](http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Measure/measure-bcs)

The Measure resource specifies the CQL expressions to use for the various population criteria, providing the structure for the measure:

[Initial Population](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/bcs-logic.cql#L100)

[Numerator](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/bcs-logic.cql#L256)

For the numerator, the measure is looking for the presence of a mammography procedure. This is determined by looking for procedures that have a code in a value set of known mammography procedure codes:

[Mammography Valueset](https://http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/ValueSet/2.16.840.1.113883.3.464.1004.1168)

This value set is available from terminology servers, and can also be loaded locally for offline evaluation. The request for procedures in this value set for this patient returns no results:

[Procedure in the mammography value set](http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Procedure?patient=Patient-1153&code:in=2.16.840.1.113883.3.464.1004.1168)

As a result, the patient is in the numerator, as seen in the result of evaluating the measure:

[BCS Measure Evaluation](http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Measure/measure-bcs/$evaluate-measure?patient=Patient-1153&periodStart=2017-01&periodEnd=2017-12)

To evaluate the measure for the entire population available on the server, omit the patient parameter:

[BCS Measure Evaluation - Population](http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Measure/measure-bcs/$evaluate-measure?periodStart=2017-01&periodEnd=2017-12)

