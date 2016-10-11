The [MercatorRunExperiment application](https://github.com/openwsn-berkeley/mercator/blob/master/code/software/app/mercatorRunExperiment.py) allows to reserve the nodes and run the experiment.

## Run the application
```
python mercatorRunExperiment.py <SITENAME>
```
Exemple:

```
python mercatorRunExperiment.py grenoble
```

The application uses the file corresponding to the given testbed name located in the `testbeds/` folder.
Each testbed configuration file contains the nodes name and the associated firmware.

## Options

```
[-d DURATION]: set the duration of the experiment (TODO: this should be done dynamically)
[-e EXPID]: use existing experiment (no node reservation)
[-l]: run the experiment in local (uses the experiment/local.json file)
```