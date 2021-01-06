Welcome to the com.castsoftware.uc.ca.ideal.and.datacom wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **CA Ideal and CA Datacom** source code.  
It modelize the main artifacts (programs and XXX) of CA ideal programs, as well as Dataview and XXX of this participating DB.  

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application use CA Ideal as client language and /or CA Datacom as the participating database.
You want links from these programs to the database artifacts.  

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with all AIP versions 8.3.x  
# CA Ideal and CA Datacom versions compatibility

This extension is compatible with all known versions of CA Ideal and CA Datacom.      


<a name="supporteddbms"></a>
# Supported DBMS servers

Oracle ASIS.   
CSS 2, 3 and 4 TOBE.   

<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated to the normal process of a Universal analysis.  


<a name="operation"></a>
# Operation instructions
## Source preparation and analysis configuration instructions

Deliver your source code as instructed in the below table.   

TOBE


 
Preprocessing using the executable in folder **Tools** is required to get optional results.  
  
Create manually a single Analysis Unit for both **languages CA Ideal and CA Datacom** and select the **root** of source code in **Deploy folder**.  

## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save CA Ideal and CA Datacom objects in the Analysis Service.  
  * This task produces a log file, important to check.             

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed                

* Check Analysis Unit content
  * Check at least that the AU content has a reasonable number of CA Ideal and CA Datacom objects.   
- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.

<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

## List of custom objects
TO BE COMPLETED, from the inspection of UA profiles    
| ID          | Custom object type    | 
| ------------|:----------------------|
| 2112005     | xxx        |
| 2112006     | xxx        |

## Sample graphical view in Enlighten

TOBE


<a name="links"></a>
## Links
TO BE COMPLETED, from the inspection of UA profiles   

<a name="rules"></a>
## List of quality rules
none at this time.   
it requires a migration of IDs (new ID range > 2 000 000) and PL/SQL to pl/pgSQL of the .sql script  

<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
Preprocessor is not wrapped in the launch.bat mechanism : a manual preprocessing must be performed   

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


