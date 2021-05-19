1. [Glossar](#Glossar)
2. [Introduction](#Introduction)
3. [Installation](#Installation)
4. [Navigator](#Navigator)
    1. [Usage](#Usage)
5. [Converter](#Converter)
    1. [Import](#Import)
    2. [Export](#Export)
6. [Editor](#Editor)
    1. [Adding a function block](#addFB)
    2. [Adding a variable](#addVar)
    3. [Adding connections](#addCon)
    4. [Further actions](#actions)

| Author | Comment | Date | Version|
|--------------|:-------------:|:------------:|:------:|
|Franziska Kopp|Create|May 13, 2021 |1.0 |
|Franziska Kopp|Revision of Chapter 4-6|May 18, 2021 |1.1 |
|Franziska Kopp|Revision of Chapter 4-6|May 19, 2021 |2.0 |


# <a name="Glossar"></a>1. Glossar
<b>FBD</b> Function Block Diagram <br><br>
<b>SFC</b> Sequential Function Chart <br><br>
<b>POU</b> Programming Organization Unit <br><br>
<b>FB</b> Function Blocks <br><br>
<b>XML</b> Extensible Markup Language <br><br>

# <a name="Introduction"></a>2. Introduction

The goal of this project is to develop a web version of the [OpenPLC-Editor](https://www.openplcproject.com/plcopen-editor/) that supports the Sequential Function Chart (SFC) and Function Block Diagram (FBD) languages. It is supposed to be an easy tool to create PLC programs without needing to install the software. 


# <a name="Installation"></a>3. Installation
**Installing NodeJs**<br>
In order to install Angular you need npm, which comes with NodeJs.
visit this [link](https://nodejs.org/en/download/) to download and install NodeJs

**Installing Angular**<br>
Now go to your terminal and install angular by entering the following:
```npm install -g @angular/cli```

**Installing dependencies**<br>
Navigate in the terminal into OpenPLC-UI in the terminal and enter
```npm i```
this should install all the packages needed for the project

**Testing the project**<br>
If all the dependancies are installed just navigate to OpenPLC-UI in the terminal and enter
```ng serve```
This will lunch a development serve on ```localhost://4200``` open that on your browser and you should be good to go

# <a name="Navigator"></a>4. Navigator
## <a name="Usage"></a>4.1. Usage
<br>
<br>
<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/NavigationBar.png">
<br>
<br>
There is a bar at the top of each (sub) page as you can see in the image above. On it there is a house icon for navigation back to the homepage. Next to the home button is an about button, which you can use to get to the about page, unless you are in the editor. 
In addition, you can always see the name of the project or product including version (currently PLCOpen-Editor 1.0) on the bar.
<br>
<br>
<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/homepage.png">
<br><br>
On the homepage you can click on three boxes that are shown in the picture above. By clicking on them you can create a new project, upload and open an existing project or access the user manual. If you decide to create a new project click the button 'New Project' and an input will open which you can see in the following picture.
<br><br>
<img height=200 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/NewProject.png">
<br><br>
Here you can enter the project name and then open it. If you decide to upload an existing project click the button 'Open Project'. Here you can upload a file to open it as you can see in the picture below.
<br><br>
<img height=200 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/OpenProject.png">
<br><br>
If a project is opened (either by creating a new one or uploading an existing one), you can see the overview of the different POUs (programs) of the project. 
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/pouOverview.png">
<br><br>
Here you can add a new POU, delete an existing POU and also export your project by clicking the button 'export'. Furthermore you can change to another project by clicking the button 'Open another project'. If you decide to add a new POU, you will be asked to enter a name, the type and the language of the POU. 
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/createPOU.png">
<br><br>
For a language you can choose between Sequential Function Chart (SFC) and Function Block Diagram (FBD). For a type only "program" is supported at the moment. To open a POU and therefore get to the editor you simply have to click on the name of the POU.

# <a name="Converter "></a>5. Converter 
## <a name="Import"></a>5.1. Import
Click on 'Open Project' on the homepage to upload an existing file as described in Chapter 4. [Navigator](#Navigator). Choose the file and click 'open'. By clicking this button the file gets imported. The POUs get read and appear in the POU list. Click then on a specific POU to load the POU and illustrate it on the editor. 

## <a name="Export"></a>5.2. Export
To export the xml file you will have to go back to the POU overview, where there is an export button. By clicking the button, the xml-file of the project gets exported.
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/Export.png">
<br><br>

# <a name="Editor"></a>6. Editor

## <a name="addFB"></a>6.1. Adding a function block
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/Library.png">
<br><br>
On the right side of the window there is a library where you can choose a function block that you want to add. By clicking 'add to the editor' it will appear on the left side in the editor. By using drag and drop you can move the position of the function block within the editor. An example of an added SR and RS block is shown in the picture below.
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/editor.png">
<br><br>

## <a name="addVar"></a>6.2. Adding a variable
<br><br>
<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/variables.png">
<br><br>
Click the '+'-button to declare a new variable. There you can set a name, a class, an IEC-address, an initial value, options and you may add a documentation. Note that the field documentation is not supported yet and will therefore not be saved to the xml-file! All other attributes will be saved to the xml file. The name will be the name of the variable. For the field class you may choose where the variable shall be created (e.g. local or external). The field type will be the type of the variable like for example a bollean or an integer. Moreover you can set the IEC-address of the variable and you may set an initial value. You can also delete variables by clicking the delete icon. To add a variable to the editor, you can click the button 'add variable'. 
<br><br>
<img height=300 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/addVariable.png">
<br><br>
Here you can choose the variable that you want to add, and you can choose the type of the variable (if it has an input, output or both) and if it shall be negated. By clicking the button 'add' the variable will appear on the editor. 

## <a name="addCon"></a>6.3. Adding connections
<br><br>
<img src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/connections.png">
<br><br>
Click on the element, you want to add a connection to. There will appear dropdown lists as shown in the image above, where you can choose what the input and output of a variable shall be connected with. Note that this feature is not implemented fully yet and bugs might appear.

## <a name="actions"></a>6.4. Further actions
While editing you can press the button with the save icon.
<br><br>
<img height=100 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/SaveToXML.png">
<br><br>
This button will cache your changes you made in the editor.
Furthermore there is a refresh icon next to the save button. 
<br><br>
<img height=100 src="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/Resources/update.png">
<br><br>
By clicking this button the chart will be updated.
