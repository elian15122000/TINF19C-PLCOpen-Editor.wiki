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


**Table of Revision**


| Author       |  Comment      |  Date        | Version|
|--------------|:-------------:|:------------:|:------:|
|Elian Yildirim|Initial Version|April 27, 2021|0.1     |
|Mouaz Tabboush|Updated Content|May 11, 2021  |1.0     |   
|Mouaz Tabboush|finished testcases and summary|May 11, 2021  |1.1     |   

# <a name="Scope"></a>1. Scope
The Module Documentation (MOD) describes the architecture and the main features a Module. If there are some risks related to the module itself, they shall be noted and commented within this document.
The Editor Module is responsible for the processing and connections of the individual building blocks. It shall be able to create the program fundamentally via the UI. It's based on the library <a href="https://swimlane.github.io/ngx-graph/">ngx-graph</a> from Swimlane.


You can find the code for the module [Here.](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/SOURCE/src/app/graph/graph.component.ts)

# <a name="Definitions"></a>2. Definitions
<b> POU </b> Program Organization Unit. A PLC Project is made of many POUs<br><br>
<b> Update </b> Attribute needed to pass updates to the ngx-graph<br><br>
<b> Nodes </b>List of all objects rendered on the graph. Must be passed to ngx-graph to be rendered.<br><br>
<b> Edges </b>List of all connections between objects on the graph. Musst passed to ngx-graph to be rendered.<br><br>

# <a name="ModuleRequirements"></a>3. Module Requirements
## <a name="UserView"></a>3.1. User View
From the user's point of view, it should be possible to create different blocks. It should be possible to connect them. Each block should be editable individually, like its (including) connections, respectively edges. A block is a node and represents a function block.

## <a name="Requirements"></a>3.2. Requirements
The module has the task to fulfill the requirements under /LF60/ in the SRS. The following features are part of these requirements: 
1.	The user must be able to add new function block from the library.  
2.	A function block should should show it’s input and output connection points
3.	The user must be able to connect inputs to outputs even if that would result in logical errors. (part of the xml standard)

## <a name="ModuleContext"></a>3.3. Module Context
The graph is the module that allows the user to edit programs. It lays the foundation for the creation and displays of the content of a plc program.
If this module did not exist, the user could neither see nor edit imported programs. The same applies to the creation of a new project or program. The graph is related to the editor and all the modules, as well as to import and export.


# <a name="Analysis"></a>4. Analysis
After loading data from the xml, the editor creates a list of nodes and edges to pass to the graph to render.
Because the graph is static and can be changed dynamically on the client side, the user has to send information to the server each time if they want to change the graph.
This applies when adding new blocks or connecting blocks.
Nodes (function blocks) and Edges (connections or connecting lines) are rendered on the graph area.
All nodes currently are displayed as white rectangles with the content of the label written on top of the rectangle.
If a node is clicked, a selection list appears above the graph, which shows all existing connections of the selected node. 
Using a drop-down functionality, the user can send information about which pins to connect.
When changing connections, the graph is updated to render the newly added edges.

It’s also possible to add variables and function blocks. When clicking on the button to add something to the graph. The graph is updated to show the newly added content.

To save changes the user has to click on the save button with floppy disk icon.

If the user wishes update the graph for any reason, they can click on the refresh button with the refresh icon.

# <a name="Design"></a>5. Design
The module consists of multiple classes, which all have their own responsibilities and shall be described below.<br><br>
<b>Interface: PLCNode</b><br>
The PLCNode Interface is an extention of the Node Interface from the NGX-Graph Library from Swimlane. It is located in the Models folder. Here are all the fundamental data for a node such as variables and functions. Through this class a node can be customized and edited.
It has the following attributes:
•	
<br><br><b>Class: Edge</b><br>
The Edge class is located in the Swimlane folder, which was installed into the node_modules by npm i ngx-graph. Here are all the fundamental data for a node such as variables and functions. Through this class an edge can be customized and edited.
<br><br><b>Ng-Component: Graph</b><br>
The graph consists the nodes, edges and it's editing. These are specified as attributes in the HTML component <ngx-graph>, as are the edges (connections), the size of the editing window via the view attribute and an update function for the graph via the update attribute. A template in the HTML ensures the correct display of the nodes and also the correct differentiation when clicking on a node. If a node is clicked, the user gets a table with selection-lists, which contain the current edges (connections). These can be changed so that all nodes can be connected in any constellation. The functions for this are in the Typescript file of this component.


# <a name="Implementation"></a>6. Implementation
The implementation follows the design described in chapter 5. TypeScript was used as the programming language, as the module is in the context of an angular project. 
<br><br><b>6.1. Function: connect_points(sourcePoint, targetPoint): void void</b><br>
This function takes two connection points that shall be connected.
The function runs a couple of checks to make sure that the connection is a valid one.

Following checks are performed:
- Check if the sourcepoint is the same as targetPoint -> invalid
- Check if the sourcePoint is the same type as targetPoint -> invalid
- Check if the sourcePoint has the same parent as targetPoint -> invalid
- Check if the sourcePoint or targetPoint are connected -> ignore
- Check if the sourcePoint or targetPoint are connected to other Points -> cut the old connection

After all the Checks are performed the two points are connected

<br><br><b>6.2. Function: updateChart(): void </b><br>
Whenever a change is to be made on the content of the graph, this function has to be called, otherwise the graph doesn't update.

<br><br><b>6.3. Function: add_edge(sourceId, targetId): string </b><br>
To add a edge to edges passed to the graph, this function is called.
the sourceId and targetId are the Ids for the nodes that are to be connected

<br><br><b>6.4. Function: remove_edge(edgeId): void</b><br>
This function removes an edge from the list of edges passed to the ngx-component.
When a edge is removed from the list, it's not rendered anymore on the graph

<br><br><b>6.5. Function: set_selected_node(node: PLCNode): void</b><br>
When clicking a node in the editor, this function is called to change the variable selectedNode to match the passed node from the html component.

<br><br><b>6.6. Function: get_related_edges(nodeId): any </b><br>
This function loop through the edges list and returns a list of all edges that has the passed nodeId as source or as target.


<br><br><b>6.7. Function: save(): void</b><br>
This function calls the save_to_xml function from the editorService which converts all the program date into xml and saves it to the current project

<br><br><b>6.8. Function: add_variable(form)</b><br>
When the user adds a new variable they have to fill a form about the information of the variable. this form is passed an proccessed to add the variable with the selected options.



## <a name="Risks"></a>6.1. Risks
If the editor stopped working, this means that the programs is rendered useless.
The following problems could arrise with the editor.

- Changes made are not saved.<br>
- Loaded Program is not displayed correctly <br>
- Inability to edit any programs <br>


# <a name="ModuleTest"></a>7. Module Test
## <a name="Testplan"></a>7.1. Component Testplan
| Test-ID  |   Feature ID  |  Test Specification |
|----------|:--------------|:-------------------:|
|TC-002-1  |   LF30, LF50   |Variable names can't be empty|
|TC-002-2  |    LF30, LF50  |Variable names passed, should not have escapeable symbols |
|TC-002-3  |   LF30, LF60   |It should not be possible to connect pins of the same type|

## <a name="Testreport"></a>7.2. Component Testreport


| Test-ID  |  Pass/Fall |  Test Observation | Date | Tester |
|----------|:----------:|:-----------------:|:----:|:------:|
| [TC-002-01](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS2_1)|     Pass    |    NONE NEEDED               |      |     MOUAZ TABBOUSH   |
|[TC-002-2](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS2_2) |     FAIL   |      [Issue](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/issues/63)      |      |      MOUAZ TABBOUSH  |
|[TC-002-3](https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS2_3) |     PASS   |      NONE NEEDED             |      |      MOUAZ TABBOUSH  |

# <a name="Summary"></a>8. Summary

This Module utilitzes the Ngx-Graph library to render data from the imported XML file.
In addition it allows the user to edit the data imported to create new programs or extend existing ones.
The Module is can be improved further in terms of usability and functionality.
The Module also still has alot of bugs and testcases to fix.

