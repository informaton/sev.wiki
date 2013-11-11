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

;Source: (1) auxiliary/create_StudyInfo_T.m
;Input: (1) Pathname of .EDF files
(2) DBname, DBuser, DBpassword
;Output:(1) Study Information (below) fields go into StudyInfo_T table of DBname 
        database
;Fields:
(PatID, VARCHAR(5)) – ACA
        _A unique identifier for each patient_
(StudyNum, TINYINT(3) Unsigned) – 1,2,…M; 
       _The ordinal study for the patient (1st, 2nd, 3rd, etc.)_
(PatStudyKey, SMALLINT UNSIGNED NOT NULL AUTO INCREMENT) – 1,…M
       _PRIMARY KEY for each patient based on their Patient ID and their _
      _visit/study number_

