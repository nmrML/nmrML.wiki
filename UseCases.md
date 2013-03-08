The following are several use cases which are covered by the nmr-ML format. Each story comes with a brief description of what should be covered, and possibly with a link to a (handcrafted) example document.
The main use case is raw data storage and visualization of processed data. 
For each use case capture: Input (what), Output (Goals), , How (methods, algorithms), Who (Humans/Software agent). There should be an example xml file for each use case.   

For later evaluation a set of so called ‘competency questions’ should be collected for each use case. These are the typical question in natural language that an end user would like the DTB/knowledgebase to be able to answer. These can be later used in the evaluation phase to test for coverage gaps.

## nmrML Use Cases: (textual)

### Submission & persistent storage of raw and processed NMR Data, incl all parameters important for loss free  reproduction.    
We want an open NMR ML standard that exclusively encodes the raw data (FID data) coming from the NMR Instruments (in the Bruker directory) and the processed spectrum, quite in analogy to what PSI mzML does for Mass spec.  An ISA Tab recommendation should be generated to specify what is absolutely mandatory. The format should be parsable into Metabolights with ease. The data should serve data visualization tools (see below).
-	for acquisition (a, b) :  Capture what is in  Bruker/Agilent/Jeol experiment file/directory & check if the pulse program is included in the constructor exp file/directory (it is OK for Bruker)
FID (mandatory) and optionally 1r or 2rr and raw or processed peaks lists or buckets. For 1D and 2D spectra
Reproduction of spectra processing (c)  
Look into CML Spect for NMR raw data storage of spectrum data (with peaks)
-	for data processing (d)   
Bucketing, statistical data on buckets   
Import/Export Parser for R, Batman, Metaboquant, rNMR, MatLab, ... (_AM_: precise  Export of xx, Import of xx?) (Import of annotation and quantification data in this use case or in another use case?)   

###  Visualize processed data/NMR Spectrograms, generate graphical data representations     
Vendor independent xml based NMR Spectrum visualization (e.g. an R package that plots an array), later from within Metabolights   
Catherine Deborde, 3:28 PM Feb 1: to obtain absolute quantification, calibration data (calibration slopes or response factors) should be determined with several spectra with known concentrations of reference compounds with the same acquisition parameters as the biosample spectrum. Where will be such set of spectra stored ? 

### Preparing Metabolights data matrix
www.metabolights.org requires an intensity array (called metabolite assignment file, short MAF) that is shown on the "Metabolites Identified" tab of an accession. Jane User wants to convert all of her nmrML files from a study that were processed by e.g. metaboquant into a MAF file.

###  Integrate & Compare Experiments from multiple sources, i.e. metabolights, GMD,  ...
Here a Sparql endpoint accesses data from MetaboLights (EBI) & GMD (Golm metabolites-DTB) , e.g. retrieve LC MS experiments on Arabidopsis.   
###  Annotate Raw Data with experimental Metadata (biological  and analytical) 
###  Search & Retrieve Experiments according to metadata descriptors
###  Annotate publications in Literature DTBs    
###  Serve quality assurance: (more or less for all the above)
-	Increase Precision & Recall for IR
-	ensure data completeness, i.e. via a minimal Information standard
-	validate data on plausibility and consistency, i.e. discover & prevent erroneous entries

###  Use case of Matthias S. Klein, University of Regensburg as covered in examples on http://www.metabolomicscentre.ca/nmrML/biosample-concentrations.xml 
 (see google nmr forum at https://groups.google.com/forum/#!topic/nmrml/z1DZLVPPe9Y ):
“MatLab certainly has an XML read library, and a first "tick-off" thingy would be to write 
a standalone converter that converts nmrML into your metaboquant flavour of CSV, so that you don't need 
any changes to metaboquant just yet, and we (including you, if you want) could maintain the reader 
on the nmrML site, maybe even with the Matlab clone Octave or whatever, because we don't have a Matlab license. 
Steffen Neumann created an example for R in https://github.com/sneumann/NMR-ML (which is a fork of 
the official https://github.com/nmrML/nmrML repo). Once nmrML has stabilized, it makes more sense to actually have the import integrated into metaboquant proper, but in the next few months nmrML might be too much of a moving target. Would it be possible to export metaboquant results into nmrML ?! 
Actually, that standalone converter could also convert into the Metabolights "Metabolite assignment file" *.maf format, then you'd kill two birds with one stone in the end!

###  Tim Ebbels Use Case:
Back in Barcelona Tim And Steffen had (almost) solved the definition of several UseCases 
for the nmrML data format. Tim is asked to get in touch with Daniel and/or the nmrML 
mailing list to get this use case onto paper. Tim Ebbels is both on the developer and consumer side, so his input is most valuable.

### Conversion Use Cases:
#### Software lib use case:
- Input: Jcamp-DX, Varian, Bruker, Jeol, NMRStar formatted file
- Output: nmrML formatted file
- Who: Software
- How: Passes input file name and output file name to conversion tool, which the input file to create the output file.

#### Web app use case
- Input: Jcamp-DX, Varian, Bruker, Jeol, NMRStar formatted file
- Output: nmrML formatted file
- Who: User wanting to get file in nmrML for storage or use in a tool that supports nmrML.
- How: Uploads file to conversion service and gets a link to download the converted file.

Convert Jcamp-DX, Varian, Bruker, Jeol, NMRStar formats to NMRml with an easy to use library or web app.

***

## UML Use Cases: (Graphical representations of the above)   
... Will follow when textual use cases are more robust and when needed for the specification doc and papers.
