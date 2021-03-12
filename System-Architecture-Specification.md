1. [Introduction](#1-introduction)
<br>1.1.  [Glossar](#11-glossar)
2. [System Overview](#2-System-Overview)
<br>2.1. [System Environment](#21-system-enviroment)
<br>2.2. [Software Environment](#22-software-enviroment)
<br>2.3. [Quality Goals](#23-quality-goals)
3. [Architectural Concepts](#3-architectural-concepts)
<br>3.1. [Architectural Model](#31-Architectural-Model)
<br>3.2. [Component diagram](#32-Component-diagram)
4. [System Design](#4-system-design)
5. [Subsystem specification](#5-Subsystem-specification)
<br>5.1. [<MOD.001>: GUI](#51-MOD001)
<br>5.2. [<MOD.002>: Converter](#52-MOD002)
<br>5.3. [<MOD.003>: Filesystem](#53-MOD003)
6. [Technical Concepts](#6-Technical-Concepts)
<br>6.1. [User Interface](#61-User-Interface)
<br>6.2. [Ergonomics](#62-Ergonomics)
<br>6.3. [Communication with other IT Systems](#63-Communication-with-other-IT-Systems)
<br>6.4. [Deployment](#64-Deployment)
<br>6.5. [Data Validation](#65-Data-Validation)
<br>6.6. [Exception Handling](#66-Exception-Handling)
<br>6.7. [Logging](#67-Logging)
<br>6.8. [Internationalisation](#68-Internationalisation)
<br>6.9. [Testability](#69-Testability)
<br>6.10. [Availability](#610-Availability)
<br>6.11. [Dependencies](#611-Dependencies)

***

# 1. Introduction
This document provides an overview on the architecture of the PLC Editor as a Web Application written in Angular 8.<br>
For a brief explanation on what the PLC-editor is. Read the introduction from the higher level documents SRS and CRS.

## 1.1. Glossar
* **PLC** – Programmable Logic Controller
* **XML** – Extensible Markup Language, a file-format used to transfer data
* **SFC** - Sequence Flow Chart
* **FBD** - Function Block Diagramm
* **POU** - Project Organization Unit(s) contained inside the XML file. 
* **JS** - JavaScript


# 2. System Overview

The following section is a quick review of the list of requirements from the SRS document. By examining the requirements it's possible to conclude a general workflow of the system.

List of Requirements:<br>
**/LF10/GUI Components**:
Since the GUI is where the user will be spending most of their time, this component shall be broken down to smaller parts for easier management of the workflow.
The GUI shall be split into:<br>
**the Homepage**: Where the user uploads or create projects and select a program to work on.
**the editor interface**: Where the actual editing of the programs happens.<br>

**/LF20/Navigation**:
A PLC Project consists of multiple programs inside one big file.
Each program in the PLC Project is contained inside a POU, so when a project is uploaded to system, these POUs are read separately and the user have the option to edit each one of these programs.
Finally when the editing is done, the user has the option to download the edited project.

**/LF30/Editor**:
The editor only have to support FBD and SFC.
When the user enters the Editor, a program from the uploaded Project is loaded as graphical elements displayed on the screen.
The user shall be able to move these elements around and connect or disconnect them.
After the editing is finished, the user shall be able to save changes to the program.

**/LF40/File Validation**:
When the user uploads the file, it shall be checked for validity.
Uploaded files shall submit to the PLCopen IEC 61131-3 Standard.

**/LF50/Variables**:
PLC-Programs support variables, and they shall be created inside the editor

**/LF70/Plausibilty Check**:
**This requirement should be debated again**

**/LF80/Exporter**:
On the navigation page, whether the user made changes to their project or not, the user shall be able to export the uploaded project and download it as a xml file.
For this an export wizard is required.

**/LF90/Error Display**:
If the program encounters any problem, the user shall be notified with an alert via the browser.
**Depending on /LF70/, additional Error display mechanisms are required**


The System work as follows:
The user starts in the client by either creating a new project or uploads an existing one to the server.
The Project is uploaded as an PLCXML file with an optional AML wrapper.
The Content of the XML is parsed and a list of the contained programs in the file is shown to the user.
The user can organize the programs and create new one.
When creating a new program the user has to choose which language the program should be written in.
The supported languages are SFC and FBD.
Once a Program is chosen from the File list the content of the program is passed onto the converter (as XML) and is converted to graphical elements using the Cytoscape JS Library.
The User can make changes to the Program and finally save the changes.
When saving the changes the graphical elements are saved in a list and passed onto the converter. The Converter produces XML code that is directly applied XML file.
The user can exit the editor and download the updated XML file.

## 2.1. System Enviroment
To use the system a Web browser is needed on the client machine. It is yet to be considered whether the server will be hosted locally or on a cloud.

## 2.2. Software Enviroment
The System will be developed using Angular 10 for the client code and Node.js for the server. The technology that will be used for the backend might be reconsidered in the future.

## 2.3. Quality Goals

### 2.3.1. Usability
By designing the GUI to be similar to GUI of the already existing OpenPLC Editor a high level of user-frendliess is achieved.

### 2.3.2. Maintainability
Dividing the software into smaller modules should help to make the software easier to ana-lyse, maintain and modify. The result of dividing the software in smaller modules is shown in chapter 3. Architectural Concept.

### 2.3.3. Portability
The use of the system should require as little setting up as possible. This allows the user to quickly start working on their projects.

# 3. Architectural Concepts

The System design will be based on the already exisiting [OpenPLC Editor](https://www.openplcproject.com/plcopen-editor/).

## 3.1. Architectural Model

![](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/Architectural%20Model.png)

The **Presentation Layer** consist of the GUI which contains all the components the user need to start editing their program.
These Components will be discussed in chapter 3.2.
The **Execution Layer** on the other hand handels the conversion between graphical element and XML code, while also keeping track of the XML file Version.

## 3.2. Component diagram
The numbers in the diagram are meant to show the reader where to start reading.
![](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/Component%20Model.png)



Here is a short description of the Purpose of each Component

|  **Name** | **Layer**  | **Purpose**  | **Parent**  |
|---|---|---|---|
| GUI | Presentation | User interaction with the Software | None |
| Navigation Tree | Presentation  | Switch and Add Programs  | GUI  |
| Library FBs Tree | Presentation  | Add FBs to the program  | GUI  |
| Variables Interface | Presentation  | Add and delete Variables  | GUI  |
| Editor | Presentation  | Move, delete and Connect Blocks  | GUI  |
| Console | Presentation  | Logging | GUI  |
| Debugger | Presentation  | Plausability  | GUI  |
| Converter | Execution  | Conversion between XML and Graphical Elements  | None |
| Filesystem | Execution  | File Organization | None |
| Loader | Execution  | Load Program from XML file | Filesystem |
| Saver |  Execution | Save changes to XML file | Filesystem  |

# 4. System Design

![](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/System%20Model.png)

Here is short description of each function

|  Component |  Function | Parameters  | Result  |
|---|---|---|---|
| Navigation Tree | addProgram(type)   |  Program type | XML Code saved into the XML file  |
| Navigation Tree | deleteProgram(id) | Program Identifier | XML Code removed from the XML file |
| Navigation Tree | openProgram(id) | Programm Identifier | Editor loads graphical elements of the program |
| Library FBs Tree | addFb(id) | FB identifier | Function Block is added from the Library as a graphical element |
| Variable Interface | addVariable(name, ...) | name, further parameters will be added later | local Variable added |
| Variable Interface | deleteVariable(name) | name | local Variable deleted |
| Console | log(HTML) | HTML Code | HTML code displayed in the console area |
| Editor | getElementList() | none | Cytoscape Elements list |
| Editor | loadElements(ElementList) | Cytoscape Elements List | Graphical Elements loaded into the editor |
| Debugger | forceTrue(id) | Element Identifier | forces an Element's state to change to true for testing purpose |
| Debugger | forceFalse(id) | Element Identifier | forces an Element's state to change to false for testing purpsoe |
| Converter | convertToXML(ElementsList) | Cytoscape Elements List | The Elementslist is converted into XML code. Usually for saving |
| Converter | convertToElements(XML) | Program XML Code | Program is converted into Elements List. usually for loading a program into the editor |
| Loader | loadProject(FileId) | File Identifier | loads XML |
| Loader | loadProgram(FileId, ProgramId) | File Identifier, Program Identifier | loads Program XML code |
| Saver | saveProject(FileId) | File Identifer | saves changes to XML file. Changes being only on organizational level |
| Saver | saveProgram(FileId,ProgramID) | File Identifier, Program Identifier | saves program changes to XML file |

# 5. Subsystem Specification

## 5.1 <MOD.001> GUI
The GUI should allow the user to navigate through the programs, use the editor to create programs with function blocks from the library, create variables and display errors. The CytoscapeJS library is used for graphical programming and the converter is used for saving and loading existing programs. Its output provides a list of elements.

|**<MOD.001>**|**GUI**|
|---|---|
|System requirements covered|/LF10/,/LF20/,/LF40/,/LF60/,/LF90/,/LF100/|
|Service|-Navigate project programs<br>-Create program variables<br>-Logging<br>-Library for function blocks<br>-Edit and connect function blocks<br>-Debugging|
|Interfaces|-Cytoscape JS library<br>-Converter|
|External Data|-Elementlist output of converter<br>-Library of function blocks|
|Storage location|Source Code not created yet|


## 5.2 <MOD.002> Converter
The Converter should convert between XML code and Graphical Elements.
For this it uses the DOMparser and the Cytospcape Js Library.
The Converter should also check for invalidities in the File before converting.

|**<MOD.002>**|**Converter**|
|---|---|
|System requirements covered|/LF50/,/LF70/,/LF80/|
|Service|-Convert a data for loading or saving<br>-File validation|
|Interfaces|-DOM-Parser<br>-Cytoscape JS library|
|External Data|-XML file(optionally withAML-wrapper)|
|Storage location|Source Code not created yet|

## 5.3 <MOD.003> File System
The file system loads or saves an XML file, which can optionally contain an AML-wrapper. It runs using the FAT system (on Windows). The FAT System might be reconsidered later on.

|**<MOD.003>**|**File System**|
|---|---|
|System requirements covered|/LF50/,/LF70/,/LF80/|
|Service|-Load or save file|
|Interfaces|-FAT for Windows|
|External Data|-XML file(optionally with AML-wrapper)|
|Storage location|Source Code not created yet|


# 6. Technical Concepts
The file system loads or saves an XML file, which can optionally contain an AML-wrapper. It runs over the FAT system (on Windows).

## 6.1. User Interface
The programming is done by using the Editor with help of the GUI

## 6.2. Ergonomics
The GUI will be similar to the design of the exisiting OpenPLC User Interface, so users can quickly adapt.

## 6.3. Communication with other IT Systems
It might be a possiblity worth considering to integrate the System with the OpenPLC Runtime, since the Runtime uses a Web Interface and the editor is a completely different software that requires different setup.

## 6.4. Deployment
The System will either be deployed on a local host and then be accessed by the web browser or will be deployed on a cloud. This decision requires further consideration especially regarding the integration possibility from section 6.4.
 
## 6.5. Data Validation
PLCXML allows transfer of programs even when they contain errors and are half-finished.
The debugger however will warn the user of any detectable errors in the programs.

## 6.6. Exception Handling
When the input file is imported no other user interaction is needed for the conversion. Therefore no other exception handling is needed.

## 6.7. Logging
The logging is covered by the Console. The Console will log any warnings and errors detected while saving or opening the program.

## 6.8. Internationalisation
GUI and the function blocks abbriviation are in English. So are any needed information like the user manual and the readme files. For this reason the software can be used internationally.

## 6.9. Testability
The software is composed of different modules. These modules are tested separately. To receive an overview about the system tests the system test plan provides more information and the system test report contains all the results.
Both documents will be created in the future.

## 6.10. Availability
The software is realease under the MIT License. Some further consideraition regarding section 6.4. may take place in the future.

## 6.11 Dependencies
The Software requires the use of an exterinal JavaScript Library called [Cytoscape](https://js.cytoscape.org/) to aid in working graphical elements.