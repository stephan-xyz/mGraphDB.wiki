# Persisten Layer

On this page you find the current design variation which are under consideration.

## Small Profile 

In this configuration the tool focus on the a very small memory footprint, other profiles will be implemented later to focus more on e.g. performance.

The current design options are the following 

<img width="975" height="473" alt="Screenshot 2025-10-13 at 08 22 07" src="https://github.com/user-attachments/assets/dd1e77ec-299d-449e-bfd8-19b42d077b83" />


### Common of all versions are the following definitions

* Small references (ID) for very low disk space, the id size of (e.g. u16) can be defined during creation.
* Depending of the option nodes are 
  * Option 1: not stored at all, just the number and an "index" is required (potentially in memory) 
  * Option 2: stored in a dedicated file give space for status, optional with index.
  * Option 3: all stored in one file, as in many use cases further data can directly stored within the node
* A edge and a property is the same as the property store the edge information of the node (start) and the end information in the data)
* The file uses fix length sizes per element which gives direct access to specific nodes / edges / properties if the id is know.

**Nodes**
*  In option 2 & 3 the node space can be configured to store more information.
  * flags: include subtype information and flag bits (e.g. tombstone, HAS_IN, HAS_OUT, HAS_PROP)
  * type: a (optional) reference to a class node
  * out: a (optional) reference to the first edge
  * key: a reference to the property / edge ID (in case of those types)

**Edge**
As edge and properties are always combined it shares the record size. The size is always 16 bytes fix. This is a tradeoff of several parameters primary driven by the different property types (especially string).

In the edge case of a edge type (the information is already known from the node) the key values are
* startID and endID : which are references to the dedicated nodes. The find edges (& properties) the index needs to be used. 
* option 3: combine the information which are in option 2 split. 

**Property** 

Value (data 16byte) : Small Graph DB
* Text : in UTF8 this (16 byte) is sufficient for English (24 bytes for unknown language)
* Timestamp / Date  : here as well no problem
* Duration : TBD 
* DateTime : TBD
* ID: U16 (2 byte) or U64 (8 byte)
* Int : 16 byte is i128 very large
* Real : f64 (8 byte) or even f128 (16byte) 
* Hash : cover MD5 (is ok) 
* UUID: 16 byte is the common size
* BOOL: no problem
* ENUM : TBD
* Vector / Array: TBD
* LinkSet: TBD
* Compressed Text Reference: TBD 
* Version / Revision: TBD ...
* Geo coordinates : TBD
* Complex numbers:  f64 pair, same size
