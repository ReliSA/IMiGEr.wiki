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

### servlets.api.LoadGraphData


