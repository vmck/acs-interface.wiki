## THIS SHOULD BE DONE ONLY ONCE - AT DEPLOYMENT TIME

### Settings file

The settings file can be found in ```interface/settings.py```.
In that file, there are specified different variables that are used at runtime to control a specific behavior.

### Variables List
* ```DEBUG``` - used for debugging purposes - **NOT** intended to be used in production
* ```PROFILE``` - used for profiling - **NOT** intended to be used in production - [silk](https://silk.readthedocs.io/en/latest/) it is used for this
* ```BLOCK_SIZE``` - the size of a chunk of data, it is used when downloading a homework
* ```EVALUATOR_BACKEND``` - select what to use when spinning up the machines for evaluating a homework
* ```VMCK_API_URL``` - used for local testing and for constructing the callback URL that a machine would call when the homework finished testing
* ```SENDTRY_DSN``` - used for reporting possible problems that might happen in **PRODUCTION** - https://sentry.io/welcome/

