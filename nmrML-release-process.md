This describes the process of releasing a new versions of files which constitute nmrML.
As nmrML is primarily composed of the XML schema file (nmrML.xsd) and the CV file (nmrCV.owl), the release concernes these files primarily, but will also tackle versions of the validation rule files (e.g. nmr-mapping.xml
), the example data XML files as well as the specification and eventual HTML serialisations.

Our version release process for an nmrML file and as employed under Git is as follows:

**0. Declare Feature Freeze:**

* Declare a feature freeze for the release on the forum nmrML-COSMOS-FP7 at https://groups.google.com/forum/?hl=en#!forum/nmrml ( info@nmrML.org didnt get through...)
* Tag featurefreeze-VERSION in the github repo (for this release VERSION="1.1.0")

**1. Cleanup, Check, generate derived files and prepare release:**

 1a. For the CV: (should we branch out here to include specifics for all files ? Or handle this generally?)
  * Move helper bins with subclasses, i.e. _obsolete & _purgatory from nmrCV into a seperate file and delete them in the nmrCV
  * To support the semantic validator we generate an nmrCV.obo automatically by a script that runs daily
  * Check technical correctness of CV (The CV is validated via Protege 4.0 on correct owl syntax and by the OntoCheck plugin for metadata completeness and label-nonredundance)

1b. For the XSD:
  * Now we run automatic validations from a Makefile (see below), or manually validate XML example files against the nmrML.xsd via Oxygens Xerces validator, ensuring syntactic validity and nmrML schema adherence.

1c. For the nmrML example files:
  * We now check on correct usage of CV terms within the nmrML example files by triggering automatic semantic validation with the OpenMS semantic validator

**2. Automatic unit testing of nmrML files**
  * Use `make validate-all` to validate everything as contained in the Makefile, or individually for certain files by evoking the following unit tests:
    
   1. Check the technical correctness of the nmrCV: 
   2. Check the technical correctness of XSD: `make validate-nmrml-schema`
   3. Check the technical correctness of mapping file: `make validate-nmrml-mapping`
   4. Syntactically validate the example data files: `make validate-HMDB00005` and `make validate-bmse000325`
   5. Semantically validate the example data files: (sem validator?)

**3. Generate a browser friendly HTML documentation:**
   * Generate HTML documentation for XSD (at http://nmrml.org/schema/1.0.0/doc/) using Oxygen 
   * Generate HTML documentation for CV with Protege OWLDOc into https://github.com/nmrML/nmrML/tree/master/docs/CVDocumentation/OwlDoc 
   * Generate HTML documentation for the mapping file `make docs/mapping_and_cv.html`

From here on, no changes in the github nmrML master are allowed (for what locations?).

**4. Tag a master release in Git**
* Create a tag on the github repository master to mark the release
* Tag release-VERSION in the github repo `git tag -a release-1.0.0 -m "Creating the first official version."` (don't forget the -a here !) ... update???

**5. Copy all files from github nmrML master to github gh-pages master**

(we need a neutral uri/purl that has no version info in its path, this will be the one indexed by OLS and users using the CV, e.g. in the example xml we now refer to  `<cvList> <cv id="NMRCV" fullName="Nuclear Magnetic Resonance CV" version="1.1.0" URI="http://nmrml.org/cv/1.1.0/nmrCV.owl"/>`)

 * Copy XSD and documentation `...???
 * Copy CV and documentation `make gh-pages-cv-install`, will apear at http://nmrml.org/cv/1.1.0/doc/ 
 * Copy mapping file and documentation: `make gh-pages-mapping-install`, will appear at http://nmrml.org/cv/1.1.0/doc/mapping/mapping_and_cv.html 
 * push to github nmrML gh-pages to make it live

**6. Check and update the nmrML.org website**
*  Check broken links on the website with `make gh-pages-linkcheck` and update or remove.

**7. Create a tag on the github repository gh-pages branch to mark the release**

Now we have everything updated and published in our universe, and take care of the rest of the world:

**8. Make DJacobs parsers and the converter aware to write the new version into the generated XMLs.**

**9. CV awareness within ontology libraries and lookup services**
* Upload the new nmrCV version to the Bioportal ontology library for public access
* OLS should draw new versions form a stable release URL periodically. OLS is needed by ISA Tool based metadata validation.

**9.5 update mapping from stable release URL to latest version URL**
 E.g. to make OLS alware of the latest stable release we use http://nmrml.org/cv/stable/nmrCV.owl
 This URL momentarily points to http://nmrml.org/cv/v1.1.0/nmrCV.owl and need to be updated to map to the new versions folder each time we release a new nmrCV version in the future. 

**10. After the release, announce it at the following channels:**
  - nmrml mailing list (Please subscribe at https://groups.google.com/forum/?hl=en#!forum/nmrml )
      info@nmrml.org (this invalid? Cant receive emails...)
For PR and wider advertisement also consider  
((- metabolomics news, e.g. http://www.metabonews.ca/Feb2014/MetaboNews_Feb2014.htm#Data_Standards ))
  - ISA twitter
  - HMDB and Drugbank news section
  - Anouncement on Fairsharing website
  - rNMR mailing list: http://lists.nmrfam.wisc.edu/mailman/listinfo/rnmr at rnmr@lists.nmrfam.wisc.edu
  - RFMF email list, France 

----------------------

A new nmrCV.owl should be released by updating the file on the github without changing the name of the file (this would alter the propagation of the file to ontology services that rely on file stable URI). For this reason an internal version number (owl:versionInfo, with two decimals (x.y.z) should be increased:

•	x should be increased when a first level term are renamed added deleted or rearranged in the structure. Such rearrangement is supposed to be rare and is very likely to have repercussion on the mapping rules used for validation.

•	y should be increased when any other term except the first level one is altered.

•	z should be increased when there is no term addition or deletion but just editing on the definitions or other minor changes.

REMARKS:  http://nmrml.org/schema/nmrML.xsd -> make copying that from git to web pages part of the release-process Makefile (SN is adding an issue there) http://nmrml.org/cv/v1.0.0.rc1/nmrCV.owl 

