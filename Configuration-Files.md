Models can be configured directly in [Python code](http://synthicity.github.io/urbansim/models/regression.html) but the preferred method is to set up an [entry point](https://gist.github.com/fscottfoti/98ce13f9abc93e59b255#file-models-py-L55) that uses a [YAML](http://en.wikipedia.org/wiki/YAML) configuration file.  

The configuration file used in this example is available [here](https://gist.github.com/fscottfoti/8bfeb7b83f4d7bfdfa8d).

Notice that the parameters "name", "fit_filters", "predict_filters", "model_expression", and "y_transform" are the *exact* same parameters provided to the object in the [api](http://synthicity.github.io/urbansim/models/regression.html).  In fact, the API documentation also documents the YAML although an example is a great place to get started while using the API pages as a reference.

YAML can also be used to define [location choice models](https://gist.github.com/fscottfoti/7b155dad8a681d249c79) and even [accessibility variables](https://gist.github.com/fscottfoti/1ba239819fe5a435e000).

As can be seen, these configuration files are a great way to separate specification of the model from the actual infrastructure that stores and uses these configuration files and the data which gets passed to the models, both of which are defined in the [models.py](Models) file.
