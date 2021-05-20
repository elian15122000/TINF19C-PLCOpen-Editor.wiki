1. [Scope](#Scope)
2. [Definitions](#Definitions)
3. [Module Requirements](#ModuleRequirements)
    1. [User View](#UserView)
    2. [Requirements](#Requirements)
    3. [Module Context](#ModuleContext)
4. [Analysis](#Analysis)
5. [Design](#Design)
6. [Implementation](#Implementation)
7. [Module Test](#ModuleTest)
    1. [Component Testplan](#Testplan)
    2. [Component Testreport](#Testreport)
8. [Summary](#Summary)
9. [Appendix](#Appendix)
    1. [Module Test Cases](#TestCases)
        1. [Results of Testcase <TC-001-1: Create new project>](#TS1_1)  
        2. [Results of Testcase <TC-001-2: Open project>](#TS1_2)
        3. [Results of Testcase <TC-001-3: Routes>](#TS1_3)
        4. [Results of Testcase <TC-001-4: Refresh page while working on project>](#TS1_4)
        5. [Results of Testcase <TC-001-5: Delete POU by mistake>](#TS1_5)
        6. [Results of Testcase <TC-001-6: Load path that doesn't exist>](#TS1_6)

| Author | Comment | Date | Version|
|--------------|:-------------:|:------------:|:------:|
|Elian Yildirim|Write Chapter 1-5|May 05, 2021 |0.1 |
|Elian Yildirim | Write Chapter 6-9 |  May 13, 2021 |1.0 |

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
The module has the task to fulfill the requirements under <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">/LF10/</a> and <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#22-lf20navigation">/LF20/</a> in the SRS. The following features are part of these requirements: 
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
The Card div container is located in the <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/tree/master/SOURCE/src/app/homepage">SOURCE/src/app/homepage</a> folder in the home.component.html file. It is responsible for navigation to a new project, opening a project and the user manual and defines their frames and buttons for redirection. Accordingly, it appears three times in total. The design of the map (previously also called box) and its content for buttons and labels is based on the CSS framework Bootstrap (Verision 4.3.1). Also, a hover effect for the map was added manually. If the button on the Open Project or Create Project card is pressed, a Bootstrap modal appears with all the other forms needed to proceed. Again, attention has been paid to the design so that it is consistent and uncluttered. The modal can also be closed, which takes you back to the homepage. All the above functions and components are responsive. For this, the correct use of rows and cols of Bootstrap was already enough.

<b>Angular Component: Navigation</b><br>
The Navigation Bar (Angular component) is located in the <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/tree/master/SOURCE/src/app/navigation">SOURCE/src/app/navigation</a> folder and has a plain gray color. It is also based on Bootstrap. Since the responsive variant did not fit the design of the page here, a second Navigation Bar was added, which is only displayed from a window width of less than 800 pixels. The customized navigation bar has a pop-up menu, which is especially suitable for devices with a small resolution. The colors and links have not been changed. If the window width is greater than 800 pixels, it is no longer displayed, but the normal Navigation Bar is. For these conditions media queries were built into the CSS code of the component. In general, the Navigation Bar can be used to go back to the Home page or to go to the About page. It is visible in all components and pages at the top. An exception is the editor, from which you can only go back to the home page. Here the link to the About page 

# <a name="Implementation"></a>6. Implementation
The implementation follows the design described in chapter 5. TypeScript was used for the routes, HTML, Bootstrap and CSS were used for the design and input. For the homepage, the class "card" from bootstrap was used to design the three cards for "open project", "create new project" and "user manual". Also, the modals that open up by clicking for example on "create new project" or "open project" are based on bootstrap. The whole structure is based on bootstrap's rows and cols so that the website is responsive, like the navigation bar. The navigation bar displays in relation to the browser window width the kind of the navigation with the help of media queries in the navigation component.


# <a name="ModuleTest"></a>7. Module Test
## <a name="Testplan"></a>7.1. Component Testplan
| Test-ID  |   Feature ID  |  Test Specification |
|----------|:--------------|:--------------------|
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_1">TC-001-1</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a> | This test is done from a black-box-view. This test verifies that new projects can be created |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_2">TC-001-2</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a> | This test is done from a black-box-view. This test verifies that existing projects can be opened |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_3">TC-001-3</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a> | This test is done from a black-box-view. This test verifies that it's always possible to navigate back to the homepage |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_4">TC-001-4</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a> | This test is done from a black-box-view. This test verifies that it's not possible to directly refresh the page while working on project |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_5">TC-001-5</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a> | This test is done from a black-box-view. This test verifies that it's not possible to delete a POU directly by mistake |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_6">TC-001-6</a>  | <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#22-lf20navigation">LF20</a> | This test is done from a black-box-view. This test verifies that it's not possible to open not existing link |

## <a name="Testreport"></a>7.2. Component Testreport


| Test-ID  |  Pass/Fail |  Test Observation | Date | Tester |
|----------|:-----------|:------------------|:-----|:------|
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_1">TC-001-1</a> | PASS |                   | 02.05.2021 | Elian Yildirim |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_2">TC-001-2</a> | PASS |                   | 02.05.2021 | Elian Yildirim |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_3">TC-001-3</a> | PASS |                   | 02.05.2021 | Elian Yildirim |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_4">TC-001-4</a> | PASS |                   | 02.05.2021 | Elian Yildirim |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_5">TC-001-5</a> | PASS |                   | 02.05.2021 | Elian Yildirim |
| <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/5.-Systemtesreport#TS1_6">TC-001-6</a> | PASS |                   | 12.05.2021 | Leonie de Santis |

# <a name="Summary"></a>8. Summary
The Navigator provides the framework for the entire application and ensures that it has a regulated and clear structure. All tests have been passed, so the Navigator fulfills all its functions completely.

# <a name="Appendix"></a>9. Appendix

Reference: <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan">TINF19C PLCOpen-Editor STP</a>

## <a href="TestCases"></a> 9.1 Module Test Cases

### <a name="TS1_1">9.1.1 Results of Testcase <TC-001-1: Create new project>
| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_1">TC-001-1</a>   | 
|----------|:-------------------|
|Testcase Name|Create new project|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a>|
|Test Setup|No test file needed|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result| Actual result |
|----------|:-------------------|:----------|:--------|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen | Homepage opens up on localhost:4200 in browser |
| 2 | Click on button "create new project" | Modal opens up with input for project name and submit button | Modal opens up with input and button |
| 3 | Fill in project name and submit | Project overview opens up with given name and button for adding POU | Project overview with inputted name opens up |
| 4 | Add POU | Modal opens up with settings for new POU (form) | Modal with settings for POU open up |
| 5 | Click added POU | Editor opens up | Editor opens up |

<b>Tester: </b>Elian Yildirim<br><br>
<b>Date: </b>02.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS1_2">9.1.2 Results of Testcase <TC-001-2: Open project>
| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_2">TC-001-2</a>   | 
|----------|:-------------------|
|Testcase Name|Open project|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a>|
|Test Setup|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/blob/master/SOURCE/src/assets/plc_valid.xml">plc_valid.xml</a> is used as test file|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:---------|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser on localhost:4200|
| 2 | Click on button "open new project" | Modal opens up with file upload for existing project (XML-format) and submit button |Modal opes up and file can be selected from system to upload and submitted with button|
| 3 | Submit | Project overview opens up with name of opened project, existing POUs (clickable for editing) and button for adding POUs |Project overview opens up with four POUs and name of project|
| 4 | Click POU | Redirect to editor |Editor opens up (and function blocks of POU can be seen / edited)|

<b>Tester: </b>Elian Yildirim<br><br>
<b>Date: </b>02.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS1_3">9.1.3 Results of Testcase <TC-001-3: Routes>

| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_3">TC-001-3</a>  | 
|----------|:-------------------|
|Testcase Name|Routes|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a>|
|Test Setup|No test file needed|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:----|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser on localhost:4200|
| 2 | Go to new page by opening or creating new project | New page opens up |Project overview opens up after creating new project|
| 3 | Click home icon on navigation bar | Homepage appears |Homepage opens up (navigates back to home)|
| 4 | Click 'about' on navigation bar | About page appears |About page opens up |
| 5 | Click home icon on navigation bar | Homepage appears |Homepage opens up again|
| 6 | Click on 'user manual' button | User manual appears  |User manual opens up |

<b>Tester: </b>Elian Yildirim<br><br>
<b>Date: </b>02.05.2020<br><br>
<b>Testcase result: </b>PASS


<hr>

### <a name="TS1_4">9.1.4 Results of Testcase <TC-001-4: Refresh page while working on project>

| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_4">TC-001-4</a>   | 
|----------|:-------------------|
|Testcase Name|Refresh page while working on project|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a>|
|Test Setup|plc.xml is used as test file |

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:------|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser on localhost:4200|
| 2 | Open project | Project overview opens up |Project overview appears|
| 3 | Click POU | Editor appears | Editor opens up|
| 4 | Click refresh button in Browser | Alert appears to ask if the site really should be refreshed |Alert with "Möchten Sie diese site wirklich verlassen?" appears with buttons yes / no|

<b>Tester: </b>Elian Yildirim<br><br>
<b>Date: </b>02.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS1_5">9.1.5 Results of Testcase <TC-001-5: Delete POU by mistake>

| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_5">TC-001-5</a>   | 
|----------|:-------------------|
|Testcase Name|Delete POU by mistake|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#21-lf10gui-components">LF10, LF20</a>|
|Test Setup|No test file needed|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:--------|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser at localhost:4200|
| 2 | Create project | Project overview opens up |Project overview appears (empty)|
| 3 | Create POU | POU appears |Created POU appears with delete button and name|
| 4 | Click delete button of POU | Modal opens up with question if user really wants to delete this POU and submit / close button |Modal appears with question of deleting POU and delete / close button|
| 5 | Click delete button | POU gets deleted |POU disappears (deleted)|

<b>Tester: </b>Elian Yildirim<br><br>
<b>Date: </b>02.05.2020<br><br>
<b>Testcase result: </b>PASS

<hr>

### <a name="TS1_6">9.1.6 Results of Testcase <TC-001-6: Load path that doesn't exist>

| Testcase ID  |    <a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/4.-Systemtestplan#TS1_6">TC-001-6 </a>  | 
|----------|:-------------------|
|Testcase Name|Load path that doesn't exist|
|Req.-ID|<a href="https://github.com/elian15122000/TINF19C-PLCOpen-Editor/wiki/1.-System-Requirements-Specification#22-lf20navigation">LF20</a>|
|Test Setup|No test file needed|

<b><u>Test Steps</u></b>

| Step      | Action            | Expected result|Actual result|
|----------|:-------------------|:----------|:--------|
| 1 | Start program with ng serve in terminal and open page on server localhost:4200 | Homepage opens up and all components can be seen |Homepage opens up in browser at localhost:4200|
| 2 | Load path "localhost:4200/editor/pouname" without importing a xml oder creating a new project | The editor window cannot display a non-existent pou, so it redirect the User to the project overview| The User is redirected to the project overview to upload or create a project. The editor can only be opened and used with an existing POU. |


<b>Tester: </b>Leonie de Santis<br><br>
<b>Date: </b>12.05.2021<br><br>
<b>Testcase result: </b>PASS
