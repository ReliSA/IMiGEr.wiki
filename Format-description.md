# Introduction
Interactive Multimodal Graph Explorer(IMiGEr) is used for visualization of diagrams which are defined in JSON format and will be described in this document. JSON file contains all necesery information about diagram and actual state of diagram in application (decomposition, selected vertex, vertices in side bar, etc.).

# Format description
JSON is composed from several objects which will be described in this section. 

**Required attributes** are only `vertices` and `edges`.

[Example of complete JSON format](https://github.com/ReliSA/IMiGEr/blob/master/documents/wiki%20data/raw_json_example.json)

## attributeTypes
In this array are defined all possible attributes that can be used in `vertices` and `edges` arrays which contains array of attributes. In this attribute arrays are used only indices to items in `attributeTypes` array. **First item has index zero**. Attribute `dataType` contains data type of attribute _(number, string, enum, etc.)_. Attribute `name` is name which will be displayed to user in application. `text` is not used in application now.

**Required:**
* `dataType`
* `name`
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
Array contains all possible archetypes of edges. In `edge` is only index to this array. **First item has index zero**. Attribute `text` is not used id application now.

**Required:**
* `name`
```
"edgeArchetypes": [
   {
      "name": <string>,
      "text": <string>
   },
   ...
],
```

## vertexArchetype
Array contains all possible archetypes of vertices. In `vertex` is only index to this array. **First item has index zero.** Attribute `icon` contains svg description of icon which will be displayed in vertex with given archetype. Svg
must contains only object defined in rectangle from [0;0] to [12;15]. `text` is not used in application now.

**Required:**
* `name`
```
vertexArchetypes": [
   {
      "icon": <string>,
      "name": <string>,
      "text": <string>
   },
   ...
],
```

## vertices
Contains definition of all vertices in diagram. Attribute `archetype` is only index to `vertexArchetypes` array. Array `attributes` contains arrays of size two. First item of array contains index to `attributeTypes` array and second item contains value which can be another array or string value. Attribute `id` is very important and should not be changed when is manipulated with diagram. `name` is displayed to user in application. `text` is not used in application now. Last attribute `position` is optional and is used for decomposition of vertex in application. When attribute is not set random decomposition will be used. Position is relative to parent component.

**Required**
* `id`
* `name`
```
"vertices": [
   {
      "archetype": <int>,
      "attributes": [
         [
            <string -index>
            <string -value>
         ],
         ...
      ],
      "id": <int>,
      "text": <string>,
      "name": <string>,
      "position": {
         "x": <float>,
         "y": <float>
      }
   },
   ...
],
```

## edges
Array contains all edges between vertices in diagram. Because between two vertices can be more than one edge, item contains attribute `subedgeInfo` which contains only attributes which can be different. Attribute `subedgeInfo.id` is
identification number of one edge, but `id` contains identification of this group of edges which have equal `from` and `to` attributes. `subedgeInfo.id` should contains original identification which was used in original data format (format from which is diagram converted to this format). Attribute `subedgeInfo.archetype` contains only index to `edgeArchetypes` array. Array `attributes` contains arrays of size two. First item of array is index to `attributeTypes` array and second item contains value which can be another array or string value. Attributes `from` and `to` contains identification number of vertices which are connected with this edge. `text` is not used in application now.

**Required**
* `subedgeInfo`
* `subedgeInfo.id`
* `subedgeInfo.archetype`
* `subedgeInfo.attributes`
* `id`
* `from`
* `to`
```
"edges": [
   {
      "subedgeInfo": [
         {
            "id": <int>,
            "archetype": <int>,
            "attributes": [
               [
                  <string -key>
                  <string -value>
               ],
               ...
            ]
         },
         ...
      ],
      "from": <int>,
      "id": <int>,
      "text": <string>,
      "to": <int>,
   },
   ...
],
```

## possibleEnumValues
This array contains all possible values of `attributes` item in `vertices` and `edges` which data type is enum. It is used for filters on application front-end. First attribute is index to `attributeTypes` array and second attribute is array of strings with possible values.

Nothing is **required**.
```
"possibleEnumValues ": {
   <attribute idx>: [
      <string>,
      [<string>, ...],
      ...
   ],
   ...
},
```

## groups
Vertices can be grouped to groups. When no group is needed empty array should be used. Attribute `name` will be displayed to user in application. Array `verticesId` contains all identification numbers of vertices which are in this
group. Vertex must be only in one group. Last attribute `position` is optional and is used for store of decomposition of group in application. When attribute is not set, random decomposition will be used. Position is relative to parent
component.

**Required:**
* `id`
* `name`
* `verticesId`
```
"groups": [
   {
      "id": <int>,
      "name": <string>,
      "verticesId": [<int>, <int>, ...],
      "verticesEdgeFromId": [<int>, <int>, ...],
      "verticesEdgeToId": [<int>, <int>, ...],
      "position": {
         "x": <float>,
         "y": <float>
      }
   },
   ...
],
```

## sideBar
Array contains definition of elements which are displayed in application in side bar. Attribute `id` is string identification number of vertex or group. Format is _vertex-id_ for vertex and _group-id_ for group. Attribute `isIconsDisplayed` indicates if symbol will be displayed in neighbours (vertex or group which is
connected by edge).

**!!Atribute `isIconsDisplayed` is not implemented yet!!**

**Required:**
* `id`
```
"sideBar": [
   {
      "id": <string>,
      "isIconDiplayed": <bool>
   },
   ...
],
```

## highlightedVertex
This attribute contains identification number of vertex or group which is selected in application. Format of value is _vertex-id_ for vertex and _group-id_ for group.
```
"highlightedVertex": <string>,
```

## highlightedEdge
Contain identification number of edge which is selected in application. Identification number is not `edge.subedgeInfo.id` but it is `edge.id`.
```
"highlightedEdge": <string>
```