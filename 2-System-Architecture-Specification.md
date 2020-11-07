### 1. Introduction [[my internal link|internal-ref]]
   #### 1.1. Glossar
### 2. System Overview
   #### 2.1. System Environment
   #### 2.2. Software Environment
   #### 2.3. Quality Goals
### 3. Architectural Concept
   #### 3.1. Architectural Model
   #### 3.2. Component diagram
### 4. System design
### 5. Subsystemspecification
   #### 5.1. <MOD.001>: GUI
   #### 5.2. <MOD.002>: Command Line Tool
   #### 5.3. <MOD.003>: Filesystem
### 6. Technical Concepts
   #### 6.1. Persistence
   #### 6.2. User Interface
   #### 6.3. Ergonomics
   #### 6.4. Communication with other IT Systems
   #### 6.5. Deployment
   #### 6.6. Data Validation
   #### 6.7. Exception Handling
   #### 6.8. Logging
   #### 6.9. Internationalisation
   #### 6.10. Testability
   #### 6.11. Availability

***

# 1. Introduction
This document provides a high-level overview and explains the architecture of the PLC Editor as a Web Application
The SAS defines the architectural concept, the system design, supported modules and the technical concepts.

## i. Glossar
* **PLC** – Programmable Logic Controller
* **XML** – Extensible Markup Language, a file-format used to transfer data
* **SFC** - Sequence Flow Chart
* **FBD** - Function Block Diagramm
* **POU** - Project Organization Unit(s) contained inside the XML file. 
* **JS** - JavaScript


# 2. System Overview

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

## i. System Enviroment
To use the system a Web browser is needed on the client machine. It is yet to be considered whether the server will be hosted locally or on a cloud.

## ii. Software Enviroment
The System will be developed using Angular 10 for the client code and Node.js for the server. The technology that will be used for the backend might be reconsidered in the future.

## iii. Quality Goals
