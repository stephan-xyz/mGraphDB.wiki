The database and all its component cover the following general concepts, structured according to general database requirements 

The database is aligned to the [Graph Theory](https://en.wikipedia.org/wiki/Graph_theory) and essentially inspired by [Neo4J](https://neo4j.com/).

## Graph Concept
* Typical elements of a graph are Node, Edge and Property.

The following image use the vocabulary [RDFS](https://www.w3.org/TR/rdf12-schema/) just as an example. This does not mean the database design will cover [RDF Concepts](https://www.w3.org/TR/rdf12-concepts/). 

<img width="644" height="629" alt="Screenshot 2025-10-12 at 17 00 29" src="https://github.com/user-attachments/assets/a49d1955-32a3-4abd-afe2-0cb44c6c2807" />


On special case in this database is, all elements like Edge and Property are all "subclasses" of a Node. 

In other words, all is a node.

<img width="665" height="448" alt="Screenshot 2025-10-12 at 17 20 34" src="https://github.com/user-attachments/assets/9eff4527-5947-48cd-a420-5869333a728f" />

## Database

The database shall be modular but there is at the moment not the intention to provide different [Persistent-Layer](Persistent-Layer) implementations. The core of the database concept is a [Persistent-Layer](Persistent-Layer) which cover different requirements by configuration. The following list of requirements provide an idea:
- Space optimization, reduce the disk space really to an minimum by
  - in memory of index 
  - shore reference types
  - optional features (e.g. Bloom filter)
- Speed optimization, increase speed (especially for big data sets) by
  - on disk index files
  - bidirectional references in the graph
  - bigger hash types



Further details about the modules are available on the [Architecture](Architecture)
