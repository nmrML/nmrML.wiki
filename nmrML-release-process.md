This describes the process of releasing a new version of nmrML

[Will convert this into UML Graphics]

1. check the technical correctness of XSD, CV, and mapping file:
xsd and xml syntax is checked by xml validator
CV is validated via Protege OntoCheck plugin for metadata completeness
(CV is validated ontologically by Hermit DL reasoner for logic consistency)
 
2. validate the example files
xml instance is validated against the nmrML.xsd via Oxygens xerces validator ensuring syntactic and limited semantic compliance
(The next validation shell is the semantic validation via mapping rules by the semantioc validator ...)

3. create the generated HTML documentation for XSD, CV, and mapping file:
...
4. Update repositories with new file versions

   In CV delete obsoleted classes and upload new nmrCV to Bioportal and (OLS)ontology libraries for public access, e.g. via ISA Tools.
5.  http://nmrml.org/schema/nmrML.xsd -> make copying that from git to web pages part of the release-process Makefile (SN is adding an issue there) http://nmrml.org/cv/v1.0.0.rc1/nmrCV.owl 
8. after the release, announce at the following channels:
  - nmrml mailing list
  - twitter (Phillipe Rocca-Serra)


