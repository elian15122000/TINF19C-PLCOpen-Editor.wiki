1. [Scope](#Scope)
2. [Definitions](#Definitions)
3. [Module Requirements](#ModuleRequirements)
    1. [User View](#UserView)
    2. [Requirements](#Requirements)
    3. [Module Context](#ModuleContext)
4. [Analysis](#Analysis)
5. Design
6. Implementation
    1. Risks
7. Module Test
    1. Component Testplan
    2. Component Testreport
8. Summary
9. Appendix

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
The module has the task to fulfill the requirements under /LF40/ and /LF70/ in the SRS. The following features are part of these requirements: 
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
