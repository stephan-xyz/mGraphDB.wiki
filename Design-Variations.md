# Persisten Layer

On this page you find the current design variation which are under consideration.

## Small Profile 

In this configuration the tool focus on the a very small memory footprint, other profiles will be implemented later to focus more on e.g. performance.

The current design options are the following 

<img width="975" height="473" alt="Screenshot 2025-10-13 at 08 22 07" src="https://github.com/user-attachments/assets/dd1e77ec-299d-449e-bfd8-19b42d077b83" />


### In common of all versions are the following definitions

* small refer to very low disk space, the id size of (e.g. u16) can be defined during creation.
* Depending of the option nodes are 
  * Option 1: not stored at all, just the number and an index is required
  * Option 2: stored in a dedicated file give space for status, finally very similar to option 1
  * Option 3: all stored in one file, as in many use cases further data can directly stored within the node
* A edge and a property is the same as the property store the edge information of the node (start) and the end information in the data)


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
