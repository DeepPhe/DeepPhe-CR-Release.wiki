TODO : dphe-cr does NOT process files.  Doc Type is not really a thing in the REST call.

DeepPhe can only process plain text files.  It does not handle files with embedded note text, markup tags or binary formats (word, pdf).

### DeepPhe input file names

Follow these naming conventions to produce better results.  DeepPhe places importance on different sections based on the type of report/note.  Use the following filename suffixes preceded by the underscore ``_`` character:

Clinical Notes:
* NOTE
* PGN
* DS

Pathology Reports:
* SP
* PATH

Radiology Reports:
* RAD

#### Example

&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.11.30_0001_rev.03_NOTE.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.11.30_0002_rev.01_NOTE.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.12.01_0001_rev.01_PATH.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.12.03_0001_rev.01_DS.txt  
  
&nbsp;&nbsp;&nbsp;&nbsp; patient001234.2019.12.01_0001_rev.01.NOTE.txt  

### Explanation of the origin of the abbreviations used
- PGN - Progress Note
- DS - Discharge Summary
- NOTE - Clinical Note
- SP - Surgical Pathology
- PATH - Pathology Report
- RAD - Radiology Report


### DeepPhe input file directories

DeepPhe associates notes with patients based upon directory structure.  Create a single directory to contain a collection of patients.  Within that directory create a directory per patient.  Place all notes associated with a patient in that patient's directory.

#### Example

breast_cancer_corpus/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; patient01/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; patient01_05_01_2019_NOTE.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; patient01_05_01_2019_RAD.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; patient02/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; hospitalA_visit4_NOTE.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; procedureXX_DS.txt<br>
