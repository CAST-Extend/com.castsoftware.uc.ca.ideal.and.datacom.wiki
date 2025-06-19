Welcome to the com.castsoftware.uc.ca.ideal.and.datacom wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [CA Ideal and CA Datacom versions compatibility](#caidealcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [CA Ideal and CA Datacom metamodels diagram](#diagram)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **CA Ideal and CA Datacom** source code.  
It modelize the main artifacts (programs and procedures) of CA Ideal programs, as well as Dataview and Tables of this participating DB (CA Datacom).  

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application use CA Ideal as client language and /or CA Datacom as the participating database.
You want links from these programs to the database artifacts.  
This extension should be chosen when the source code is compliant with the samples exhibited hereafter in the different screen-shots `CA Ideal XXXX sample source file`.   

If this is not the case (in case of missing tags ->PROGRAM MY-PROG , ->END-PROGRAM), you may have to revert to alternate extension, [CA Ideal extension](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.caideal&version=latest), documented at: [CA-Ideal-Extension-Description](https://github.com/CAST-Extend/CA-Ideal-Extension-Description-Page/wiki)


<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  

<a name="caidealcompatibility"></a>
# CA Ideal and CA Datacom versions compatibility
This extension is compatible with all recent versions of CA Ideal and CA Datacom.  
Following versions have been encountered so far:   
CA Ideal™ for CA Datacom® 15.1   , noted `STATUS PROD IDEAL 151` in source code.  
 
For compatibility with older Ideal version, known as `ADR Ideal and ADR Datacom`, you should opt for the alternate extension, [CA Ideal](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.caideal&version=latest).    

<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Source code from IDEAL environment can be extracted using `"Source Transport Utility" - IDUTSTRN`.   
Documentation reference:
https://ftpdocs.broadcom.com/cadocs/0/CA%20Ideal%2014%200-ENU/Bookshelf_Files/PDF/ID1402_Working_in_the_Environment_ENU.pdf    

Source code from Datacom/DB should be extracted from Datadictionnary using `Batch Transaction Generator (DDBTGLM) utility`.   
Databases with Non-SQL Accessible Tables: To transport definitions, use the Datadictionary Batch Transaction Generator (DDBTGLM). Execute this utility to extract a database definition from the development Datadictionary and create input transactions to populate the production Datadictionary. (See the CA Datacom Datadictionary Batch Reference Guide for information on the utility).


The source code for CA Ideal and CA Datacom need to be delivered in ASCII or UTF-8 encoding.
Each program / panel / report should come into a separate source files* with the following file extensions (they will be set by the preprocessor):   

| Source Type         | Required Extension|  Mandatory/Optional |  Comment                                                   |
| ------------------- | ----------------- |  ------------------ | ---------------------------------------------------------- |
| CA Ideal Program    | *.PGM             |                     | See below sample screen-shot                               |
| CA Ideal Panel      | *.PNL             |  Optional           | See below sample screen-shot                               |
| CA Ideal Report     | *.RPT             |  Optional           | See below sample screen-shot                               |
| CA Datacom Database | *.DBA             |                     | See below sample screen-shot                               |
| CA Datacom Dataview | *.DVW             |                     | See below sample screen-shot                               |

separate source files* : In case of PDS dump (all members in same file), the pre-processor (in Tools folder) will split the members in individual files,  with the right file extension.   
Database and Dataviews can be analyzer from a single file, respectively.   

### CA Ideal Program sample source file
![Sample CA Ideal Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20PGM.png)

### CA Ideal Panel sample source file
![Sample CA Ideal Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20PNL.png)

### CA Ideal Report sample source file
![Sample CA Ideal Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20RPT.png)

### CA Datacom Database sample source file
![Sample CA Ideal Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20DVW.png)

### CA Datacom Dataview sample source file
![Sample CA Ideal Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20DBA.png)

<a name="preprocessing "></a>
## Preprocessing  
Preprocessing with **CAST_IDEAL.exe** in folder **Tools** is required to get correct results.   
Preprocessor **requires** the original sources files to be placed **at specific locations** : the folder structure delivered must be respected.
**Copy** source files in the **different Input Folders** as follow:

| Source Type         | Required Extension| Input Folder   |  Action performed by preprocessor   |
| ------------------- | ----------------- | -------------- | ---------------------------------------------------------- |
| COBOL Program       | any | COBOL     | split by member; extension *.cob added                |
| CA Datacom Database | any | DB        | split by DATABASE; extension *.dba added; key name unification; '@' '$' replaced by '_'; accent characters removal |
| CA Datacom Dataview | any | DB        | split by DATAVIEW; extension *.dvw added; ending tag END-DATAVIEW; tag CAST_View_RW |
| CA Ideal Panel      | any | PANELS    | split by member; extension *.pnl added                |
| CA Ideal Program    | any | PROGRAMS  | split by member; extension *.pgm added; name unification; tags for links |
| CA Ideal Report     | any | REPORTS   | split by member; extension *.rpt added                |


**Run** the preprocessor by launching executable **CAST_IDEAL.exe**.
**Inspect** report log `IDEAL_DATACOM.log`.   

**Package** and Deliver for analysis the content of `folder ANALYSIS_FILES`.   (CAST MS)   
Note: no test have been performed with Console yet.    Console 1.17+ can create dynamically AUs, but not sure about the 2 Universal Languages selection.    
 
Create manually a **single Analysis Unit** for both **languages CA Ideal and CA Datacom** and select the **root** of source code in **Deploy folder**.  
CAST-MS screen-shot:   
![CMS AU](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Create%20UA%20AU%20with%202%20languages.png)

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The Universal Ananalyzer engine will run on the selected source code, and save CA Ideal and CA Datacom objects in the Analysis Service.  
  * This task produces a log file, important to check.             

<a name="checks"></a>
## Checks to be performed upon analysis    

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed         
  * Sample potential Warning messages:   
  `Duplicate object of type 'DATACOM_key' has been detected : 'KEY'`  --> not an issue, the object name is incremented internally. Warning can be ignored.   
   `Unable to find the object end for type 'DATACOM_table' NAME: My-TABLE`   --> this is a problem, the DATACOM_table My-TABLE won't be saved in KB.     
       Action : fix the detection.   

  * Sample error-free UA job log:    
`Extract of file My_Universal_Analysis-20210113-010838.castlog` in folder `Run_Analysis_only_2021`:  
![log](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Sample%20UA%20log%20OK.png)


* Check Analysis Unit content
  * Check at least that the **AU content** has a reasonable number of CA Ideal and CA Datacom objects, in line with the source code delivered.    
![AU content](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/AU%20content.png) 


- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.   

<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2067002     |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/ideal_program.ICO" alt="Program" width="32" height="32">   | IDEAL Program         |
| 2067010     |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/ideal_procedure.ICO" alt="Procedure" width="32" height="32"> | IDEAL Procedure       |
| 2067011     |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/ideal_panel.ICO" alt="Panel" width="32" height="32">  | IDEAL Panel           |
| 2067012     |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/ideal_report.ICO" alt="Report" width="32" height="32">  | IDEAL Report          |
| 2068010     |  <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_database.ico" alt="Database" width="32" height="32">   | DATACOM Database      |
| 2068012     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_table.ICO" alt="Table" width="32" height="32">  | DATACOM Table         |
| 2068014     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_field.ICO" alt="Field" width="32" height="32">  | DATACOM Field         |
| 2068015     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_key.ICO" alt="Key" width="32" height="32">  | DATACOM Key           |
| 2068016     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_area.ICO" alt="Area" width="32" height="32">  | DATACOM Area          |
| 2068017     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_dataview.ICO" alt="Dataview" width="32" height="32">   | DATACOM DataView      |
| 2068018     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/DATACOM_UnknownDataview.ico" alt="Dataview" width="32" height="32">   | DATACOM_UnknownDataview      |

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Detection pattern (as of v1.1.0)                                | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink        | IDEAL Program   |  IDEAL Program  | USES-PROGRAM aProgram     (link removed since v1.2.1)           |
| callLink        | IDEAL Program   |  Cobol/Assembler/PLI Programs  | Matching Ideal Program(With Only PARAMETER-DATA) names with Cobol/ASM/PLI Programs          |
| callGotoLink    | IDEAL Program   |  1st IDEAL Procedure| 1st Procedure defined in the Ideal Program                  |
| callProgLink    | IDEAL Procedure |  IDEAL Program  | CALL aProgram                                                   |
| accessExecLink  | IDEAL Procedure |  IDEAL Procedure| DO aProcedure                                                   |
| includeLink     | IDEAL Program   |  IDEAL Panel    | USES-PANEL aPanel                                               |
| includeLink     | IDEAL Program   |  IDEAL Report   | USES-REPORT aReport                                             |
| accessWriteLink | IDEAL Procedure |  IDEAL Report   | PRODUCE aReport                                                 |
| useSelectLink   | IDEAL Program/IDEAL Procedure| DATACOM DataView |  CAST_READ_ACCESS*                                |
| useInsertLink   | IDEAL Procedure  |  DATACOM DataView | FOR[ \t]+NEW[ \t] aDataView                                  |
| useUpdateLink   | IDEAL Procedure  |  DATACOM DataView | CAST_WRITE_ACCESS*                                           |
| referLink       | IDEAL Procedure  |  DATACOM DataView | USES-DATAVIEW aDataView (link removed since v1.2.1)          |
| referLink (TO BE changed)       | IDEAL Procedure  |  DATACOM DataView | FOR[ \t]+(THE)*[ \t]*(FIRST|EACH)            |
| monitorLink     | IDEAL Procedure  |  DATACOM Key      | CAST_USE_INDEX*                                              |
| useSelectLink   | DATACOM DataView |  DATACOM Table    | -BTG ELEMENT, aTable                                         |
| useLink         | DATACOM DataView |  DATACOM Database | WIP, not yet implemented                                     |

CAST_XYZ* : these are the tags inserted by CAST preprocessor (`CAST_IDEAL.exe` in Tools folder) to help the UA engine.       

<a name="diagram"></a>
## CA Ideal and CA Datacom metamodels diagram
![MM Diagram](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/CA%20Ideal%20-%20CA%20Datacom%20MetaModel%20Overview.png)

<a name="graphical"></a>
## Sample graphical view in Enlighten
![3 programs](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/GV%20-%20call%20to%20program.png)

![Same with escalated links](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/GV%20-%20call%20to%20program%20escalated.png) 

![JCL_to_IDEAL](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/JCL_to_IDEAL.png)


![Ideal_Program_Main_Procedure](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_Program_To_Ideal_MainProcedure.png)

![Ideal_to_cobol](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_to_Cobol.JPG)

![Ideal_to_Asm](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_to_Asm.JPG)

<a name="rules"></a>
## List of quality rules (not part of current extension. info for future version)

New quality rules will be visible in CAST Dashboards.
**none at this time. (As of v1.2.8)**   
TODO: It requires porting the .sql script from PL/SQL to pl/pgSQL (WIP in folder WIP_InstallScripts)     

| ID          | Quality Rule name or Distribution name                                                                  | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 2500000     | IDEAL: Avoid undocumented Procedures                                                                    |
| 2500002     | IDEAL: Avoid large Procedures                                                                           |
| 2500004     | IDEAL: Avoid large Programs - too many Procedures                                                       |
| 2500006     | IDEAL: Every Program must have an ERROR procedure                                                       |
| 2500008     | DATACOM: Split databases with more than X Tables                                                        |
| 2500010     | DATACOM: Avoid DataViews with High Fan-In                                                               |
| 2500012     | IDEAL: Avoid Programs with High Fan-Out                                                                 |
| 2500014     | DATACOM: Avoid 4k blocking factor for areas                                                             |
| 2500016     | IDEAL: Avoid ORDERED BY unsupported by Index                                                            |
| 2500018     | DATACOM: Avoid tables with more than 8 indexes                                                          |
| 2500020     | DATACOM: Index Density Distribution                                                                     |
| 2500026     | IDEAL: Avoid using SELECT EVERY                                                                         |
| 2500028     | IDEAL: Avoid using WHEN ANY or WHEN ALL                                                                 |
| 2500030     | IDEAL: Avoid using ASSIGN DATAVIEW or ASSIGN DBID                                                       |
| 2500032     | IDEAL: Avoid using DO ERROR                                                                             |
| 2500034     | IDEAL: Release used Programs                                                                            |

They are contributing to 8 different Technical Criteria as follow:

<a name="rulespertc"></a>
## List of quality rules and distributions - per technical criteria

| 61013       | Architecture - Object-level Dependencies                                                      | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500010     | DATACOM: Avoid DataViews with High Fan-In                                                     |
| 2500012     | IDEAL: Avoid Programs with High Fan-Out                                                       |


| 61014       | Programming Practices - Error and Exception Handling                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500026     | IDEAL: Avoid using SELECT EVERY                                                               |
| 2500028     | IDEAL: Avoid using WHEN ANY or WHEN ALL                                                       |
| 2500030     | IDEAL: Avoid using ASSIGN DATAVIEW or ASSIGN DBID                                             |
| 2500032     | IDEAL: Avoid using DO ERROR                                                                   |


| 61018       | Efficiency - Memory, Network and Disk Space Management                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500008     | DATACOM: Split databases with more than X Tables                                              |
| 2500014     | DATACOM: Avoid 4k blocking factor for areas                                                   |
| 2500034     | IDEAL: Release used Programs                                                                  |


| 61019       | Efficiency - SQL and Data Handling Performance                                                | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500016     | IDEAL: Avoid ORDERED BY unsupported by Index                                                  |
| 2500018     | DATACOM: Avoid tables with more than 8 indexes                                                |
| 2500020     | DATACOM: Index Density Distribution                                                           |


| 61022       | Volume - Number of Components                                                                 | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500004     | IDEAL: Avoid large Programs - too many Procedures                                             |


| 61023       | Volume - Number of LOC                                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500002     | IDEAL: Avoid undocumented Procedures                                                          |


| 61028       | Documentation - Volume of Comments                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500000     | IDEAL: Avoid undocumented Procedures                                                          |


| 66069       | Programming Practices - Unexpected Behavior                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2500006     | IDEAL: Every Program must have an ERROR procedure                                             |

 

<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
# Limitations and potential enhancements
1. Preprocessor is not wrapped in the launch.bat mechanism : a manual preprocessing must be performed   
1. Preprocessor does not support trailing characters (for instance, sequence numbers in columns after col 72). It results in lot of missing links. Make sure to clean this area before preprocessing, thanks to some sed, awk or Perl script (not provided yet).         
1. When same program for 2 systems is present in same source file, both are analyzed, resulting in 2 distinct IDEAL Program objects.   
1. Dataview source file requires preprocessing.   
1. Dataview preprocessing ignore some files.    

<a name="rn"></a>
# Release Notes
## Version 0.5.0
First internal version in 2009   

## Version 0.6.0
Changes to the Datacom UA Profile for an analysis in CAST NA  
Second internal version in 2018     

## Version 1.1.0
Packaging and documentation   
First published version  

## Version 1.2.0
Further documentation   
Support for Calls from COBOL to CA Ideal programs (through end_application extension)  
ID range realigned on prepackaged range     
Minimal test  - expect new releases shortly    

## Version 1.2.3   
Further documentation   
Link refinement    
Support for Calls from CA Ideal programs to COBOL Program and Assembler (through end_application extension)    
Change in Datacom ID range, back to prepackaged   

## Version 1.2.4   
Fixed issue in IDEAL UA Profile XML, introduced in version 1.2.3     

## Version 1.2.5
Preprocessor documented and tested.   
Allow called programs (CALL statement) to contain '.' in their name. This is required by the use of the preprocessor.   
Enhanced Datacom metamodel to allow `COBOL to Datacom Link` extension to create links for DBNTRY calls.    
Enhanced end_application processing, for the links to COBOL, ASM and PL/1.    
Fix in IDEALMetaModel.xml to prevent the Warning about callLink having no regexp in LanguagePattern XML file.   

## Version 1.2.6
Bug fix in Datacom Table short name detection (usefull for the COBOL DBNTRY call resolution)  

## Version 1.2.7
TBD    

## Version 1.2.8
Metamodel change : ideal_program is CallerLinkable and CalleeLinkable for matchLink   

## Version 1.2.9
Fixed a bug

## Version 1.3.0
extension is now linux compatible