The web application requires a CSV with a specific headers to show the annotations. In this page we will show the entire process to generate them.

We will start from a DBpedia release. For example, we will choose the version [2016-04](http://downloads.dbpedia.org/2016-04/). For each language we will need three different graphs:

* DBpedia URIs graph
* Reified URIs and Literals graph
* RML graph

For the english language, we can download the dataset from this URI: [literals](http://downloads.dbpedia.org/2016-04/core-i18n/en/mappingbased_literals_en.ttl.bz2) and [objects](http://downloads.dbpedia.org/2016-04/core-i18n/en/mappingbased_objects_en.ttl.bz2). Those two triples files should be loaded into the triple store under the URI `http://dbpedia.org/`.

The reified graph is the result of the reification process from a .tql file. For the english language, we are interested on those two graphs: [literals](http://downloads.dbpedia.org/2016-04/core-i18n/en/mappingbased_literals_en.tql.bz2) and [objects](http://downloads.dbpedia.org/2016-04/core-i18n/en/mappingbased_objects_en.tql.bz2). After unzipping the files, they should be processed with the [graph_reif](https://gist.github.com/nandana/7cea0f4d990696465e9b4b21e5f1485e) script. The triples generated should be loaded into a triple store under this URI: `http://dbpedia.org/r`

The RML graph can be obtained on this URI: [http://mappings.dbpedia.org/server/mappings/en/pages/rdf/all](http://mappings.dbpedia.org/server/mappings/en/pages/rdf/all). Make sure you select the correct language code in order to get the correct triples. They should be loaded into a triple store under this graph URI: `http://dbpedia.org/rml`.

All this process should be repeated for each language.

