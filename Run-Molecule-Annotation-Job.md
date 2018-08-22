Once you have successfully installed SM engine and its dependencies you can start a molecule annotation job with the command
    
    cd ~/sm
    python scripts/run_molecule_search.py dataset_name /path/to/dataset/folder /path/to/dataset/config.json

**/path/to/dataset/folder** should contain two files: **.imzML** and **.ibd**. Names for **.imzML** and **.ibd** files
should be identical. **config.json** is a file with parameters for the molecule annotation job of the form
 
    {
      "database": {
        "name": "HMDB"
      },
      "isotope_generation": {
        "adducts": ["+H","+Na","+K"],
        "charge": {
            "polarity": "+",
            "n_charges": 1
        },
        "isocalc_sigma": 0.01,
        "isocalc_pts_per_mz": 10000
      },
      "image_generation": {
        "ppm": 2.0,
        "nlevels": 30,
        "q": 99,
        "do_preprocessing": false
      }
    }


**database.name** is a specific name of a database that you would like to search through. Default one is HMDB.
If you want to add your own one please refer to the next section.

**isotope_generation** is a section specific for [pyMSpec](https://github.com/alexandrovteam/pyMS) library.

**image_generation** is a section specific for [pyImaingMSpec](https://github.com/alexandrovteam/pyIMS) library.

To explore the results of a job start the web application
 
    cd ~/sm
	python webapp/webserver.py --config conf/config.json --port 8090
	
Open [http://localhost:8090](http://localhost:8090) url address in a browser