This describes the process of releasing a new versions of files which constitute nmrML.
As nmrML is primarily composed of the XML schema file (nmrML.xsd) and the CV file (nmrCV.owl), the release concernes these files primarily, but will also tackle versions of the validation rule files (e.g. nmr-mapping.xml
), the example data XML files as well as the specification and eventual HTML serialisations.

Our version release process for an nmrML file and as employed under Git is as follows:

Declare Feature Freeze:

1. Declare a feature freeze for the release on the mailing list (info@nmrml.org or nmrML-COSMOS-FP7 forum at https://groups.google.com/forum/?hl=en#!forum/nmrml?)
2. Tag featurefreeze-VERSION in the github repo

Cleanup, Check, generate derived files and prepare release:

1. In the CV: 
* Move helper bins with subclasses, i.e. _obsolete & _purgatory from nmrCV into a seperate file and delete them in the nmrCV
* Check technical correctness of CV (The CV is validated via Protege 4.0 on correct owl syntax and by the OntoCheck plugin for metadata completeness and label-nonredundance)
* To support the semantic validator we generate an nmrCV.obo automatically by a script that runs daily

Now we can run the automatic validations from the Makefile (see below), or manually 
validate XML example files against the nmrML.xsd via Oxygens Xerces validator, ensuring syntactic and also (limited) semantic compliance and nmrML schema adherence.

5. Use `make validate-all` to validate everything contained in the Makefile, or individually
    
   1. Check the technical correctness of XSD: `make validate-nmrml-schema`
   2. Check the technical correctness of mapping file: `make validate-nmrml-mapping`
   3. Validate the example data files: `make validate-HMDB00005` and `make validate-bmse000325`

6. Once everything validates and is correct, we generate browser friendly HTML documentation:

   1. Generate HTML documentation for XSD (at http://nmrml.org/schema/v1.0.rc1/doc/) using Oxygen 
   2. Generate HTML documentation for CV with Protege OWLDOc into https://github.com/nmrML/nmrML/tree/master/docs/CVDocumentation/OwlDoc 
   3. Generate HTML documentation for the mapping file `make docs/mapping_and_cv.html`

From here on, no changes in the github nmrML master are allowed.

7. Create a tag on the github repository master to mark the release
8. Tag release-VERSION in the github repo `git tag -a release-v1.0.RC1 -m "Creating the first official version."` (don't forget the -a here !)

9. Copy all files from github nmrML master to github gh-pages master
    - Copy CV and documentation `make gh-pages-cv-install`, will apear at http://nmrml.org/cv/v1.0.rc1/doc/ 
    - Copy mapping file and documentation: `make gh-pages-mapping-install`, will appear at http://nmrml.org/cv/v1.0.rc1/doc/mapping/mapping_and_cv.html 
10. push to github nmrML gh-pages to make it live
11. Check for broken links on the website with `make gh-pages-linkcheck`
12. Manually check the website for good appearance
13. Create a tag on the github repository gh-pages branch to mark the release

Now we have everything updated and published in our universe, and take care of the rest of the world:

14. upload the new nmrCV version to the Bioportal ontology library for public access, e.g. by ISA Tools. [STN: who ? DS can do it. Did it before with nmr.owl]

15. After the release, announce at the following channels:
  - nmrml mailing list (Please subscribe at https://groups.google.com/forum/?hl=en#!forum/nmrml )
  - metabolomics news,e.g. http://www.metabonews.ca/Feb2014/MetaboNews_Feb2014.htm#Data_Standards
  - ISA twitter
  - HMDB and Drugbank news section
  - Anouncement on biosharing website
  - rNMR mailing list: http://lists.nmrfam.wisc.edu/mailman/listinfo/rnmr at rnmr@lists.nmrfam.wisc.edu
  - RFMF email list, France 

----------------------

A new nmrCV.owl should be released by updating the file on the github without changing the name of the file (this would alter the propagation of the file to ontology services that rely on file stable URI). For this reason an internal version number (owl:versionInfo, with two decimals (x.y.z) should be increased:

•	x should be increased when a first level term are renamed added deleted or rearranged in the structure. Such rearrangement is supposed to be rare and is very likely to have repercussion on the mapping.

•	y should be increased when any other term except the first level one is altered.

•	z should be increased when there is no term addition or deletion but just editing on the definitions or other minor changes.

REMARKS:  http://nmrml.org/schema/nmrML.xsd -> make copying that from git to web pages part of the release-process Makefile (SN is adding an issue there) http://nmrml.org/cv/v1.0.0.rc1/nmrCV.owl 

