This page details how to run an experiment on the IoT-LAB platform, and store the results into this repository.

# Preparing for an experiment

1. Make sure you have an an account on IoT-Lab (https://www.iot-lab.info/testbed/signup.php).
1. In order to run the experiment in the repository, a few things have to be configured before run the experiment.
1. Create a profile called **Test**, with Node architecture field set on WSN430 and the other fields as you like.
1. Configure your SSH public key to log in SSH serve.
1. After that, log-in into SSH server (rennes preferred) and clone the mercator repository: 
`git clone https://github.com/openwsn-berkeley/mercator.git`

# Loading Firmware

TODO

# Running an Experiment

Go into mercator folder `cd mercator/software/bin/` and execute `python automatize.py`, this script will create an experiment from `experiment.json` inside the `experiment/` folder. It will configure the last mote as the transmitter, the others as receivers.

# Committing Results

TODO