1. Run [json-minify](https://www.npmjs.com/package/json-minify) on the .ipynb of interest, e.g.  
 
    `json-minify testnb.json > minified.json`

2. use cat to add a line of json-formatted 'action' for bulk import, where the action is create or index:  

     >testprefix: {"index": {"_index": "test", "_type": "type1", "_id":"1"}}  

     `cat testprefix.json minified.json > testbulk.json`

3. use curl to upload one or more notebooks to a running instance of elasticsearch, 
where the action lines are interleaved with minified notebooks:  

     `curl -s -XPOST localhost:9200/_bulk --data-binary @testbulk.json`

4. It should say how many items it 'took'. Status should be 201 = 'successful indexing'. Query to check source (testquery.txt), or navigate to localhost:9200/_status 

