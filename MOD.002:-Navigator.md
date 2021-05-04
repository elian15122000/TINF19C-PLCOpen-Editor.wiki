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

# <a name="Scope"></a>1. Scope
The Module Documentation (MOD) describes the architecture and the main features of the converter. It also describes the module test including the results. If there are some risks related to the module itself, they shall be noted and commented within this document.<br>
The navigator includes a gray bar with links to the Home and About pages, which can be found on every subpage. In addition, on the Home page there are three large boxes through which you can create a new project, open it or read the User Manual. 


# <a name="Definitions"></a>2. Definitions
<b> Home </b> Homepage, user starts here at first<br><br>
<b> About </b> About page, where the user finds all information about the project<br><br>
<b> New project </b> Button / Box to create new project<br><br>
<b> Open project </b> Button / Box to open existing project (saved on user's computer)<br><br>
<b> Project overview </b> Overview page, where a project is displayed within all its programs<br><br>
<b> User manual </b> User manual page, where the user is informed about all functionalities<br><br>
<b> Navigation bar </b> navigation bar on top of every site, with reference to home- and about-page<br><br>

# <a name="ModuleRequirements"></a>3. Module Requirements
## <a name="UserView"></a>3.1. User View
From the user's point of view, there is a bar at the top of each (sub) page. This is gray and continuous. On it there is a house icon for navigation back to the home page. You can also use the bar to get to the about page, unless you are in the editor. There the user can use the navigation bar to get back to the home page.<br>
In addition, the user always sees the name of the project or product including version (currently PLCOpen-Editor 1.0) on the bar. Furthermore the user can click on three boxes on the home page, which have a light gray background and a hover effect. Through them he can create a project, open it or access the user manual. If a project is opened, the user can see the overview with the different POUs (programs). He can then view them in the editor and also delete individual POUs before being redirected to the editor.<br>
The design and the colors were chosen to create a simple design and only the important functions are highlighted in blue or red. The user can also access the editor from any mobile device, as it is completely responsive.

## <a name="Requirements"></a>3.2. Requirements
The module has the task to fulfill the requirements under /LF10/ and /LF20/ in the SRS. The following features are part of these requirements: 
1. User can navigate through the complete page
2. User can navigate through entire project.
3. User can see overview of project and programs.
4. User can create new programs.
5. User can switch between editing different programs.
6. User can create or load project from homepage.
7. When program is selected from project, user is redirected to editor and can edit program.

## <a name="ModuleContext"></a>3.3. Module Context
The navigator and the boxes for the projects are the most important components of the GUI, because the user could not do anything without them. They create clarity and help the user to be able to edit or create his programs.


# <a name="Analysis"></a>4. Analysis
Nodes (function blocks) and Edges (connections or connecting lines) can be reloaded via a button in the graph. They are displayed alone. All nodes are rectangular and have an input and output pin. If a node is clicked, a selection list appears above the graph, which shows all existing connections of the selected node. This list can be edited so that any node can be connected to any existing node. If there are changes to a node or edge, the graph is updated without reloading the page.

# <a name="Design"></a>5. Design


# <a name="Implementation"></a>6. Implementation
The implementation follows the design described in chapter 5. TypeScript was used as the programming language, as the module is in the context of an angular project. 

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

