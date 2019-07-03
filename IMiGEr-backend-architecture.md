# Introduction
Interactive Multimodal Graph Explorer (IMiGEr) is application for visualization of diagrams. Diagrams must be in own JSON format called [RAW JSON](https://github.com/ReliSA/IMiGEr/wiki/Format-description). To application can be added plugins which can transform other diagram formats to RAW JSON. More about plugins architecture is on separate [wiki page](https://github.com/ReliSA/IMiGEr/wiki/Plugins-architecture). RAW JSON is send from backend to frontend which can visualize it. Loged-in user can save and load own diagrams from database.

# Projects description
Whole application is divide to separate projects.
* `imiger-core` - Main part of application which contains whole web application.
* `imiger-module` - Definition of plugins interface and also contains object representation of RAW JSON.
* `imiger-plugin-template` - Template for creating new plugin. More in [[How to create new plugin]].
* `imiger-spade-converter` - Plugin for converting SPADe diagram to RAW JSON. More in [[SPADe plugin]].
* `imiger-dot-converter` - Plugin for converting diagrams in DOT format to RAW JSON. More in [[DOT plugin]].

# `imiger-core`
## Packages description
* `modularization` - Package used for loading plugins to system. More in [[Plugins architecture]].
* `servlets` - Contains servlets with view and servlet for handling exceptions.
   * `api` - Servlets without view. For example servlets for login, logout or load diagram from database.
   * `rest` - Contains one servlet for upload RAW JSON to application.
* `session` - Code for managing sessions.
* `storage` - Implementation of loading files from multipart requests.
* `user` - Contains logic and models for accesing the database.
* `vo` - Contains objects which are directly send to front-end.

## Database
Database in application is used for users and diagrams. Diagram can be saved to database only by log-in user. ER diagram is illustrated on the next image. Diagrams which are public are visible to everyone and private diagrams are only for log-in user.

![ERA model](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/ERA_model.PNG)

For database access is used MyBatis framework. In package `user.mapper` are definition of SQL queries to database. This definition is used in package `user.dao` where are methods which can be used in application to access database. Configuration of MyBatis is in `resource` folder. In this folder is also SQL script for creating tables in database.

## Class description
In this section will be described only the most important classes.

### `servlets.ShowGraph`
Servlet is used only for rendering `showGraph.jsp` and send it to browser. Representing main page with diagram. When page is loaded browser send automatically request to `GetDBDiagram` servlet or `GetSessionDiagram` servlet. Which server is requested is based on source of diagram. `GetDBDiagram` is used for loading diagram from database. `GetSessionDiagram` load diagram from session. To session are diagrams stored in `UploadFiles` servlet when are newly uploaded and are not in database.

### `servlets.UploadFiles`
Servlet representing page for uploading new diagrams and opening existing diagrams. Except rendering of `uploadFiles.jsp` is servlet used to load files from user. When file is successfully loaded it is saved to session for later processing (see `servlets.api.GetSessionDiagram`)

### `servlets.api.GetDBDiagram`
Returns JSON of diagram over HTTP GET request. In result are all data about digram from database.

### `servlets.api.GetDBDiagramData`
Returns only RAW JSON of digram with given id over HTTP GET request.

### `servlets.api.GetPrivateDiagrams`
Returns list of all diagrams created by logged user. List contains `id`, `name`, `created time`, `last update time`.

### `servlets.api.GetSessionDiagram`
This servlet expects that in session will be stored:
* diagram_string - String representation of input file.
* diagram_type - Hash code of plugins name or 'raw' for RAW JSON.
* diagram_filename - Name of uploaded file.
* diagram_initial_elimination - Indication if initial elimination is enabled or disabled.

Based on _diagram_type_ is decided which plugin convertor will be used. To plugin is send _diagram_string_. Result plus other data are save to JSON which is send as a response on this servlet. More about how plugin works is on page [[Plugins architecture]].

# Diagrams
## Visualization of uploading new diagram to application.
When new file is uploaded to server and is successfully loaded it is saved to session and server send redirect to `/graph` URL. Servlet `ShowGraph` which handle requests of `/graph` URL, only return new HTML page. JavaScript on page
starts loading graph and send request to `GetSessionDiagram` servlet which. Servlet get graph from session and call plugin for converting file to RAW JSON. Created JSON is send back to JavaScript which visualize it to user. Flow is illustrated in the next image.
![Flow diagram of upload and visualize new diagram. ](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/IMiGEr-new%20diagram%20flow%20chart.png)

## Base architecture view
On next image is depict interaction between frontend, backend and plugins. 

On image is added `On demand` communication which is not implemented yet. Communication should be used for sending requests to plugins. Because there is no `On demand` communication there is also missing plugin for **CRCE**. Rest of diagram responds to actual status of application.

![Base IMiGEr architecture](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/IMiGEr_interaction.png)