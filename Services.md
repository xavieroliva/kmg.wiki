### FILESYSTEM
* **[[filecsv]]**(value,headers,separator,fields,filter) as properties[]
* **[[fileload]]**(filename) as content
* **[[folder]]**(folder,pattern,extension) as file_properties
* **[[filepattern]]**(filename,pattern,fields) as properties[]
* **[[filepatternline]]**(filename,pattern,fields) as properties[]
* **[[filerow]]**(filename) as properties[]
### SHELL
* **[[cmd]]**(command) as content
### HTTP
* **[[http]]**(method,url,publisher_results,publisher_errors,publisher_headers,publisher_status)
### DATABASE
* **[[mysqlsql]]**(sql,fields)
* **[[mysqltable]]**(schema,table)
* **[[neo4j]]**(cypher,cypher_file)
* [elasticsearch](index,key,properties)
### PATTERN
* **[extract](value,pattern,fields)**
* **[token](metastring,metastring_file,fields,token_start,token_end)**
* [path]()
### MAPVALUES
* map
* **mapnode(label,code,name)**
* **maprelationship(source_label,source_code,relationship_type,target_label,target_code)**
### FLOW
* **filter(operand_left,operator,operand_right,publisher_true,publisher_false)**
* case()
### GRAPH
* [[node]]()
* relationship
### CALCULATE
* metric