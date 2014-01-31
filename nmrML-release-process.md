This describes the process of releasing a new version of nmrML

0. Declare a feature freeze for the release

1. In the CV delete obsoleted classes 

1. Check the technical correctness of XSD, CV, and mapping file:
xsd and xml syntax is checked by a standard xml validator. The CV is validated via Protege 4.0 on correct syntax and by the OntoCheck plugin for metadata completeness and label-nonredundance.
 
2. Validate the example files
xml instances are validated against the nmrML.xsd via Oxygens Xerces validator, ensuring syntactic and also (limited) semantic compliance and nmrML schema adherence.
(The next (upcoming) validation shell is the semantic validation via mapping rules by the nmrML semantic validator tool to be developed)


5. From here on, no changes in the github nmrML master are allowed.

5. Create a tag on the github repository master to mark the release

6. Create a tag on the github repository gh-pages branch to mark the release

5. 

5. upload the new nmrCV version to the Bioportal ontology library for public access, e.g. by ISA Tools.


4. Autogenerate HTML documentation for XSD (at http://nmrml.org/schema/v1.0.rc1/doc/), CV (at http://nmrml.org/cv/v1.0.rc1/doc/ ), and mapping files ...


3. Update repositories with new file versions

6. After the release, announce at the following channels:
  - nmrml mailing list (Please subscribe at https://groups.google.com/forum/?hl=en#!forum/nmrml )
  - metabolomics news
  - ISA twitter


A new nmrCV.owl should be released by updating the file on the github without changing the name of the file (this would alter the propagation of the file to ontology services that rely on file stable URI). For this reason an internal version number (owl:versionInfo, with two decimals (x.y.z) should be increased:

•	x should be increased when a first level term are renamed added deleted or rearranged in the structure. Such rearrangement is supposed to be rare and is very likely to have repercussion on the mapping.

•	y should be increased when any other term except the first level one is altered.

•	z should be increased when there is no term addition or deletion but just editing on the definitions or other minor changes.

REMARKS:  http://nmrml.org/schema/nmrML.xsd -> make copying that from git to web pages part of the release-process Makefile (SN is adding an issue there) http://nmrml.org/cv/v1.0.0.rc1/nmrCV.owl 

