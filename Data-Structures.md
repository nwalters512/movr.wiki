# Data Structures used by Movr

Movr is written using Meteor, an application framework that uses [MongoDB](https://www.mongodb.org/) as its database engine. It stores data in collections of schemaless documents that are based on a JSON representation of data.

Movr generally [models tree structures using parent references](http://docs.mongodb.org/manual/tutorial/model-tree-structures-with-parent-references/); in other words, documents that "belong to" or are children of other documents will store references to their parents. This allows for a clean separation of the representation of data while still making it easy to find all children of a given document.

## Users