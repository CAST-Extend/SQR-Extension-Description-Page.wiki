Welcome to the SQR-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "SQR Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***

>Warning: Extension described in this document is delivered as-is. This Extension is made available by CAST User Community. This Extension is governed by Open Source License. Please consider all necessary steps to validate and to test this Extension in your environment before using it in production

## AIP Console Compatibility Instruction
 Onboarding apps using UA nor UI profiles is not supported. The reason is identical: the common mechanism of all our analyzers including UA/UI based relies on Analysis Units (AU). As of now Console doesn't allow the creation of such AUs manually. It relies exclusively on Discoverers that create the AU automatically. Discoverers for UA/UI don't exist yet.

# 1. Description
This extension analyzes Hyperion SQR Production Reporting Files.
The Extension should be used in the following situation:
* The application boundary has Hyperion SQR Production Reporting Files and that should be covered for Function point computation
The Extension is a UA. Since it is a UA/UI, the Extension is intended to extend the technology coverage of CAST AIP for the following technology: SQR Production Reporting.

## 1.1 Version
 The table below indicate the current version of Extension and history of versions.

* Version: 2.3
* Date: 15 Sep 2016 
* Key notes: Current version

## 1.2 Use cases
* Technology: Hyperion SQR Production Reporting
* Techno type: Reports
* KD: Yes
* FP count: Yes
* Sizing: No
* Quality: No

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented: 

|CAST AIP Release   | Has previously worked |  In version of Extension |
| ----------------- | --------------------- |  ----------------------- |
| 7.3.x where X>=7.3.6  | Yes               | Current version (V2.3)   |
| 8.x               | Yes                   | Current version (V2.3)   |
| Quality Rules     | No                    |                          |
| Technical Sizes   | No                    |                          |

## 2.2 Other Technology Compatibility
No additional information is available

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* This extension can be used when Hyperion SQR Production Reporting Files is being used for Reporting

## 4.2 Analysis Strategy
Nothing specific. 

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

The source code for SQR reports need to be delivered with the following file extensions:

|Source code type   | Required extension                                          |  Mandatory/Optional   | Comments        |
| ----------------- | ----------------------------------------------------------- |  -------------------- | -------------   |
| BIRT Report file  | *.sqr, *.sqr_def, *.sqr_set, *.sqr_proc, *.sqr_com, *.sqi   | Mandatory             |                 |

### Pre-processors for UAs/UIs 
Not applicable

## 4.4 Documentation History
No additional information is available

# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
No additional information is available.

## 5.2 Objects
* SQR Program
* SQR Procedure

## 5.3 Links
* UseLink link from SQR Program   to SQL Table / SQL View
* UseLink link from SQR Procedure to SQL Table / SQL View
* Include link from SQR Program   to SQR Procedure
* Include link from SQR Procedure to another SQR Procedure 

## 5.4 Quality Rules
No Quality rules available for this extension

# 6. Known Limitations
Nothing Specific

## 6.1 Limitations
No additional information is available

## 6.2 Possible Evolutions
No additional information is available

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* SQRMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* SQRLanguagePattern.xml : This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.
 
