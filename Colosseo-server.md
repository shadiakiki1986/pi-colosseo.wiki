The Colosseo server is a [jupyterhub](https://github.com/jupyterhub/jupyterhub) server: Multi-user server for Jupyter notebooks

URL: http://99.81.53.236/ (TODO will later change this to https://colosseo.pischool.com)

Admin: Shadi (main), Joosep, Leander

## First login

All Pi School 2019 q2 users can log into it with their *lowercased* github usernames.

When logging in the first time, enter a [new random password](https://duckduckgo.com/?q=random+password&t=canonical&ia=answer) in the password box and save it for further usage.

To change your password at any time, click [here](http://99.81.53.236/hub/auth/change-password) ([ref](https://github.com/jupyterhub/firstuseauthenticator#how-can-i-change-my-password))

## Running your first notebook and installing dependencies

Click on New / Python3 for a new notebook. If you need a different jupyter runtime, e.g. R, let the sysadmin know.

Enter something like `import pandas as pd` in the first cell and run it.

This will fail the first time, because you don't have `pandas` installed in your user's environment.

Enter `!pip install --user pandas` in a new cell and run it. After successful installation, restart the notebook, and run the previous cell again `import pandas as pd`. It should work now.

The same installation could have been run from a terminal by clicking `New / Terminal` from the home window.

You can use this terminal as you would in a regular ssh session, e.g. to copy files from aws s3 or google drive, etc.

## Server specs

- t2.2xlarge (TODO upgrade to c5.9xlarge)
- 300 GB disk (magnetic)


## Support

Use slack channel `colosseo-server` or just walk up to my desk in the corner near the TV

## How this server was set up

If you'd like to set up your own jupyterhub server like this one, just check instructions at https://the-littlest-jupyterhub.readthedocs.io/en/latest/