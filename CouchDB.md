If you are an UrbanSim user that uses numerous .json files to configure all of your models, there are a few great ways to store and share them.  Although github is our method of choice as it is natively a multi-user system with appropriate permissions and a record of all updates ever made, CouchDB is a fun alternative.

CouchDB is a document database designed explicitly for storing and querying json documents.  If our example is still running you can visit it [here](http://paris.urbansim.org:5984/_utils/database.html?mrcog).  The great part about CouchDB is that the entire db interface is RESTful, so to access the residential hedonic in the mrcog database, simply go to this link in your browser [http://paris.urbansim.org:5984/mrcog/residential%20hedonic](http://paris.urbansim.org:5984/mrcog/residential%20hedonic).

This can also be accessed with the following Python code:

```python
import couchdb
db = couchdb.Server("http://paris.urbansim.org:5984/")['mrcog']
model_config = db['residential hedonic']
```

And that's all there is to it.  Pretty cool.