This page explains how to generate files that will be used by the visual application.  
We show how to run the different preprocessing scripts and where the results are generated.

All the scripts to preprocess the datasets are located in `datasets/scripts/`

## PDR over Frequency

Lets say we want to plot the PDR over the different frequencies for one particular emitter.  
Go to the scripts folder and run the following:

```
python pdr_freq.py grenoble 05-43-32-ff-03-d6-c0-68
```

The script will read the raw `grenoble.csv` file located in `datasets/raw/` and generat a file called `05-43-32-ff-03-d6-c0-68.csv` under the folder `datasets/processed/grenoble/`