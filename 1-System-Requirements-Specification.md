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
The PLCopen-Editor is an application for that is written in Angular 8 and runs as a front-end web-application. The main use of the editor is to create and edit PLC-Programs (Programmable Logic Controllers). The Editor shall provide a graphical user interface to create these programs and save them according to the IEC 61131-3 PLCopen XML Standards.
The Files exported shall additionally support the AML (Automation Markup Language, Version CAEX130) standards.

The goal of the program is to support the two most used programming languages in this area which are:
FBD (Function Block Diagram): 
"FBD Language Description WIP"

SFC (Sequential Function Chart):
"SFC Language Description WIP"

Optionally the PLCopen-Editor may support the following languages:
LD (Ladder Logic)
IL (Instruction List)
ST (Structured Text)<br>


## 1.1 Product Environment
The PLCopen-Editor is used to create programs for PLCs, which are used mostly in automation technology for the control and regulation of processes.
The Application supports the most popular languages which were mentioned in the introduction<br>

## 1.2 Use Cases

To further the understanding of the application and to conclude the system requirements, the use cases from the CRS document shall be thoroughly discussed.

### 1.2.1 <UC.001>: Create PLC program
The main use of the application is to be able to graphically create a PLC program and save it as a XML file.
This means the the user should have an arsenal of common tools which are important for creating a PLC programs such as standard functions, input and output variables and a debugger for testing the program. 


### 1.2.2 <UC.002>: Import file
Most PLC-Programs require multiple editing sessions in order to have a program that is production ready, thus importing a PLC program should be supported in the application.
There are different ways to save a PLC Program in a file, but the application shall only support the IEC 61131-3 and AML Version CAEX130 standards.
Before editing the imported file is checked for any errors and may get rejected if any where present.
Because of how a PLC-XML file is structured, a file which represent a project contains multiple programs
The Application thus shall be able to switch between the different programs contained in a project

### 1.2.3 <UC.003>: Export as PLCopen or AML
Ofcourse after finishing with editing a program the user will want to save the changes. As there is no access to the local file system from the browser, the saving changes means downloading the new edited version of the XML file
There are no restrictions to when the saving is done.
The program is always ready for export even if it contains error

# 2. Product Requirements
After discussing the business cases, one can conclude the following requirements:

## 2.1 /LF10/GUI Components
The GUI shall have a homepage where the user can choose to create or load a new project.
After choosing a Program inside the project, the user is transferd to the editor page to start working.<br>
Business cases involved: <UC.001>, <UC.002>
The editing interface is inspired by the editor from the PLCopen Editor 
<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/plcopeneditor.PNG" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/plcopeneditor.PNG" width="600" />

## 2.2 /LF20/Navigation
Because of the way the programs are saved in the a XML file, the user shall be able navigate through his project with the help of a navigation page. There, the user can see an overview of the project and its programs. The user shall also be able to create new programs or switch to editing exisiting ones<br>
Business cases covered: <UC.002>

<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" data-canonical-src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/navigationtree.png" width="300" />

## 2.3 /LF30/Editor
The most crucial part of the application is the editor, which allows the user to edit programs.
The editor interface shall mainly support the FBD and SFC languages and provide the user with a quickbar for common tools and a side panel to access standard function blocks.<br>
the common tools in the quickbar are variables, debugger, save, switch to overview, 
------------HIER AUFGEHÖRT-----------------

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
