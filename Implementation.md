# Basics
Graph is stored as the list of items.

## Item
Key-value pair. Key is ID. Value consists of list of links and binary data.

### ID
This is a way to reference one exact Item. Globally unique identifier.

## Link
ID of linked Item and integer weight.

## Itemtype
Here comes the tricky part. Contemporary graph databases store Items along with metadata. Same goes for links. They all have a type. Making typed links between items is like putting verbs into a sentence: “John” -likes-> “Boston”. And having Item typed is the way to define the context of the specific information. Here "John" is a “Person” type and “Boston” is a “City” type. That's definitely an abstraction of some kind. Human thoughts and memories don't have types as well as associations.

Type is all about what this Item is linked to.

Items which comply with rules of a specific itemtype are considered to be of that type.  
E.g.: Item linked with “Image”, which is linked with “itemtype” is considered by System as an image. And will be displayed according to the extension - another neighbour item linked with “itemextension”.  
Items without own value are rendered using its neighbours values.  
E.g.: Item linked with [“John”, “Name”], [“Miller”, “Surname”], is considered to be of a “Contact” type.

This is the concept of storing composite senses. Same principle applies to making higher abstraction for user’s data, like: “My vacations” or "Things I’m going to buy”.

Implementation of itemtype is a *Functional module* which can retrieve Items of its type from Graph.

See [List of itemtypes](./itemtypes)

## Provider
*Functional module* which can extract Items from specific storages to Graph and vice versa.

## View
May be considered as a special provider - a bridge between User and data source (Provider). See [Interface](./interface)

### List of views
- Editor
- List
- [Graph](./graph-view)

## [Actions](./action)
List of actions available to perform with items
