1. create an elasticsearch instance and connect to it
2. create an index and give it a name
3. create a mapping, put it into elastic search, and associate it with your index and document type
4. bulk import documents as json lines interleaved with action prefix json lines
5. now you should be able to check the status (should be green) 
6. create a kibana instance
7. point kibana at your elasticsearch index, and start searching

Notes to keep in mind: 
- 'indexing' in elasticsearch-ese means: Break down data into tokens & metadata. It's not equivalent to storage. Storage is an option you can and should turn off for large documents that aren't going to contain useful tokens, like images and videos, which can still be retrieved later by indexing their related metadata. 

- we may need to define different document types for older/newer versions of .ipynb files  