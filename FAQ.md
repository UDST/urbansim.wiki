**_It looks like your using a bit of jinga in this version. What is the motivation for this? Is this to make the system easier to port into a web interface?_**

Jinja in this case is not actually to make it easier to use on the web.  In fact it's a way to make the models more transparent.  By having templates and generating model files, you can now see pretty much all the code necessary to run a model with very little indirection, but have everything be completely parameterized.  This way when something goes wrong (and it always does, as we know), all you have to do is add debug statements to the model file rather than go digging in UrbanSim.  Basically the expectation is that you would never have to go into the modules to debug code (e.g. the MNL estimation code or interaction dataset) but one frequently is forced to go to the level of the model, printing out stats on the estimation data, or checking to make sure dataframes get updated.  It's ugly to write jinja code, but it makes the models really simple and elegant after generation.  

For instance, a model file like this:

https://github.com/fscottfoti/bayarea/blob/master/configs/rsh.json

gets turned into these:

https://github.com/fscottfoti/bayarea/blob/master/models/rsh_estimate.py
https://github.com/fscottfoti/bayarea/blob/master/models/rsh_simulate.py