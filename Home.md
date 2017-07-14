# Welcome to the DataAccessApiDemo wiki!

The DataAccessApiDemo demonstrates all the Data Access API calls. One requirement to use this app is a valid Paratext 8 username and registration code. It is written in [Electron](https://electron.atom.io/), a cross platform environment for apps written in JavaScript, HTML, and CSS. This demo will help make GET/POST API calls for Scripture and notes data to the Data Access server. Data obtained via this API, whether Scripture text or notes data, are in XML format. This demo also demonstrates other calls provided in the API.

## Installation in Windows
1. Download and install [NodeJs](https://nodejs.org/en/download)

2. Add the directory containing *npm* in your settings. On my system: _C:\Program Files\nodejs_


3. Install *electron* from a command shell (which is running as administrator):
   * _npm install electron --save-dev_

   For more details on installing electron see https://www.npmjs.com/package/electron.

4. Add the directory containing electron.exe to your path. On my system: _C:\Program Files\nodejs\node_modules\electron\dist_

5. Download and extract the ZIP file or clone the DataAccessApiDemo source code

6. Install dependencies: Open a command shell (running as administrator) and change to the directory containing the DataAccessApiDemo source files. Type:
   * _npm install --save-dev_

7. Run the DataAccessApiDemo app:
   * _npm start_

## Data Access API calls

When clicking on "Enter Paratext Registration", enter a valid Paratext 8 username and registration code. When the user clicks on "Submit", [a call to the Paratext registry server](https://data-access-dev.paratext.org/#authentication) will provide a JSON Web Token (JWT) that will provide authentication for subsequent API calls to the Data Access server. The JWT is valid for 20 minutes. It is possible to obtain a permanent token but that should only be used in secure environments.

As soon as the Paratext username and registration code is validated. A [projects](https://data-access-dev.paratext.org/#getProjects) API call provides a list of projects in which the current user is a member. Hovering over the name of each project in the list will display its project type, the Mercurial tip id of the project's repository on the Send/Receive server, and the project's id.

When the user clicks on a project, a [books](https://data-access-dev.paratext.org/#getBooks) API call provides a list of all the books that are available in the selected project.

When the user clicks on the *Request type* (either for Scripture text or notes), the top panel of the app will display a GET API call. 

[Scripture text GET requests](https://data-access-dev.paratext.org/#getText) may (optionally) specify a chapter.

[Notes GET requests](https://data-access-dev.paratext.org/#getNotes) may (optionally) specify whether to get:
* only unresolved notes, 
* only notes within a chapter/verse range, and/or 
* only notes created on or after a specified date.

After options for either Scripture or notes are selected, the user may click on *Get Data* in the top panel of the app to make a [get text](https://data-access-dev.paratext.org/#getText) or [get notes](https://data-access-dev.paratext.org/#getNotes) API call. If the call is successful, the XML format of the requested data will be displayed in the right-hand column of the app. If there is a problem with the GET API call, an error dialog will appear.

If the user requested Scripture text, the *Check Revisions* button will appear in the top panel. A click on this button will make a [revisions](https://data-access-dev.paratext.org/#getRevisions) API call to get the Mercurial revision of each chapter in the book. A dialog will appear displaying whether one or more chapters in the book have been modified (or deleted) on the Send/Receive server since the Scripture book text was obtained with the GET API call.

Any modification of the XML displayed in the app will cause the *Save Data* button to appear. Hovering over this button will display the post command in a tooltip:
* a [POST text](https://data-access-dev.paratext.org/#postText) API call will be made for Scripture data or
* a [POST notes](https://data-access-dev.paratext.org/#postNotes) API call will be made for notes data.

Click the *Save Data* button to make the POST API call. If the POST completes successfully, a dialog will appear notifying the user of the new Mercurial tip id of the Paratext project. Otherwise, a dialog with an error message will appear. One possible error is that the currently-authenticated user may not have permission to POST the specified Scripture text.
