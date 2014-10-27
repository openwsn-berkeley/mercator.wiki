This page details how to run an experiment on the IoT-LAB platform, and store the results into this repository.

# Preparing for an experiment

1. The first thing you have to do is create an account in IoT-Lab (https://www.iot-lab.info/testbed/signup.php).
2. In order to run the experiment in the repository, a few things have to be configured before run the experiment.
3. Create a profile called **Test**, with Node architecture field set on WSN430 and the other fields as you like.
4. Configure your SSH public key to log in SSH serve.
5. After that, log-in into SSH server (rennes preferred) and clone the mercator repository: 
`git clone https://github.com/openwsn-berkeley/mercator.git`

# Loading Firmware

TODO

# Running an Experiment

Go into mercator folder `cd mercator/software/bin/` and execute `python automatize.py`, this script will create an experiment from experiment.json inside experiment folder and it'll set the last mote as TX mote and the rest as RX motes.

# Committing Results

TODO