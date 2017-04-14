# USABILITY EVALUATIONS
* [Heuristic Evaluation](#heuristic-evaluation)
* [System Usability Scale](#sus-system-usability-scale)
* [Think Aloud Protocol](#think-aloud-protocol)
## Heuristic Evaluation

We used the 10 Neilsen’s Heuristics to evaluate our app, and obtained the following findings:

### Visibility of system status

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Feedback was always provided when user performs actions (e.g. logging in, modifying module, etc).</li></ul>|

|   What needed improvement              |Fixes proposed/implemented                            |
| -------------------------------------- | ---------------------------------------------------- |
| Feedback received should be made more consistent; some feedback were shown as text, others were shown as alert dialogs. | We modified the feedback implementation to make use of alert dialogs throughout the app. |
| Feedback received for some actions, such as adding or deleting a module, should be made more visible/noticeable. | We modified the feedback implementation to make use of alert dialogs throughout the app. |
| There should be some form of indication to show which user was logged in. | We displayed the user ID in an area in the navigation bar. |
| There should be some form of indication to show where the user is, in the hierarchy of page views. | We added breadcrumbs in each page of the app. |

### Match between system and the real world

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
| <ul><li>Labels used in the app are familiar to NUS Module Administrators (e.g. ‘Codes’, ‘MCs’)</li><li>Functions are grouped in the appropriate categories. For example, adding, deleting and modifying modules fall under ‘Change Curriculum’ category.</li><li>Page navigations largely meets user expectations. For example, we place most-accessed links on top within their respective categories, and least-accessed links below. </li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
| The meaning of some namings/fields should be made more obvious to users (e.g. users may not understand clearly what is ‘fixed mounting’) | We added info icons where required, that will show a tooltip that display more information when user hovers cursor over the icon. |
| Some terms used in the app should be made more relatable to module-planning context. (e.g. using ‘Count’ to represent number of students) | We renamed terms to those that are clearer/more relatable (e.g. renaming from ‘Count’ to ‘Number of students taking module’ for table columns that display number of students taking a module) |

### User control and freedom

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>There is a button to allow users to return to the home page from any page.</li></ul>   |

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
| A ‘back’ button should be added to allow users to navigate away from an action.| The ‘back’ button is added in pages where data can be edited.|
|The logout button should be present to allow users to logout from the system. | The logout button has now been added. |
|The ‘undo’ and ‘redo’ function should be present to allow users to have more control over data editing. | The ‘undo’ function was implemented in pages where data can be edited.|

### Consistency and standards

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Buttons are largely consistent</li></ul>                                               |

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
|Button labels for some buttons should be made clearer to distinguish their functions from the others better. (e.g. ‘Edit Module’ and ‘Edit Mounting’ labels may be confusing, because ‘Edit Module’ implicitly implies that any part of a module can be edited) | We renamed the button labels where necessary.|
|The names of headers/links/labels in pages should match across the app. (e.g. ‘Overlapping Modules’ and ‘Modules Usually Taken Together’ are the same function, but these functions appear as different names in different sections in the app) | We renamed inconsistent page headers/links/labels in the affected pages.|

### Error prevention

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Erroneous inputs are rejected by the application (e.g. non-existent page URLs, invalid module codes, etc. are accounted for)</li><li> The necessary data type for input fields are enforced (e.g. numerical data type is enforced for number of MCs, a pattern is enforced for module codes)</li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
|Confirmation dialogs should be present in case the user accidentally clicks on trigger buttons for sensitive pages (e.g. pages that edit data). | We have implemented these dialogs in pages where data can be edited.|
|All errors should be caught and handled gracefully by the application. (e.g. the application crashes ungracefully for some errors such as integer overflow and concurrency clashes) | We direct users to an Error-404 page if the page is not accessible or valid. We also implemented stringent checks on user inputs to ensure that no invalid input slips through, as well as implemented appropriate checks in the back-end to guard against other forms of errors.|
|Some input fields should be made selectable to ensure that users do not make mistakes when submitting data to the application. | We implemented this for input fields such as AY-Semester selection. |
|A clearer error message should be shown when an error is encountered, so that users know how to rectify that error.| We have adjusted the error messages shown to the user, depending on what type of errors they encounter.|

### Recognition rather than recall

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Descriptions, informing user about what a function in the application does, are largely present (These exist as a short informative text below the page header) </li><li> Button labels indicate their respective actions </li><li> Certain commands have icons for ease of recognition (e.g. the appropriate icons are used for commands such as saving data, logging out, etc.)</li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
| A description should be present to guide users on how to edit certain information. (e.g. how should a user unmount a module; this information is not present) | We have added the necessary descriptions for affected pages.|
|Different icons should be used for different functions (e.g. the icon for adding a module is the same as the icon used for the ‘Change Curriculum’ header) | Icons with this issue have been replaced accordingly.|
|Option to edit a module should be made more accessible, to prevent users from having to remember too many steps to access that option. Right now, too many clicks are needed to access that option.| We propose having a main ‘Edit Module’ page, where users can specify the module they wish to edit. An ‘Edit All Mountings and Quotas’ page is currently present, but may cater more to advanced users instead.|

### Flexibility and efficiency of use

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
| <ul><li>Users can modify the URL accordingly to access other pages (e.g. modifying the module code parameter in the URL to access the same page but for a different module)</li><li> Search bar is present in the app, that allows users to search for desired modules. </li><li> Users can access other pages from a sidebar.</li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
|Accelerators should be present in the app for advanced users.| We have implemented an ‘Edit All Mountings and Quotas’ page to speed up the process for editing modules. We have also implemented a search bar that will speed up the process of accessing a particular module’s information. We have a page for showing ‘Modules Taken Prior to Internship’ as a quick shortcut to replace the option of ‘Finding Modules Taken Prior To Other Modules’ and  specifying internship modules as the target module in the specified AY-Semester|
|Advanced users should be able to edit multiple modules at once, for ease of making changes to a mounting plan.| We have implemented an ‘Edit All Mountings and Quotas’ page, which allows advanced users to choose multiple modules that they want to edit at the same time.|

### Aesthetic and minimalist design

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Extra information can be hidden when needed</li><li>Pages in the application do not contain irrelevant or unnecessary information.</li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
|The ‘Add Module’ form should be removed from the ‘Module Listing’ page, since it is rarely used.| This form has been moved to an ‘Add Module’ page.|

### Help users recognize, diagnose, and recover from errors

|                                     What was done well                                        |
|-----------------------------------------------------------------------------------------------|
|<ul><li>Input validation shown to users are generally comprehensible and indicates the problem clearly.</li></ul>|

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
| Error messages should be made clearer for some scenarios (e.g. invalid module code, creating an already-existing module) | Each individual case for errors have been accounted for where possible, with a generic error message shown if the error is really unknown.|
|The application should not show code when it crashes.| We resolve this by turning off debug mode in the application, as well as use a custom Error-404 page with a corresponding error message.|

### Help and documentation

|           What needed improvement      |              Fixes proposed/implemented              |
| -------------------------------------- | ---------------------------------------------------- |
| Documentations should be available, so that the user can refer to it when in doubt on how to use the application. | We can create a user guide, then link the guide to the app so that users can access it if they need help on how to use certain features/functions in our app.|
|The procedure for the ‘Delete Module‘ operation should be made clearer, as it is not easy to navigate to that action at the moment.| We extracted this function into an individual page.|
|A title should be added to the table showing module statistics, to make it easier to understand what the table is showing.| The appropriate titles are added to the affected tables.|

## SUS (System Usability Scale)

### Background

For this evaluation, participants were asked to picture themselves as module administrators, and were asked to perform the following tasks:

1. Suppose you want to view information for a particular module.
2. Suppose you want to change the quota for a module.
3. Suppose you want to view next AY's mounting plan to see which modules are not mounted.
4. Suppose some module mountings/quotas have changed, and you want to see which modules were modified.
5. Suppose you want to find out which modules have too many students wanting to take them.
6. Suppose you want to find out which modules clash with a particular module.
7. Suppose you want to see which students are affected by a change in a module.

We gathered 15 participants in total, and the average SUS score computed across all 15 participants was **56.25**. There were 3 users who gave a score of 70 and above, but the bulk of users gave a score of within 40 to 60.

In this section, we will cover the key problems identified, our analysis on the results and possible propositions to improve the UI based on the results.

### Key Problems Identified in SUS

Based on the average SUS score computed, we conclude that our application was somewhat difficult to use, as it falls below the average of 68.

There were 2 key issues raised by participants which, they felt, made the application somewhat difficult to use. These are:

* Too many clicks required to navigate to certain options
* Too many things to learn before easing into the application comfortably

### Analysis of Results

The principle that was used for designing the UI was to maintain modularity of functions, so that users would not feel too overwhelmed or burdened by having too many options presented to them when accessing certain pages.

Additionally, due to the highly-intrinsic linkages of various actions performed by the user, we felt that the above-mentioned principle was all the more important to ensure that users do not be overwhelmed by an overload of information and options. For example, modifying a module could result in these changes propagating across several other pages like 'Oversubscribed Modules', 'Students Affected By Module Changes', 'View Mounting for Next AY', etc, and that it was not too feasible to show all these together at once.

However, based on the SUS score and the issues identified, it appears that this principle we used for our UI design did not work out too well.

### Possible Improvements to the UI

With the issues raised by our participants in the SUS, we propose the following UI changes:

* Having a user guide present within the application itself.

This will allow users to familiarize themselves with the application system before they proceed with actually using it. This would ensure that they would not need to explore the application extensively just to figure out how to use it from the very beginning.

* Re-grouping of certain functions

The key issue of too many clicks required to navigate to certain options largely stem from where the functions for editing module information can be accessed from, since these are frequently-accessed options.

Currently, users will mainly navigate to a particular module view before they see the option to edit its information, which proves to be cumbersome to them. Furthermore, they cannot use the 'Edit All Mountings and Quotas' function if they only want to edit general module information. Finally, users may not be immediately aware of the 'Edit All Mountings and Quotas' function that allows users to edit multiple module's mounting and quota.

We can improve this by 2 possible implementations to make the functions for editing module information accessible with lesser clicks:
1. Making the 'Edit' function available alongside each module entry shown in the 'Module Information' page
2. Extracting these functions out from the 'Actions' drop-down menu and making them explicitly accessible in the 'View Module' pages

**In general, what we propose is to consider re-grouping certain functions together for any pages that may be affected, since the navigation issue may not apply to just the 'Edit Module' function alone.**

## Think Aloud Protocol

For this exercise, participants were asked to picture themselves as module administrators. The participants were then asked to imagine themselves in the following scenarios.
1.	You have just begun planning for modules and would like to begin by viewing the information for all modules.
2.	You decide that a new module is needed and have to add it to the system.
3.	After adding the module, you decide to edit that module.
4.	You have made some changes to some modules and quotas, and would like to view what changes you have made.
5.	You would like to find out which modules have too many students wanting to take them.
6.	You want to start planning timetables and would like to find out which modules clash with a particular module.
7.	To continue planning timetables, you would like to find which pairs of modules do not have any students that are taking both of them.
8.	You would like to change a module and would like to see which students are affected by a change in that module.
9.	You would like to see the trends in student enrolment and would thus like to access a summary of student information.  

To avoid biasing the participants, use of certain keywords were avoided. For example, “which modules clash with a particular module” was used in favour of “overlapping modules”, the keyword used on the site.  

This think aloud protocol was conducted on two (2) participants. For brevity, the full transcript of the protocol is omitted. The interaction of the users have been summarized below, with the key points and takeaways highlighted in **bold**.  

Finally, an after action report is included, with possible actions for each key point and takeaway.

### Participant A

#### Viewing of Modules
Registers and logs in successfully, clicks on the correct link, and successfully views the modules.
#### Adding of Module
After briefly looking around the module information page, returns to home page and correctly finds the add module page. Successfully adds a modules.
#### Editing of Module
Edited module general information. **Upon saving prerequisite change, slightly confused by (saved) message, as not sure whether he needs to click on Submit again.**
#### View Changes to Modules
**Looks for history of changes, looks in module information before moving to home page and finding it.** Views changes successfully.
#### Check Oversubscribed Modules
Accesses page and views oversubscribed modules successfully.
#### Find Overlapping Modules
Accesses page and views overlapping modules successfully.
#### Find Non-Overlapping Modules
Accesses page and views non-overlapping modules successfully.
#### Find Students Affected By Module Changes
**User was unable to find page**, instead accessing page for viewing modules prior taken to others.  
**User was unsure of what ‘Module B’ on this page represents.**
#### View Student Enrolment Information
User was able to access the page and view student enrolment information successfully. **However, not all axis labels were rendered on the users screen.** This was resolved by changing to the pie chart view.

### Participant B

#### Viewing of Modules
Registers and logs in successfully, clicks on the correct link, and successfully views the modules.

#### Adding of Module
Uses sidebar to access add module page, successfully adds a module.

#### Editing of Module
**User was confused about difference between editing general and specific module, until prompted to hover over the options.** Edited module quota successfully.

#### View Changes to Modules
User was able to locate and access page successfully.

#### Check Oversubscribed Modules
Accesses page and views oversubscribed modules successfully.

#### Find Overlapping Modules
Accesses page and views overlapping modules successfully.

#### Find Non-Overlapping Modules
Accesses page and views non-overlapping modules successfully.

#### Find Students Affected By Module Changes
Accesses page and views affected students successfully.

#### View Student Enrolment Information
User was able to access the page and view student enrolment information successfully. **However, user did not know that they were able to see the exact number of students by hovering over the chart until prompted.**

### After Action Report
In general, we found that the system fulfilled Nielsen’s heuristic of ‘Match between system and the real world’, with users successfully accessing most pages, even when keywords were not used in the scenarios.

We also found that users started out slower, using the home page to move to each separate function initially but growing more comfortable as they used the site, using the breadcrumbs and sidebar to quickly enter the next function. We believe that the site has a comfortable learning curve for the user.

A general comment was that the system could be somewhat cumbersome, with many clicks required to perform an activity, even for advanced users, who were only able to use the sidebar. This can be addressed in upcoming patches with keyboard shortcuts.

#### Specific Comments:
* Upon saving prerequisite change, User A was slightly confused by (saved) message, as not sure whether he needs to click on Submit again.

Although we agree that it is confusing, the ‘(saved)’ message is needed in the current iteration as the user might cancel out of the edit page without realizing that prerequisite and preclusion changes have already been saved.
This can be addressed in future patches by making the prerequisites only save upon the user clicking submit.
* Looks for history of changes, looks in module information before moving to home page and finding it.

It is a planned feature for module information to have a changelog to store changes and individual changes.
* User A was unable to find ‘Students affected by Module’ page

This will be addressed in future patches by making it a top level page as well.
* User was unsure of what ‘Module B’ on this page represents.

This has been addressed by adding of a brief help message underneath the heading that states ‘Shows all pairs of modules where module A is taken prior to module B’ and a table header for Module B in the table.
* However, not all axis labels were rendered on the users screen.

This was an unknown problem, and will be addressed in upcoming iterations. At present, however, hovering over the bars will provide the label, and the pie chart shows all the labels correctly, so it is not a high priority.
* User was confused about difference between editing general and specific module, until prompted to hover over the options.

Help messages already exist, however a user who does not hover over the buttons will be confused. We believe this to be a non-issue as users grow more experienced with the system. It can also be addressed with a more extensive user’s guide.
* However, user did not know that they were able to see the exact number of students by hovering over the chart until prompted.

We also believe this to be a non-issue as users grow more experienced with the system. Similarly, this can also be addressed with a more extensive user’s guide.
