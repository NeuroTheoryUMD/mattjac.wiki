Within 'screen' on remote machine, run the jupyter notebook mapped to a particular port of your choice:

`jupyter notebook --no-browser —port=4567`

SSH tunnel on local machine to the same port(s):

`ssh -N -L 4567:localhost: 4567 mattjac@MT`

You then have to put the code from the remote machine jupyter notebook into the browser on the local machine.