# Overview

The primary focus of recent SMO development has been to improve performance of scripting operations at scale, with thousands of tables/columns/indexes. For most applications, poor performance stems from improperly fetching objects in collections by creating as many as 2 queries per object in the collection. If you are writing a SMO based application, there are several coding patterns that can help you achieve the best performance. 

## Patterns for best performance

### Use ScriptScriptPublish or Transfer or Scripter to script multiple objects

These scripting container implementations are able to fetch all the objects and their dependencies with the fewest number of queries possible in order to generate scripts. 

### Use Server.SetDefaultInitFields or SmoCollectionBase.ClearAndInitialize to populate collections

See the SMO samples at https://github.com/microsoft/sql-server-samples/blob/master/samples/features/sql-management-objects/src/CollectionSamples.cs for examples.

Knowing in advance which properties of an object your code consumes enables you to populate a collection of those objects with a single query instead of triggered a query for each object in the collection as your loops through it.

### Instrument your application to track connections and query volume

You can track metrics about your application's use of TSQL in several ways. We wrote [a proxy](https://github.com/microsoft/sql-server-samples/blob/master/samples/features/sql-management-objects/src/GenericSqlProxy.cs) that lets our SMO test applications monitor the number of connections and the volume of data fetched from the server. It allows tests to inject artificial latency at the network level so any increase in the number of round trips due to a code change can be quickly identified. 

## Sql Server conditions that affect SMO scripting performance

### Full text index fragmentation

See https://support.microsoft.com/en-us/help/4045273/full-text-indexes-population-completes-slowly-in-sql-server 
The queries that SMO uses to enumerate tables and indexes can be slowed down immensely by non-merged full text indexes. It's important to follow the guidance in that KB for structuring your full text indexes to avoid slowing down SMO (and by extension SMO-based apps like SSMS and Azure Data Studio). 