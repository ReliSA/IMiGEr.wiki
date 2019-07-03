# Introduction
IMiGEr works only with JSON data in specific format (RAW JSON). Plugins are used for converting any data to RAW JSON which can be procesed by IMiGEr and displayed to user. 

More about how IMiGEr work is in [[IMiGEr backend architecture]].

Loading of plugins is based on Java Service Provider Interface (SPI). 


Plugins are load in two ways. First is used on application startup where are plugins load 

# Project _imiger-module_
On this project must depend every new plugin. Project contains interface for plugin access and objects which represents RAW JSON.

## `IModule`
`IModule` is interface which is in separate project _imiger-module_. Interface represents entry point to every plugin. That means that every plugin must depend on project _imiger-module_ and must contains one class which implement `IModule` interface.

`IModule` define three methods:
* `getModuleName` - Retruns name of module which will be visible in IMiGEr application
* `getFileNamePattern` - Represents pattern which is used for input file name validation. (**example:** name ends with _.JSON_)
* `getRawJson` - Returns converted input to RAW JSON which can be used by IMiGEr application.

## package `vo`
This package contains object represetation of RAW JSON. Main object is `Graph` which contains information about whole graph. By calling `Gson().toJson(graph);` where `graph` is instance of class `Graph`, we get valid RAW JSON String.

# Project _imiger-core_
This is the main component of the IMiGEr backend. Classes which are related to plugins are in `modularization` package. Plugins which should be used in application are defined as a dependency in `pom.xml` (Maven) or can be directly copy as a `jar` file to `WEB-INF/lib` folder in `war` file. Loading of plugins starts with first request to server.

## `ModuleProvider`
Class `ModuleProvider` is based on singleton design pattern. Is used as an entry point to plugins. On sturtup are loaded all plugins which are difined in `pom.xml` or are stored in `WEB-INF/lib` folder. For loading is used `DynamicServiceLoader` class.

Loaded plugins are kept in `HashMap` where key is hash code of plugins name and value is instance of plugin which is implementation of `IModule` interface.

## `DynamicServiceLoader`
Class use `ServiceLoader` for loading all plugins. Method `load` returns all possible plugins.

## Loaded plugins workflow
In class `UploadFiles` is forwarded whole map with modules to `uploadFiles.jsp`. Map is rendered into a radion buttons. When user click on button _Start visualization_ method `doPost` in class `UploadFiles` is invoked. In this method is checked if file type is correct and than continues with redirect to page `/graph`. Page send request with JS to get diagram (class `GetSessionDiagram`). Class find plugin and invoke method `getRawJson`. Result is returned back to JS on frontend.