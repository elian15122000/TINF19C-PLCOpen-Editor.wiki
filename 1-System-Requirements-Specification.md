- [1. Introduction](#1-introduction)
  * [1.1 Product Environment](#11-product-environment)
  * [1.2 Use Cases](#12-use-cases)
    + [1.2.1 <UC.001>: Create PLC program](#121-uc001-create-plc-program)
    + [1.2.2 <UC.002>: Import file](#122-uc002-import-file)
    + [1.2.3 <UC.003>: Export as PLCopen or AML](#123-uc003-export-as-plcopen-or-aml)
- [2. Product Requirements](#2-product-requirements)
  * [2.1 /LF10/GUI Components](#21-lf10gui-components)
  * [2.2 /LF20/Navigation](#22-lf20navigation)
  * [2.3 /LF30/Editor](#23-lf30editor)
  * [2.4 /LF40/File Validation](#24-lf40file-validation)
  * [2.5 /LF50/Variables](#25-lf50variables)
  * [2.6 /LF60/Connections](#26-lf60connections)
  * [2.7 /LF70/Plausibility Check](#27-lf70plausibility-check)
  * [2.8 /LF80/Exporter](#28-lf80exporter)
  * [2.9 /LF90/Error Display](#29-lf90-errordisplay)
    + [2.9.1 Errors](#291-errors)
    + [2.9.2 Warnings](#292-warnings)
- [3. Non-functional Requirements](#3-non-functional-requirements)
  * [3.1 /NF10/Usability](#31-nf10usability)
    + [3.1.1 <UC.001>: Create PLC program](#311-uc001-create-plc-program)
    + [3.1.2 <UC.002>: Import file](#312-uc002-import-file)
    + [3.1.3 <UC.003>: Export as PLCopen XML or AML](#313-uc003-export-as-plcopen-xml-or-aml)
  * [3.2 /NF20/License](#32-nf20license)
  * [3.3 /NF30/System Environment](#33-nf30system-environment)
- [4. Product Data](#4-product-data)
  * [4.1 /LD10/PLC](#41-ld10plc)
  * [4.2 /LD20/FB](#42-ld20fb)
  * [4.3 /LD30/File types](#43-ld30file-types)
    + [4.3.1 PLCopen XML](#431-plcopen-xml)
    + [4.3.2 AML](#432-aml)
- [5. References](#5-references)
	

# 1. Introduction
The PLCopen-Editor is an application for the web and is used to create programs for the Open-PLC-Runtime with a graphical user interface. The programs shall be compiled by different graphical components, based on the IEC 61131-3 standard, and shall support the two programming languages FBD (Function Block Diagram) and SFC (Sequential Function Chart). Furthermore, the PLCopen-Editor could support the languages LD (Ladder Logic), IL (Instruction List) and ST (Structured Text), but the main languages, the editor shall support, are FBD and SFC.<br>
PLCopen XML (Extensible Markup Language, Version 7.0.3) or AML (Automation Markup Language, Version CAEX130) files shall be exported after the creation of a program. These formats shall compile the assembled components on the user interface to an executable and compatible program. PLCopen XML and AML files also shall be imported into the editor and displayed graphically.

## 1.1 Product Environment
The PLCopen-Editor is used in automation technology for the control and regulation of processes. The programming languages LAD, FBD, AQL, ST and SFC should be supported. The focus, however, should be on the languages FBD and SFC, since these are the graphical representation for describing sequential processes. <br>
The PLCopen-Editor can also display a program in the PLCopen XML [2] language and thus both export and import corresponding PLCopen XML. In addition, a created program can also be exported and imported as AML [3] file.<br>
These both formats (PLCopen XML and AML) are used for the exchange between development environments. AML enables the XML-based representation of automation systems and objects  through a transfer of technical data. The PLCopen XML format contains the logical description and information about the different PLC programming languages and the program organization units (POU) created by the user within graphical information (like position and connection), functions, function blocks etc. <br>
SFC is a graphical description of sequential processes and is used to break a process down into clearly arranged parts and to describe the control between these parts. The steps can be used independently in another IEC 61131-3 defined language. <br>
FBD is another graphical programming language for PLC and works with a list of networks. Each network has a structure that can contain logical expressions, function block calls, jumps or return instructions.<br>

## 1.2 Use Cases
The users of the PLCopen-Editor shall use various functions and areas of the editor, which are summarized in the following graphic:

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/case_overview_diagram.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/case_overview_diagram.png" width="600" />

### 1.2.1 <UC.001>: Create PLC program
|**Topic**|**Description**|
|---|---|
|**Related Business Process:**|<BP.001>:  PLC programming|
|**Use Cases Objective:**|User wants to create a graphical PLC program. The User can choose between the programming languages FBD and SFC|
|**System Boundary:**|Program itself is the system boundary.|
|**Precondition:**|The GUI has to run without errors.|
|**Postcondition on success:**|If an error occurs, an easily understandable error message should be communicated.|
|**Involved Roles:**|User, Editor|
|**Triggering Event:**|User opens the GUI|

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_1.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_1.PNG" width="300" />

### 1.2.2 <UC.002>: Import file
|**Topic**|**Description**|
|---|---|
|**Related Business Process:**|<BP.001>: PLC programming|
|**Use Cases Objective:**|User wants to import an OpenPLC or AutomationML file to load the PLC-program|
|**System Boundary:**|Program itself is the system boundary|
|**Precondition:**|Imported file must be valid and without errors|
|**Postcondition on success:**|The PLC program was loaded completely|
|**Involved Roles:**|User, PLCopen/AML file, Importer |
|**Triggering Event:**|User opens the GUI and want to import a file|

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_2.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_2.PNG" width="300" />

### 1.2.3 <UC.003>: Export as PLCopen or AML
|**Topic**|**Description**|
|---|---|
|**Related Business Process:**|<BP.001>: PLC programming|
|**Use Cases Objective:**|User want to export the PLC program as PLCopen or AutomationML to exchange their program between development environments |
|**System Boundary:**|Program itself is the system boundary|
|**Precondition:**|Created PLC program must be without errors|
|**Postcondition on success:**|The browser shall not be closed until the export is completed |
|**Involved Roles:**|PLC program, Exporter|
|**Triggering Event:**|User finished the graphical PLC program and decide to save in PLCopen or AutomationML|

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_3.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/use_case_3.PNG" width="300" />

# 2. Product Requirements
The following functionalities shall be supported by the PLCopen-editor.

## 2.1 /LF10/GUI Components
The GUI shall have a homepage where the user can create or load a new project. Furthermore there shall be a page for the project overview, where the user can add new sections to the project. These sections shall then be edited in the editor and "filled" with function blocks etc.<br>
Business cases covered: <UC.001>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/plcopeneditor.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/plcopeneditor.PNG" width="600" />

## 2.2 /LF20/Navigation
The user shall navigate through his project with the help of a navigation tree. There, the user can see the project overview and its details. He should be able to switch the current location of a program.<br>
Business cases covered: <UC.001>, <UC.002>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" width="300" />

## 2.3 /LF30/Editor
The importer should create a graphical PLC program from the imported file. The imported format of the file has to be PLCxml or AML. Otherwise, there would occur an error message. If the file is imported completely, the user can edit the PLC program. <br>
The supported languages shall be SFC (dt.: AS) and FDB (dt.: FUP).<br>
Business cases covered: <UC.001>, <UC.002>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/languages.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/languages.png" width="300" />

## 2.4 /LF40/File Validation
The file validation shall check if the imported file is convertible and corresponds to the PLCopen XML schema or AML. In case of violation, an error message is displayed and the user is asked to import a new file. If the file is valid, it can be imported. <br>
Business cases covered: <UC.002>

## 2.5 /LF50/Variables
The user shall be able to define variables.<br>
Business cases covered: <UC.001>

## 2.6 /LF60/Connections
The user interface shall offer through the integration of connectors a simple and clear editing and creation of the programs with the function blocks. Therefor, the function blocks should have input and output pins. These shall be connected to each other. Also, the user should be able to create input and output variables for a function block in form of a table.<br>
Business cases covered: <UC.001>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/connections.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/connections.png" width="300" />

## 2.7 /LF70/Plausibility Check
The plausibility check shall ensure that the PLC program has a complete and correct structure. If it fails, the user should be informed. Otherwise, the machining can be continued or the program can be exported. Examples for a fail are the missing definition of the input and output variables or if two output pins are connected.<br>
Business cases covered: <UC.001>, <UC.003>

## 2.8 /LF80/Exporter
The exporter should save the created PLC program as PLCopen XML or AML file. If an error occurs, a corresponding error message should be displayed. If the export was completed successfully, the web application can be closed or continued. The exported file can be imported into the PLCopen editor or the AutomationML editor. <br>
Business cases covered:<UC.001>, <UC.003>

## 2.9 /LF90/Error Display
The user should be informed via the user interface whether there is an error or a warning. How the display will look like will be considered in the future.<br>
Business cases covered: <UC.001>

### 2.9.1 Errors
Errors shall popup in form of an alert, if the user wants to do something invalid, that leads to a conflict with the backend or bad logic. The user should be able to print errors in form of a logfile.
	
### 2.9.2 Warnings
Warnings shall be marked in yellow with an exclamation mark, if the user could do something better. Warnings are not necessary for an export and are accepted. They are no real errors.

# 3. Non-functional Requirements
This section describes the already known non-functional requirements for the product. 
	
## 3.1 /NF10/Usability	
The software should support a graphical user interface. It should be designed clearly and be easy to use, so that users can use the web application without difficulty even the first time they use it. 

### 3.1.1 <UC.001>: Create PLC program	
The user wants to create a graphical PLC program. Therefor, he can choose the option "create new program" or just click the "+" in the window. He can choose between the programming languages FBD and SFC.

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/languages.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/languages.png" width="300" />

<br>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" width="300" />

### 3.1.2 <UC.002>: Import file	
The user wants to import an OpenPLC or AutomationML  file to load the PLC-program. By clicking on the option "import program", a popup window of the file browser should appear, where the user can choose the existing program he wants to import.

### 3.1.3 <UC.003>: Export as PLCopen XML or AML
The user want to export the PLC program as  PLCopen or AutomationML to exchange their program between development environments. By clicking on the option "export program", a dialog should appear where the user can choose one of the formats PLCopen XML or AML.
	
## 3.2 /NF20/License	
The software shall be published under the MIT license. [1] 

## 3.3 /NF30/System Environment
The editor shall be a browser application and shall be programmed with the help of the framework ANGULAR.  It should work for the browsers (versions) Chrome 86.0.4240.183, Firefox 82.0.2 and Edge 85.0.564.63. The backend shall be based on NodeJS.

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/filesystem.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/filesystem.PNG" width="300" />

# 4. Product Data
In the following, the product data is described.
	
## 4.1 /LD10/PLC
The editor shall support at least the PLC programming languages FBD and SFC.
	
## 4.2 /LD20/FB	
Function blocks form the basis of the processing in the PLC-editor and the logic of a PLC program and have input and output pins for their connection, so that they can build the program and its logic. <br>
There are many function blocks like for example SR [4] or RS [4] etc. <br>

* SR function block<br>
This function block maintains its output in one of two stable states TRUE or FALSE. The output can be set or reset by applying a TRUE signal to the Set or Reset inputs. If both inputs are TRUE the output is TRUE. [4] 

* RS function block<br>
This function block maintains its output in one of two stable states TRUE or FALSE. The output can be set or reset by applying a TRUE signal to the Set or Reset inputs. If both inputs are TRUE the output is FALSE. [4]

Here is an overview of all categories that shall be supported:

* Standard function blocks
* Logical function blocks
* Comparison function blocks
* Arithmetic function blocks
* Bit-shift function blocks
* Numerical function blocks
* Basic function blocks

## 4.3 /LD30/File types	
The system shall work with the file types, PLCopen XML and AML. It must transfer these files into a graphical PLC program or be able to export a PLC program in one of these file types. 

### 4.3.1 PLCopen XML
The PLCopen XML (Extensible Markup Language) format contains the logical description and information about the different PLC programming languages and the program organization units (POU) created by the user within graphical information (like position and connection), functions, function blocks etc. [2]
	
### 4.3.2 AML	
Automation Markup Language (AML) enables the XML-based representation of automation systems and objects  through a transfer of technical data. [3] <br>
It's important, that the source document information exists and is filled in correctly. Otherwise, the transfer would not work.

# 5. References
[1] https://opensource.org/licenses/MIT  <br>
[2] https://plcopen.org/ <br>
[3] https://www.automationml.org/ <br> 
[4] https://www.openplcproject.com/plcopen-editor/ 
