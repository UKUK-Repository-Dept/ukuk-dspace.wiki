## Connecting to SOLR

To access DSpace SOLR index, one must follow instructions provided in [DSpace offical documentation](https://wiki.lyrasis.org/display/DSPACE/Solr#Solr-ConnectingtoSolr).

## SOLR example queries

### Disclaimer

* `jq` is used for formating output when we're using cURL to query DSpace SOLR
* `search.resourcetype:2`: means, that we are searching for `DSpace items`

### Number of items by specific dc.type

`q`: `search.resourcetype:2 AND dc.type:"[your-document-type]"`
`rows`: `0`
`fl`: `numFound`

### Number of items issued in a given year archived in a given community

`curl "[$server-address/solr/search/select?q=search.resourcetype:2+AND+location.comm:[$community-ID]+AND+dateIssued.year:[$year-issued]&wt=json" | jq '.response.numFound'`

### Number of items issued in a given year archive in a given collection

`curl "[$server-address]/solr/search/select?q=search.resourcetype:2+AND+location.coll:[$collection-ID]+AND+dateIssued.year:[$year-issued]&wt=json" | jq '.response.numFound'`