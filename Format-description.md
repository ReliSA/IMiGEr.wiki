# Introduction
Interactive Multimodal Graph Explorer(IMiGEr) is used for visualization of diagrams which are defined in JSON format and will be described in this document. JSON file contains all necesery information about diagram and actual state of diagram in application (decomposition, selected vertex, vertices in side bar, etc.).

# Format description
JSON is composed from several objects which will be described in this section. 

[Example of complete JSON format](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/raw_json_example.json)

## attributeTypes
In this array are defined all possible attributes that can be used in `vertices` and `edges` arrays which contains array of attributes. In this attribute arrays are used only indices to items in `attributeTypes` array. **First item has index zero**. Attribute `dataType` contains data type of attribute _(number, string, enum, etc.)_. Attribute `name` is name which will be displayed to user in application. `text` is not used now and is not required.
```
"attributeTypes": [
   {
      "dataType": <string>,
      "name": <string>,
      "text": <string>
   },
   ...
],
```

## edgeArchetypes
Array contains all possible archetypes of edges. In `edge` is only index to this array. **First item has index zero**. Attribute `text` is not used and is not required
```
"edgeArchetypes": [
   {
      "name": <string>,
      "text": <string>
   },
   ...
],
```