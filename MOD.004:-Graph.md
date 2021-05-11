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


**Table of Revision**


| Author       |  Comment      |  Date        | Version|
|--------------|:-------------:|:------------:|:------:|
|Mouaz Tabboush|Updated Content|May 11, 2021  |1.0     |
|Elian Yildirim|Initial Version|April 27, 2021|0.1     |   

# <a name="Scope"></a>1. Scope
The Module Documentation (MOD) describes the architecture and the main features of the converter. It also describes the module test including the results. If there are some risks related to the module itself, they shall be noted and commented within this document. 
The graph is responsible for the processing and connections of the individual building blocks. It shall be able to create the program fundamentally via the UI. It's based on the library <a href="https://swimlane.github.io/ngx-graph/">ngx-graph</a> from Swimlane.

# <a name="Definitions"></a>2. Definitions
<b> View </b> Attribute to set the size of the edit area<br><br>
<b> Update </b> Attribute that handles the updates of the graph<br><br>
<b> Node </b> Attribute that enters the blocks into the graph<br><br>
<b> Edge </b> Attribute that enters the connections between the blocks into the graph<br><br>

# <a name="ModuleRequirements"></a>3. Module Requirements
## <a name="UserView"></a>3.1. User View
From the user's point of view, it should be possible to create different blocks. It should be possible to connect them. Each block should be editable individually, like its (including) connections, respectively edges. A block is a node and represents a function block.

## <a name="Requirements"></a>3.2. Requirements
The module has the task to fulfill the requirements under /LF60/ in the SRS. The following features are part of these requirements: 
1.	The user must be able to create new function blocks.  
2.	A function block should must have input and output pins
3.	The user must be able to connect inputs to outputs even if that would result in errors.

## <a name="ModuleContext"></a>3.3. Module Context
The graph is an important module, because otherwise the user cannot see and edit blocks. It lays the foundation for the creation and display of the programs. If this module did not exist, the user could neither see nor edit imported programs. The same applies to the creation of a new project or program. The graph is related to the editor and all the modules, as well as to import and export.


# <a name="Analysis"></a>4. Analysis
Nodes (function blocks) and Edges (connections or connecting lines) can be reloaded via a button in the graph. They are displayed alone. All nodes are rectangular and have an input and output pin. If a node is clicked, a selection list appears above the graph, which shows all existing connections of the selected node. This list can be edited so that any node can be connected to any existing node. If there are changes to a node or edge, the graph is updated without reloading the page.

# <a name="Design"></a>5. Design
The module consists of multiple classes, which all have their own responsibilities and shall be described below.<br><br>
<b>Class: Node</b><br>
The Node class is located in the Swimlane folder, which was installed into the node_modules by npm i ngx-graph. Here are all the fundamental data for a node such as variables and functions. Through this class a node can be customized and edited.
<br><br><b>Class: Edge</b><br>
The Edge class is located in the Swimlane folder, which was installed into the node_modules by npm i ngx-graph. Here are all the fundamental data for a node such as variables and functions. Through this class an edge can be customized and edited.
<br><br><b>Ng-Component: Graph</b><br>
The graph consists the nodes, edges and it's editing. These are specified as attributes in the HTML component <ngx-graph>, as are the edges (connections), the size of the editing window via the view attribute and an update function for the graph via the update attribute. A template in the HTML ensures the correct display of the nodes and also the correct differentiation when clicking on a node. If a node is clicked, the user gets a table with selection-lists, which contain the current edges (connections). These can be changed so that all nodes can be connected in any constellation. The functions for this are in the Typescript file of this component.


# <a name="Implementation"></a>6. Implementation
The implementation follows the design described in chapter 5. TypeScript was used as the programming language, as the module is in the context of an angular project. 
<br><br><b>Function: connect_pins(Node1ID, Node2ID, P1Key, P2Key): void</b><br>

<br><br><b>Function: remove_edge(edgeId): void</b><br>
 
<br><br><b>Function: change_edge_source(edgeId, event): void</b><br>

<br><br><b>Function: change_edge_target(edgeId, event): void</b><br>

## <a name="Risks"></a>6.1. Risks


# <a name="ModuleTest"></a>7. Module Test
## <a name="Testplan"></a>7.1. Component Testplan
| Test-ID  |   Feature ID  |  Test Specification |
|----------|:--------------|:-------------------:|
|          |               |                     |
|          |               |                     |

## <a name="Testreport"></a>7.2. Component Testreport


| Test-ID  |  Pass/Fall |  Test Observation | Date | Tester |
|----------|:----------:|:-----------------:|:----:|:------:|
|          |            |                   |      |        |
|          |            |                   |      |        |
# <a name="Summary"></a>8. Summary

# <a name="Appendix"></a>9. Appendix

