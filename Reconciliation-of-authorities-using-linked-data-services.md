
## Prior LD4L-1 project

Some authority linked data conversions were developed in the LD4L-1 project, see:
- https://github.com/ld4l/marc2linkeddata

This explored how some OCLC linked data services can help to resolve authorities (agents) with OCLC works. We can also use OCLC identifiers in catalog records to reconcile instances and works, possibly using OCLC linked data systems to facilitate identification of works in BF2 data. For example, review what fields OCLC add to their works, e.g.
- http://worldcat.org/entity/work/id/796991413

### Additional resources

Also consider the OCLC/VIAF research project to link VIAF with dbpedia, e.g.
- https://github.com/dbpedia/links/tree/master/links/dbpedia.org/viaf.org

Also interesting commentary and code on VIAF (may be outdated now) in these pages:
- https://gist.github.com/nichtich/832052
- https://inkdroid.org/2012/05/15/diving-into-viaf/

### Discussion points

We discussed this and related issues of harvesting LOD resources, both during batch conversions of existing records and for creation of new records.  We identified that LOD systems will need to expose and maintain reconciliation systems; a possible topic for the LD4* partners is to identify common needs to support reconciliation, both internally and across institutions. There could be useful collaboration around defining a reconciliation API and related implementation work.  We also identified that LOD resources like sameas.org can provide useful LOD linking services.
