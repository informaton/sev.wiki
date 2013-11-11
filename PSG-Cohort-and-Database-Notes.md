Syntax Legend:<br>
>  _**PSG Cohort**_<br>
  **[DATABASE NAME_DB]**<br>
  **{Table Name_T}**<br>
    (Field name, FIELD TYPE) – field values; explanation<br>

________________________________________
_General Application_
_These may need their own database which can be referenced from other groups…_
________________________________________

**{StudyInfo_T}**

The study information table contains metadata on each study conducted.  It is primarily used to provide a single identification (i.e. PRIMARY KEY) for each study conducted based on patient’s ID and their visit number.  Should be populated before diagnostics_t, and requires a directory of names containing the edf’s to populate the table from.

<ol>Source
<li>auxiliary/create_StudyInfo_T.m</li>
</ol>
<ol>Input
<li>Pathname of .EDF files</li>
<li>DBname, DBuser, DBpassword</li>
</ol>
<ol>Output
<li>Study Information (below) fields go into StudyInfo_T table of DBname 
        database</li>
</ol>
Fields
>(PatID, VARCHAR(5)) – ACA<br>
        _A unique identifier for each patient_<br>
(StudyNum, TINYINT(3) Unsigned) – 1,2,…M; <br>
       _The ordinal study for the patient (1st, 2nd, 3rd, etc.)_<br>
(PatStudyKey, SMALLINT UNSIGNED NOT NULL AUTO INCREMENT) – 1,…M<br>
       _PRIMARY KEY for each patient based on their Patient ID and their _
      _visit/study number_

