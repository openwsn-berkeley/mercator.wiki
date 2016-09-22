The [MercatorCli application](https://github.com/openwsn-berkeley/mercator/blob/master/code/software/app/mercatorCli.py) allows to manually test the firmware.

## Run the application
```
python mercatorCli.py
```

## Connect to the mote:
You must first connect to the mote to run the tx, rx, st, l, and id commands.
```
> c <serialport>
```
Where <serialport> is the mote serial port (/dev/ttyUSB1, COM1 ...)

## List the connection motes:
```
> c <serialport>
```

## Tell the mote to start the transmission process:
```
> tx <serialport>
```

## Tell the mote to start the reception process:
```
> rx <serialport>
```

## Tell the mote to go in idle state:
```
> id <serialport>
```

## Get the mote current status:
```
> st <serialport>
```
You should obtain something like:  
```{'status': 3, 'type': 2, 'mac': (5, 67, 50, 255, 2, 218, 19, 97), 'numnotifications': 1}```  
Refer to [the firmware](https://github.com/openwsn-berkeley/openwsn-fw/blob/develop/projects/common/03oos_mercator/03oos_mercator.c) for the status code.