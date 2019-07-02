# Steps
1) Copy project `imiger-plugin-template` to your new project.
2) Change package `cz.zcu.kiv.imiger.plugin.template`. In most cases is appropriate to change only last package `template`.
3) Name of class `Converter` can be change by name of your choice.
4) Change content of file `resources/META-INF/services/cz.zcu.kiv.imiger.spi.IModule` to package path to file from step 3. Path must contains name of file from step 3 without extension (.class, .java)
5) Create logic which converts input string with input file to `Graph` defined in project `imiger-module`. This project is already included to plugin template. 
6) Change body of three methods defined in `Converter` class which implements `IModule`.
	* `getModuleName` - Returns name which will be displayed to user in IMiGEr application.
	* `getFileNamePattern` - Patter which can be used for input file name validation. Used mainly for file format extension.
	* `getRawJson` - Method should call your logic and return String with RAW JSON.