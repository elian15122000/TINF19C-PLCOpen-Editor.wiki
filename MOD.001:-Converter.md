1. [Scope](#Scope)
2. [Definitions](#Definitions)
3. [Module Requirements](#ModuleRequirements)
    1. [User View](#UserView)
    2. [Requirements](#Requirements)
    3. [Module Context](#ModuleContext)
4. [Analysis](#Analysis)
5. [Design](#Design)
6. [Implementation](#Implementation)
    1. [Risks](#Risks)
7. [Module Test](#ModuleTest)
    1. [Component Testplan](#Testplan)
    2. [Component Testreport](#Testreport)
8. [Summary](#Summary)
9. [Appendix](#Appendix)

| Author | Comment | Date | Version|
|--------------|:-------------:|:------------:|:------:|
|Leonie de Santis|Write Chapter 1-4|April 22, 2021 |0.1 |
|Franziska Kopp|Write Chapter 5+6|April 22, 2021|0.2 |
|Franziska Kopp, Leonie de Santis | Write Chapter 7 |  May 13, 2021 |0.3 |
|Franziska Kopp | Write Chapter 8+9 and add links |  May 14, 2021 |1.0 |

# <a name="Scope"></a>1. Scope
The Module Documentation (MOD) describes the architecture and the main features of the converter. It also describes the module test including the results. If there are some risks related to the module itself, they shall be noted and commented within this document. 
The converter is responsible for import and export. It shall be able to read XML files and convert them into graphical objects, and also create an XML file based on the displayed elements.  

# <a name="Definitions"></a>2. Definitions
<b>FBD</b> Function Block Diagram <br><br>
<b>SFC</b> Sequential Function Chart <br><br>
<b>LD</b> Ladder Diagram <br><br>
<b>POU</b> Programming Organization Unit <br><br>
<b>FB</b> Function Blocks <br><br>
<b>XML</b> Extensible Markup Language <br><br>
<b>XSD</b> XML Schema Definition <br><br>
<b>DOM</b> Document Object Model <br><br>

# <a name="ModuleRequirements"></a>3. Module Requirements
## <a name="UserView"></a>3.1. User View
From the user's perspective, the module should allow uploading an XML file. The converter has to contain the functionality to read the uploaded file and convert it into objects that can be displayed graphically in the editor.  
Additionally it should be possible to export the program. For this the converter should generate an XML file that contains the information of the PLC project. The XML schema of PLC Open is used to generate the XML file, to be able to exchange the program between development environments 

## <a name="Requirements"></a>3.2. Requirements
The module has the task to fulfill the requirements under [/LF40/](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation) and [/LF80](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#28-lf80exporter) in the SRS. The following features are part of these requirements: 
1.	The user must be able to upload a file.  
2.	It is required to check if the imported file is convertible. In case of violation, an error message is displayed and the user is asked to import a new file. If the file is valid, it can be imported. 
3.	The imported file must be converted to an object that is easy to use with Angular and suitable for graphical representation. 
4.	The exporter should save the created PLC program as PLCopen XML or AML file. If an error occurs, a corresponding error message should be displayed. If the export was completed successfully, the web application can be closed or continued.  
5.	The generated XML file has to be based on the XML schema of PLCOpen, so it can be exchanged between the development environments. 


## <a name="ModuleContext"></a>3.3. Module Context
The converter is an important module, because users would not be able to upload or save projects without it.  
It provides the relevant information to the editor to display the PLC blocks. In addition, the changes that the user makes in the editor must be saved. The edited information in the objects also has to be updated in the XML. As a result, the XML should be updated with every change to avoid losing any information. If the user wants to export his program, the XML of the POUs are merged into one XML and can be saved. 
The information has to be updated constantly, so the converter is in permanent exchange with the editor. Therefore, the converter is active during the entire runtime of the graphical user interface. The Converter module interacts directly or indirectly with the other modules. 


# <a name="Analysis"></a>4. Analysis
The converter is triggered when the user uploads a file. Before the import starts, it must be verified that the file is an XML file and convertible. For the conversion to work successfully, the imported file must comply with PLCOpen's XML schema. 
The main task is to convert the XML into objects that represent the graphical blocks. The blocks are divided into categories: FBD Objects, SFC Objects, LD Objects and Common Objects.  The challenge is to find the building blocks with their associated information and store them as objects. The DOM parser is used for the conversion. The specification in the XSD file is used to find the concrete information. For the conversion the DOM parser is used. 
To ensure that the values in the XML are always up-to-date, the changes to the graphic objects must be transferred directly into the XML. This requires functionalities in the converter that update the information in the XML with every change. In this way, no changes will be lost. 
A further task of the module is the export. For this the graphical objects have to be converted back into an XML file. Each object has an XML, which are merged into one XML file. The XML is generated according to the XML specification. The file can be exported.

# <a name="Design"></a>5. Design
The module consists of multiple classes, which all have their own responsibilities and shall be described below.<br><br>
<b>Class: ImportService</b><br>
The class ImportService is located at [./SOURCE/src/app/services/import.service.ts.](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/SOURCE/src/app/services/import.service.ts) It is responsible for importing an uploaded xml-file. The upload of the file is executed in a fileUpload-method by a FileReader. The import of the file is executed in a method named uploadProject. Therefore, the uploaded xml-file is parsed into a DOM, so that the xml-file can be easily split into individual pous. Afterwards the pous are split into a fileHeader, a contentHeader and instances. All this information is pushed into another class called ProjectService, where the xml-file of the project will be stored and exported if needed. 
<br><br><b>Directory: Models </b><br>
Models is a directory which is located at [./SOURCE/src/app/models](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/tree/master/SOURCE/src/app/models). It contains several classes of the different objects. These are grouped into further directories called commonObjects, fbdObjects, ldObjects and sfcObjects. So each object existing in the languages FBD and SFC is represented by its own class. In each class there are all properties, that are required for the correspondent objects to be able to illustrate them.  For example the object Jump has the properties localId, height, width, label, position and connectionPointIn. In the constructor of the class the required information of the imported xml-file is read. This action is executed by methods like getElementsByTagName and getAttribute. The information of the xml-file is furthermore transferred into a variable of type Node. This is necessary to be able to illustrate the object. In case there isn’t an imported xml-file, so if a new project is created, a xml-file will be created in the constructor. The created xml-file is then parsed into a DOM and stored in a variable. Moreover these classes contain methods to change attributes of a imported xml-file. 
<br><br><b>Directory: EditorService</b><br>
The EditorService is located at [./SOURCE/src/app/services/editor.service.ts](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/SOURCE/src/app/services/editor.service.ts). One task of this class is to load the information of the different objects of the pou that is selected into variables. Moreover it contains a method to create a new block and add it to the objectsList and to the nodesList. This method also pushes the xml of the new function block into the xml of the pou.

# <a name="Implementation"></a>6. Implementation
The implementation follows the design described in chapter 5. TypeScript was used as the programming language, as the module is in the context of an angular project. 
<br><br><b>Class: ImportService</b><br>
As described in chapter 5 the class ImportService consists of two methods. One of them is fileUpload(event: Event): void. The parameter of this method is the event, which is triggered, when a file is uploaded by the file upload button that is implemented in the html file. The uploaded file is then written into a variable named xmlFile. Furthermore the method uploadProject(): void is called in this method, which shall be explained next. 
The method uploadProject():void does not have any parameters. It uses the variable xmlFile, which is declared in the class and written in the method fileUpload. As described in chapter 5 the variable xmlFile is parsed into a DOM by the DOMParser class and afterwards get split into the different parts, which then get pushed into lists of the class ProjectService. In here there is also a method called exportProject(): void, which will export the stored xml-file.
<br><br><b>Directory: Models </b><br>
All of the classes in the Models directory follow the same structure. They all have a method, which in most cases is called createXML(): void. It does not have any parameters. It creates a string containing default values of a xml of the specific object. This string gets parsed into a DOM by the class DOMParser and gets then written into the variable xml. This method gets called if the transferred xml-file in the constructor is empty. If the xml-file is not empty, all information of the xml-file gets read and written into the properties of the class. Moreover all classes of the Models directory contain the methods updatePosition(xPos: number, yPos: number): void and updateAttributes(localId: number, label: string): void. These method change the variables in the xml, that are transferred by the parameteres of the method. Objects that contain the variable ConnectionPointIn also have a method to change its refID. This method is called change_refid(newRef): void, whereas the parameter is the new value of the attribute refID.
<br><br><b>Directory: EditorService </b><br>
The class EditorService consists of two main methods. One of them is called loadPou(pou: any): void. As a parameter the xml of a pou is transferred. As described in Chapter 5 this method loads the information of the different objects of this transferred pou and pushes it into lists. Another method of this class is called addFB(fbXml: any): void. The parameter is the xml of the new block. It creates a new function block and pushes it into a objectList and into a nodeList. Moreover it pushes the xml of the new function block into the xml of the pou.

## <a name="Risks"></a>6.1. Risks
The module is one of the most important parts of the PLCOpen-Editor, as errors in this module will lead to the inability of working with an imported file on the one hand and saving/ exporting a project on the other hand. So handling the risk of this module is very important. If the import or export is not working, it is important to provide an accurate error message to the user, so that he or she can adjust the problem. However, to avoid an error it is important to test the converter carefully. 

# <a name="ModuleTest"></a>7. Module Test
## <a name="Testplan"></a>7.1. Component Testplan
| Test-ID  |   Feature ID  |  Test Specification |
|----------|:--------------|:--------------------|
| [TC-003-1](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS3_1) |       [LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation)        |     This test is done from a black-box-view. This test verifies that empty files cannot be imported.                |
| [TC-003-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_2)   |    [LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation)           |            This test ist done from a black-box-view. This test verifies that corrupt files cannot be imported.    |
| [TC-003-3](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_3) | [LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation), [LF80](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#28-lf80exporter) | This test is done from a black-box-view. This test verifies that a exported file can be opened in other development environments.  |
| [TC-003-4](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_4)   | [LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation) |  This test ist done from a black-box-view. This test verifies that valid files can be imported and get converted to TypeScript Objects. |


# <a name="Testreport"></a>7.2. Component Testreport


| Test-ID  |  Pass/Fail |  Test Observation | Date | Tester |
|----------|:----------:|:-----------------|:----:|:------:|
| [TC-003-1](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS3_1) |    PASS        |               |  11.05.2021    |   Leonie de Santis, Franziska Kopp     |
| [TC-003-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_2) |       FAIL     |     If the syntax of the xml-file is corrupt the program will answer with an error message. But if the xml-file doesn't follow the xsd-schema, there is no error message and the test fails.   |   11.05.2021   |   Leonie de Santis, Franziska Kopp  |  
|[TC-003-3](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_3) |  PASS | | 07.05.2021   |  Leonie de Santis, Franziska Kopp
|[TC-003-4](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_4) |  PASS | | 07.05.2021   |  Leonie de Santis, Franziska Kopp

# <a name="Summary"></a>8. Summary
This module is responsible for converting an imported xml-file into variables, so that the program is able to work with it. It changes attributes of the xml and stores it into a service. The stored xml-file can then be exported. 

# <a name="Appendix"></a>9. Appendix
## 9.1. References
[STP](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan)
## 9.2. Module Test Cases 
### <a name="TS3_1">9.2.1 Results of Testcase <[TC-003-1](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS3_1): Import empty file>

| Testcase ID  |    [TC-003-1](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS3_1)   | 
|----------|:-------------------|
|Testcase Name|Import empty file|
|Req.-ID|[LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation)|
|Test Setup|emptyXML.xml is uses as test file|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:-----|
| 1 |Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser on localhost:4200|
| 2 | Click on button "Open Project"| Modal opens up with file upload and submit| Modal opens as expected|
| 3 | Upload the empty xml-file and submit| Alert opens up and redirects to the homepage| Alert with "The uploaded file is empty or corrupted! Please upload another file." appers and redirects the user to the homepage|

<b>Tester: </b>Leonie de Santis / Franziska Kopp<br><br>
<b>Date: </b>11.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS3_2">9.2.2 Results of Testcase <[TC-003-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_2): Import corrupted file>

| Testcase ID  |    [TC-003-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_2)  | 
|----------|:-------------------|
|Testcase Name|Import corrupted file|
|Req.-ID|[LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation)|
|Test Setup|corruptedXML.xml is used as test file|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:-----|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200| Homepage opens up and all components can be seen| Homepage opens up and all components can be seen |
| 2 | Click on button "Open project"| Modal opens up with file upload and submit button| Modal opens as expected|
| 3 | Select a corrupted xml-file and submit| An alert opens up, that the xml might be corrupted and redirects to the homepage|If the syntax of the xml-file is corrupted the program will answer with an error message. But if the xml-file doesn't follow the xsd-schema, there is no error message and the test fails. |

<b>Tester: </b>Leonie de Santis / Franziska Kopp<br><br>
<b>Date: </b>11.05.2020<br><br>
<b>Testcase result: </b>FAIL

<hr>

### <a name="TS3_3">9.2.3 Results of Testcase <[TC-003-3](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_3):  Exchange between development environments>

| Testcase ID  |    [TC-003-3](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_3)  | 
|----------|:-------------------|
|Testcase Name| Exchange between development environments|
|Req.-ID|[LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation), [LF80](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#28-lf80exporter)|
|Test Setup | plc.xml|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:-----|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200| Homepage opens up and all components can be seen|Homepage opens up and all components can be seen|
| 2 | Click on button "Open project"| Modal opens up with file upload and submit button| Modal opens as expected|
| 3 | Select a valid xml-file and submit| Project overview opens up|Project overview opens as expected and shows the list of pous|
| 4 | Click on button "Export"| xml-file gets exported| xml-file gets exported|
| 5 | Import this xml-file in another development environment |The programm is importable| The program was able to load and display the elements|

<b>Tester: </b>Leonie de Santis / Franziska Kopp<br><br>
<b>Date: </b>07.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS3_4">9.2.4 Results of Testcase <[TC-003-4](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_4): Import valid file>

| Testcase ID  |    [TC-003-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS3_2)   | 
|----------|:-------------------|
|Testcase Name|Import valid file|
|Req.-ID|[LF40](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#24-lf40file-validation)|
|Test Setup|plc.xml is used as test file|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:-----|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200| Homepage opens up and all components can be seen| Homepage opens up and all components can be seen |
| 2 | Click on button "Open project"| Modal opens up with file upload and submit button| Modal opens as expected|
| 3 | Select a valid xml-file and submit| Project overview opens up|Project overview opens as expected and shows the list of pous |

<b>Tester: </b>Leonie de Santis / Franziska Kopp<br><br>
<b>Date: </b>11.05.2020<br><br>
<b>Testcase result: </b>PASS
