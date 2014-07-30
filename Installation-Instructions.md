Install software

* Create GitHub id
* Install GitHub client for your OS
    * https://windows.github.com/
    * https://mac.github.com/
* Clone UrbanSim (using GitHub client)
    * https://github.com/synthicity/urbansim.git
    * you should also clone your region-specific repo if there is one (link will be provided by Synthicity)
* Install Anaconda as the python distribution (highly recommended, but not strictly required)
    * https://store.continuum.io/cshop/anaconda/
* Install UrbanSim
    * open the terminal, cd to the urbansim directory, run “python setup.py develop”.  We promise this is the ONLY time you will ever use the console/terminal.
    * eventually this will become an easy_install package

Optional steps

* Data
    * It's generally helpful to have parcel and building tables, your synthesized population, and a dataset of jobs in the city/region to create a full UrbanSim implementation, though data needs are quite specific to the intent of the modeler.
    * Clients can also hire Synthicity for data development tasks to create relationships between tables in the way we consider "best practice."  Data will be stored on a web server for communication with clients, and can include multi-modal transportation networks and policy assumptions as needed.

* Python editor
    * Generally we prefer PyCharm and Sublime.  If you're an active UrbanSim developer we can share with you our "open source" PyCharm license.  Sublime is free for all.

* Installation of network packages - i.e. urbanaccess
    * Unzip pyaccess.zip available at the link below into anaconda/lib/python2.7/site-packages. 
    * https://www.dropbox.com/s/jjoizgcwfdgf81f/pyaccess.zip
    * We are working on a Windows installer for the urbanaccess package

* Execute models
    * start the ipython notebook browser from the command line using "ipython notebook"
    * Run "import urbansim" to test the installation
    * Or double click on ipython notebook icon in the client repo - there will typically be notebooks for standard UrbanSim workflows, e.g. estimation, simulation, exploration, and others.

* To update code from github
    * Go to github client, double click on specific repo, and click on “sync branch”
    * If the dependencies have changed when you update, you might need to "python setup.py develop" again to update the set of packages available to urbansim.  It can't hurt to run it and is usually a good habit to form.