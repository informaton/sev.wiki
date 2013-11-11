Syntax Legend:<br>
>  _**PSG Cohort**_<br>
  **[DATABASE NAME_DB]**<br>
  **{Table Name_T}**<br>
    (Field name, FIELD TYPE) – field values; explanation<br>

________________________________________
_General Application_
_These may need their own database which can be referenced from other groups…_
________________________________________

# {StudyInfo_T}

The study information table contains metadata on each study conducted.  It is primarily used to provide a single identification (i.e. PRIMARY KEY) for each study conducted based on patient’s ID and their visit number.  Should be populated before diagnostics_t, and requires a directory of names containing the edf’s to populate the table from.

## Source
<li>auxiliary/create_StudyInfo_T.m
## Input
Pathname of .EDF files
DBname, DBuser, DBpassword

## Output
Study Information (below) fields go into StudyInfo_T table of DBname 
        database
## Fields
>(PatID, VARCHAR(5)) – ACA<br>
        _A unique identifier for each patient_<br>
(StudyNum, TINYINT(3) Unsigned) – 1,2,…M; <br>
       _The ordinal study for the patient (1st, 2nd, 3rd, etc.)_<br>
(PatStudyKey, SMALLINT UNSIGNED NOT NULL AUTO INCREMENT) – 1,…M<br>
       _PRIMARY KEY for each patient based on their Patient ID and their _
      _visit/study number_

| Field	| Type	| Description |
| --- | --- | --- |
| PatStudyKey	| smallint(5) unsigned |	Primary key – | 
| PatID |	varchar(5)	| Alpha numeric patient identifier (e.g. A0001) |
| StudyNum	| Tinyint(3)	| Study number associated with patid, provided by WSC |
| VisitSequence |	Tinyint(3) | 	Ordinal number for each patid – helpful to identify first, second, third, etc. study that we have of the same patid since studynum is not consistent as we do not have all studies and not all studynum’s are associated with a psg-visit. |
| Montage_suite |	ENUM |	Description of the recording montage suite used for the PSG collection:  {“Embla”,”Grass”,”Gamma”,”Twin”,”Woodward”,”Unknown”} Default is Grass |

# {StageStats_T}

The staging table holds statistical information derived from .STA files

## Source:
	(1) auxiliary/stage2stats.m
	(2) auxiliary/create_StageStats_T.m
## Input
	(1) Pathname of .STA files -> converted to .STA2 files
	(2a) stats cell from 1
	(2b) DBname, DBuser, DBpassword

## Output
	(1a) .STA2 files (3rd column of .STA now represents stage cycle)
	(1b) Cell of stage stat structures that follows below field name convention
	(2) Stat fields go into TableName table of DBname database

| Field | Type | Description |
| --- | --- | --- |
| PatStudyKey | SMALLINT UNSIGNED NOT NULL  – 1,2,3,…M | A unique identifier for each patient study |
 | Stage | ENUM  – ‘NREM’,0,1,2,3,4,5,6,7; | The stage of sleep being examined |
| Duration | INTEGER – 0,30,60,…30*N; |  duration of sleepID/stage in seconds |
| Count | INTEGER  – 0,1,2,…; | number of 30-s epochs of the sleep stage |
| Pct_study | REAL – 0,…1; | percent of entire study the sleep stage represents |
| Pct_sleep | REAL – 0,…1; | percent of sleep the stage represents |
| Num_cycles | INTEGER – 0,1,2,…; | number of cycles exhibited by the sleep stage |
|Latency | INTEGER – 0,30,60,…30*N; | delay in seconds from sleep onset to stage |
| PRIMARY KEY  | PatStudyKey | SleepID |

________________________________________


