Welcome to the Lung-CCG wiki!

This project is aimed at aligning the Lung Cancer Diagnosis Computable Care Guideline (CCG) with minimal Common Oconology Data Elements (mCODE). 

This project makes use of [IHE Structured Data Capture](https://wiki.ihe.net/index.php/Structured_Data_Capture), Computable Care Guidelines, mCODE, and standard terminology to create a set of reusable [FHIR PlanDefinitions](https://www.hl7.org/fhir/plandefinition.html) and [ActivityDefinitions](https://www.hl7.org/fhir/activitydefinition.html) to provide decision support on next best steps. Each step is driven by a form of some kind (in this case IHE Structured Data Capture) parsed into [FHIR Observations](https://www.hl7.org/fhir/observation.html) that are used to trigger steps within the CCG. mCODE and necessary standard terminology are used to define what data is required to move to the next step in the Care Guideline defined by the PlandDefinitions. 

Goals of this work include:
* Use of mCODE as a minimum data set for the Lung Cancer Diagnosis CCG and possibly other future Cancer related CCGs
* Internationalization of mCODE and possible alignment with the [International Patient Summary (IPS) ](https://build.fhir.org/ig/HL7/fhir-ips/)
* Use of FHIR Shorthand (FSH) for creation of PlanDefinition and Activity Definition Instances 

Information on the Lung CCG can be found here: [Lung CCG Simplifier Site](https://simplifier.net/lungcancerdiagnosiscomputablecareguideline)

[Lung CCG Implementation Guide ](https://simplifier.net/guide/lungcancerdiagnosiscomputablecareguidline/introduction)

For Details on the Gemini Project Computable Care Guidelines please see the following links: 
* [CCG Explainer Video](https://vimeo.com/356829962) 
* [FHIR Clinical Guidelines](http://hl7.org/fhir/uv/cpg/2019Sep/)
* [IHE Computable Care Guidelines](https://wiki.ihe.net/index.php/Computable_Care_Guidelines)

CCGs is a Gemini Project. For more information see: [Project Gemini (HL7 & IHE Collaboration) ](https://confluence.hl7.org/display/GP/Project+Gemini)

Details on mCODE and CodeX can be found below: 
* [mCODE Implementation Guide](http://hl7.org/fhir/us/mcode/)
* [Common oncology data elements eXtensions](https://confluence.hl7.org/display/COD/CodeX+home)

Other helpful links: 
* [FHIR Shorthand](https://confluence.hl7.org/display/FHIRI/FHIR+Shorthand)
* [Ontario Health (Cancer Care Ontario) Lung Disease Pathway Map](https://www.cancercareontario.ca/en/pathway-maps/lung-cancer)
* [Lung Diagnosis Pathway used in this sample](https://www.cancercareontario.ca/sites/ccocancercare/files/assets/LungCancerDiagnosisPathwayMap.pdf)
* [American College of Radiologists Lung RADS](https://www.acr.org/Clinical-Resources/Reporting-and-Data-Systems/Lung-Rads)