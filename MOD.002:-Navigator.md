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
The Navigator is permanently used by the user. As mentioned in the previous sections, he can navigate through it on the page, create and open projects. The navigator also takes the user to the editor and back to the homepage. For this purpose, various Angular components including Routes were created, from which the functionality of the Navigator emerges. Components, in which the navigator accesses, are the component for the homepage, the one for the about page, the one for the user manual page, the one for the project overview and the one for the editor. Through the routes, which are defined in the typescript file app-routing.module.ts, the navigator can assign and handle the correct links to the respective components in the frontend, e.g. through an href attribute or a routerLink attribute. 
The navigation bar is also a separate component that has been inserted into all other components concerned, so that programming effort is saved and clarity is guaranteed. 

# <a name="Design"></a>5. Design
<b>Div-Container: Card</b><br>
The Card div container is located in the OpenPLC-UI/src/app/homepage folder in the home.component.html file. It is responsible for navigation to a new project, opening a project and the user manual and defines their frames and buttons for redirection. Accordingly, it appears three times in total. The design of the map (previously also called box) and its content for buttons and labels is based on the CSS framework Bootstrap (Verision 4.3.1). Also, a hover effect for the map was added manually. If the button on the Open Project or Create Project card is pressed, a Bootstrap modal appears with all the other forms needed to proceed. Again, attention has been paid to the design so that it is consistent and uncluttered. The modal can also be closed, which takes you back to the homepage. All the above functions and components are responsive. For this, the correct use of rows and cols of Bootstrap was already enough.

<b>Angular Component: Navigation</b><br>
The Navigation Bar (Angular component) is located in the OpenPLC-UI/src/app/navigation folder and has a plain gray color. It is also based on Bootstrap. Since the responsive variant did not fit the design of the page here, a second Navigation Bar was added, which is only displayed from a window width of less than 800 pixels. The customized navigation bar has a pop-up menu, which is especially suitable for devices with a small resolution. The colors and links have not been changed. If the window width is greater than 800 pixels, it is no longer displayed, but the normal Navigation Bar is. For these conditions media queries were built into the CSS code of the component. In general, the Navigation Bar can be used to go back to the Home page or to go to the About page. It is visible in all components and pages at the top. An exception is the editor, from which you can only go back to the home page. Here the link to the About page 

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

