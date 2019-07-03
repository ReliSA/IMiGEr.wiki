SPADe (Software Process Anti-patterns Detector) is a toolset to enable research in software process analysis available on https://github.com/ReliSA/SPADe

# SPADe JSON format
Format of SPADe JSON file consists of five main elements `attributeTypes`, `vertexArchetypes`, `edgeArchetypes`, `vertices` and `edges`. Examples of JSONs are in [examples/SPADe json](https://github.com/ReliSA/IMiGEr/tree/master/examples/SPADe%20json) folder.

## attributeTypes
In this array are defined all possible attributes that can be used in `vertices` and `edges` arrays. Atributes in `vertices` and `edges` used only indices to items in `attributeTypes` array where **first item has index zero.** Attribute `dataType` contains data type of attribute (number, string, enum, etc.). Attribute `name` is name of created type and `text` is description.

## vertexArchetypes
Array contains all possible archetypes of `vertices` where is used only index to this array. **First item has index zero.** Attribute `name` is name of created archetype and `text` is archetype description.

## edgeArchetypes
Array contains all possible archetypes of `edges` where is used only index to this array. **First item has index zero.** Attribute `name` is name of created archetype and `text` is archetype description.

## vertices
Contains definition of all vertices in diagram. Attribute `archetype` is only index to `vertexArchetypes` array where first index is zero. Atribute `attributes` contains elements which name is given by index to `attributeTypes` array where first index is zero. This element contains array of values or only one value. Attribute `id` is identification number of vertex. `text` is description of vertex and `title` is name of vertex.

## edges
Contains definition of all edges in diagram. Attribute `archetype` is only index to `edgeArchetypes` array where first index is zero. `from` contains identification number (`id`) of vertex from which edge leads. `to` contains identification number (`id`) of vertex to which edge leads. `attributes` contains elements which name is given by index to `attributeTypes` array where first index is zero. This element contains array of values or only one value. Attribute `id` is identification number of edge. `text` is description of this edge.

# Plugin architecture
Plugin is created by plugin template for IMiGEr. Class `Spade` is entry point to this plugin where input `String` parameter is whole JSON file. First of all is JSON load to objects by `GraphJSONDataLoader`. Next is load configuration file by `JSONConfigLoader`. After that is graph filtered based on loaded configuration and converted to RAW JSON file which is returned to IMiGEr.

## `GraphJSONDataLoader`
Class is used for loading graph from JSON given by input `String`. Thru the loading proces is validated whole JSON and is check consistancy of data in JSON. Result of loading is class `GraphManager` wich have fill all attributes.

## `JSONConfigLoader`
Class loads whole configuration from file. Configuration is stored in a file with name `"config.json"`. File is stored in resources folder. Result is class `GraphFilter` which contains whole configuration used for SPADe JSON filtering.

## `GraphManager`
Class represents loaded Spade diagram without filtration. Contains information about vertices, edges, archetypes and their attributes, information about what kind of vertex and edge archetypes are in diagram, list of all possible attributes and list of all possible values in attributes. Method createGraph apply filters to data and create instance of class api.Graph which is returned. Information about filtration is added to method via class JSONConfigLoader which is used for loading configuration from configuration file.

## `GraphFilter`
This class contains information about spade graph filtration. Especially:
* What kind of vertex archetypes should be in diagram. This information is stored with `VertexArchetypeFilter` class.
* What kind of edge archetypes should be in diagram. This information is stored with `EdgeArchetypeFilter` class.
* Information about vertex and edge attribute filters. That means information what values should attributes have to be in graph. This information is stored with `AttributeFilter` class.