## Basic steps for workflow:

1. create an elasticsearch instance and connect to it
2. create an index and give it a name
3. create a mapping, put it into elastic search, and associate it with your index and document type
4. bulk import documents as json lines interleaved with action prefix json lines
5. now you should be able to check the status (should be green) 
6. create a kibana instance
7. point kibana at your elasticsearch index, and start searching

## Notes to keep in mind: 

- Although elasticsearch will index your documents for you, it will be making a best guess about your data types, and that's not necessarily ideal. 

- It's better to use a 'mapping', which is a template that gives elasticsearch any special instructions about data types, beyond the default rules it uses for guessing (see below). 

- Better to try to define the major things you'll want in your mapping before you start adding documents, since you can't delete/modify anything in a mapping, you can only append to it. If you find that you have to delete the mapping and start over, all the documents you have imported previously will have to be reindexed. 

- 'indexing' in elasticsearch-ese means: Break down data into tokens & metadata, using an analyzer (can be the  default analyzer, or one of the other standard Lucene analyzers). 

- 'tokens' are usually words or word-parts, but can be boolean or other values. 

- Indexing is not equivalent to storage. Storage is an option you can and should turn off for large documents that aren't going to contain useful tokens, like images and videos, which can still be retrieved later by indexing their related metadata. 

- 'analyzed' refers to whether or not the data are broken down into tokens using an analyzer. This makes sense for text, but not for binary data types. 

- The 'analyzer' can be set in the configuration file(s) for your elasticsearch instance, e.g. you might want to edit your elasticsearch/config/elasticsearch.yml to contain something like this: 

>
       suggest_analyzer:
       type: custom
       tokenizer: whitespace
       filter: [standard, lowercase, shingle]
       char_filter: html_strip

Alternatively, the analyzer can be defined on a per-index basis, similar to adding a mapping to an index. 

- 'include_in_all' relates to whether the data are stored for later analyses on the fly. Again, turn this off for data types that are not going to be broken down into tokens. 

For example, to really save space with categories where you know the value is not going to be searchable:
 
    "png": {
                                    "type": "binary",
                                    "include_in_all": false,
                                    "indexed": "not_analyzed",
                                    "store": "no"
    } 


**For some data types, later searching will be faster if you save it in multiple forms.** 

For example, for chunks of text where you suspect you're going to want to search within strings using both tokenized keywords and phrases ("whole phrases like this") or 'shingles' (phrases+joined+from+single+words+like+this) that you might concoct later on demand, it's better to store both the tokenized 'string' values and the raw 'not_analyzed' text: 

     "input": {
                              "type": "string",
                              "fields": {
                                  "raw": {"type":"string", "index": "not_analyzed"}


***


- to do: we probably want to define different document types for older/newer versions of .ipynb files  