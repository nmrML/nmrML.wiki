This describes the process of releasing a new version of nmrML

[Will be converted into UML Graphics scheme soon]

1. Check the technical correctness of XSD, CV, and mapping file:
xsd and xml syntax is checked by an xml validator. The CV is validated via Protege on correct syntax and by the OntoCheck plugin for metadata completeness and label-nonredundance.
 
2. Validate the example files
xml instances are validated against the nmrML.xsd via Oxygens xerces validator, ensuring syntactic and also (limited) semantic compliance and schema adherence.
(The next (upcoming) validation shell is the semantic validation via mapping rules by the nmrML semantic validator tool to be developed)

3. Autogenerate HTML documentation for XSD, CV, and mapping files...

4. Update repositories with new file versions

5. In the CV delete obsoleted classes and upload the new nmrCV version to the Bioportal ontology library for public access, e.g. by ISA Tools.

6. after the release, announce at the following channels:
  - nmrml mailing list (Please subscribe at https://groups.google.com/forum/?hl=en#!forum/nmrml )
  - metabolomics news
  - ISA twitter

REMARKS:  http://nmrml.org/schema/nmrML.xsd -> make copying that from git to web pages part of the release-process Makefile (SN is adding an issue there) http://nmrml.org/cv/v1.0.0.rc1/nmrCV.owl 

