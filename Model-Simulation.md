An example notebook showing how to run an UrbanSim simulation is available [here](http://nbviewer.ipython.org/gist/fscottfoti/172052e24409f3a75a22).  As an UrbanSim client this notebook is often your first exposure to using UrbanSim.  Executing the cells of this simple notebook will run an entire simulation and save the output for later exploration.

The first few lines read in the [models](wiki/models) and [dataset](wiki/dataset) modules and give the location of the HDF5 file which contains most of the necessary data.  Next the accessibility networks are pre-processed.

All of the models are run from cell 5.  In fact, this is just a list of model entry points and the number of years for which to run the simulation.  A user can adjust the models that are included and the number of years as necessary.  In addition, the user can set the scenario name by adding the line "dset.scenario = NAME" (not included in the example).

This example shows sample output, a few lines of which are output by each of the models that are executed.

The final cell writes the output to an HDF5 file for exploration of outputs.  The output is the essentially the same schema as the input - it typically includes the parcels, buildings, households, and jobs that are the typical inputs to UrbanSim.  

Over the 30 years, new households and jobs are added to match the control totals, prices change to match the predictive variables, and locations adjust as households and jobs move around the region.  Buildings are also added where prices make development profitable and where demand is sufficient.

Note that this example only writes out the *final* year's data.  To write output every year our ever N years, just move the "save_output" command in to the for loop.