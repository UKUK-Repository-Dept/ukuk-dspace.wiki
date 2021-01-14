## Connecting to SOLR

To access DSpace SOLR index, one must follow instructions provided in [DSpace offical documentation](https://wiki.lyrasis.org/display/DSPACE/Solr#Solr-ConnectingtoSolr).

## SOLR example queries

### Number of items by specific dc.type

`q`: `search.resourcetype:2 AND dc.type:"[your-document-type]"`
`rows`: `0`
`fl`: `numFound`