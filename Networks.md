[Networks](https://github.com/synthicity/urbansim/blob/master/synthicity/urbansim/networks.py) are used to compute UrbanAccess accessibility variables.  Although it's encouraged to read the low-level UrbanAccess documentation, Networks provides a high-level interface to do most UrbanAccess operations in a Pandas-centric way.

Computing accessibility variables is quite simple with the Networks interface, an example of which is shown below.  The networks object is initialized with a list of pickled "jar" files (the contents of which are described in the UrbanAccess documentation), a list of "factors" which are used to make impedances equivalent between networks, "maxdistances" which are used to specify the maximum radius by network, and "twoway" which specifies whether edges in the network are bidirectional or directed.  The example below creates one network only, where every impedance is multiplied by 1.0, maximum distances are set to 1500 (meters in this case) and all edges are bidrectional.

Next the variable to be aggregated is retrieved, in this case by calling dset.filter_pois("Restaurants").  Although your function will not be this one, what is important is that "rest" is a DataFrame which has a column called "x" and "y" which specifies where restaurants are located (in the same coordinate system as the network).  Next the call to "net.accvar" uses the default values to compute a sum with linear decay and a radius of 1000 meters.  

**"net.accvar" returns a Pandas Series where the index is the _internal_ node ids, which are a hierarchical index where the first level is the graph number and the second index is the node_ids for this graph.  This is done in order to support being able to add multiple graphs when instantiating the Networks object.  For now, a hierarchical index of internal ids is returned _even if only one graph is passed_.  The important final step of translating to external node_ids is then performed in the last line, which is usually necessary in order to perform joins in subsequent models.**

```python
net = networks.Networks([os.path.join(misc.data_dir(),'osm_bayarea.jar')],factors=[1.0],maxdistances=[1500],twoway=[True])

  # get restaurants
  rest = dset.filter_pois("Restaurants")
  # compute access variable (1km)
  attr = net.accvar(rest,1000)
  # change from the internal node_ids to the external node_ids for use in UC
  attr.index = net.external_nodeids[0]
```

Additional parameters may also be passed to accvar:

accvar(df,distance,node_ids=None,xname='x',yname='y',vname=None,agg="AGG_SUM",decay="DECAY_LINEAR")

* **df** is the DataFrame to pass
* **distance** is the radius for the aggregation
* **node_ids** may be passed if they have already been computed
* **x** and **y** may contain the position of each agent to be aggregated - this should be in the same coordinate system as the network
* **vname** is the name of the variable to be aggregated - e.g. rent or income or population - if it's not passed, all locations are given a value of _1_ as if this is a POI dataset
* **agg** passes (as a string) possible aggregations which are AGG_SUM, AGG_MEAN, AGG_STDDEV
* **decay** passes the decay to apply (as a string) which is one of DECAY_LINEAR, DECAY_EXP, and DECAY_FLAT (no decay)

Networks may also be specified (in)directly in JSON:

This works exactly as just discussed and in previous model descriptions - no further description is needed.  **Remember this will write a DataFrame which is indexed on _internal_ ids which is probably a problem which should be remedied soon.**

```
{
  "model": "networks",
  "writetotmp": "nodes",
  "networks": {
    "filenames": ["osm_bayarea.jar"],
    "factors": [1.0],
    "maxdistances": [2000],
    "twoway": [1]
  },
  "var_lib": {
    "restaurants": "NETWORKS.accvar(dset.filter_pois('Restaurants'),2000).apply(np.log1p)",
    "cafes": "NETWORKS.accvar(dset.filter_pois('Cafes'),2000).apply(np.log1p)",
    "shopping": "NETWORKS.accvar(dset.filter_pois('Novelty'),2000).apply(np.log1p)"
  },
  "ind_vars": ["restaurants","cafes","shopping"]
}
```