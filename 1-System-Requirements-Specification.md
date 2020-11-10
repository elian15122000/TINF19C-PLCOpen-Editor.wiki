### 1. Introduction
#### 1.1 Product Environment
#### 2.2 Use Cases
##### 1.2.1 <UC.001>: Create PLC program
##### 1.2.1 <UC.002>: Import file
##### 1.2.1 <UC.003>: Export as PLCopen or AML
### 2. Product Requirements	
#### 2.1 /LF10/GUI Components	
#### 2.2 /LF20/Navigation	
#### 2.3 /LF30/Editor		
#### 2.4 /LF40/File validation	
#### 2.5 /LF50/Variables	
#### 2.6 /LF60/Connections	
#### 2.7 /LF70/Plausibility check	
#### 2.8 /LF80/Exporter	
#### 2.9 /LF90/Error display	
##### 2.9.1 Errors	
##### 2.9.2 Warnings	
### 3. Non-functional Requirements	
#### 3.1 /NF10/Usability	
##### 3.1.1 <UC.001>: Create PLC program	
##### 3.1.2 <UC.002>: Import file	
##### 3.1.3 <UC.003>: Export as PLCopen XML or AML	
#### 3.2 /NF20/License	
#### 3.3 /NF30/System Environment	
### 4. Product Data	
#### 4.1 /LD10/PLC	
#### 4.2 /LD20/FB	
#### 4.3 /LD30/File types	
##### 4.3.1 PLCopen XML	
##### 4.3.2 AML	
### 5. References	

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
![](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/case_overview_diagram.png)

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