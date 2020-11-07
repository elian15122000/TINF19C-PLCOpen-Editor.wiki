### 1. Introduction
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

## 1.1. Glossar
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

### 3. Architectural Concepts
The System design will be based on the already exisiting [OpenPLC Editor](https://www.openplcproject.com/plcopen-editor/).

#### 3.1. Architectural Model

(INSERT IMAGE HERE)
The **Presentation Layer** consist of the GUI which contains all the components the user need to start editing their program.
These Components will be discussed in chapter 3.2.
The *Execution Layer* on the other hand handels the conversion between graphical element and XML code, while also keeping track of the XML file Version.

#### 3.2. Component diagram

(INSERT IMAGE HERE)



|  **Name** | **Layer**  | **Purpose**  | **Parent**  |
|---|---|---|---|
| GUI | Presentation | User interaction with the Software | None |
| Navigation Tree | Presentation  | Switch and Add Programs  | GUI  |
| Library FBs Tree | Presentation  | Add FBs to the program  | GUI  |
| Library FBs Tree | Presentation  | Add FBs to the program  | GUI  |
