## Table of Contents:
1. [Running the System](#Running-the-System)
2. [Configuring the System](#Configuring-the-System)
3. [Endpoints](#Endpoints)
4. [System Description](#System-Description)

## Running the System

### ...for the first time
1. Install the required packages listed in [requirements.txt](https://github.com/jschluger/CRAFT-backend/blob/master/requirements.txt).
2. Start the server by running `$ python run.py` on the command line from the root directory of the project.

### ...subsequently
* If you want to restart the server by loading data computed the last time the server was running, run `$ python run.py --start_from_backup` from the root directory of the project.
* If you want to restart the server with no initial data, run the following commands from the root of the project:
  1. `$ rm data/*.pkl`
  2. `$ python run.py`

## Configuring the System
The server can be configured by modifying variables in [data.py](https://github.com/jschluger/CRAFT-backend/blob/master/data.py). Your options are:
- `p` is number of posts to download from reddit on each update.
- `run craft` is whether or not an update runs craft or uses dummy prediction scores. You may want to set this to false for development to purposes, but it should be true for deployment. 
- `update_cron` is the cron schedule for updates, passed as arguments to scheduler.add_job. See documentation in [the official apscheduler docs](https://apscheduler.readthedocs.io/en/stable/modules/triggers/cron.html), or uncomment one of the provided options for `update_cron`. 

The behavior of the flask application itself is configured in [`server/__init__.py`](https://github.com/jschluger/CRAFT-backend/blob/master/server/__init__.py). Important configurations are:
- `app.config['DEBUG']` **must** be set to `False` before deploying the server. Set to `True` during development.

See other possible configurations for the flask application in [the official flask docs](https://flask.palletsprojects.com/en/1.1.x/api/). 

## Endpoints
### `/viewtop` - POST
* **Description**: Get a list of the top k most likely to derail conversations based rankings computed during the latest update occuring before time t. Does not require running CRAFT at the time a request is made. If there are less than k conversations stored in the list of computed rankings, reply with all the conversations available. 
* **Intended Use**: To send previously computed CRAFT rankings to a client; e.g., for the demo, the front end will request this endpoint every time the webpage is loaded. 
* **Parameters**: 
  * `k`: integer number of conversations to return. If k=-1, return all conversations. If k is not provided, return the top 20 conversations.
  * `t`: integer UNIX time specifying which update to return results from. Will return results from the latest update which occurred before t. If t is not provided, return results from the most recent update.
* **Returns**: json in the following form:
```
{‘when’: <UNIX time of update used to supply data>,
 ‘ranking’: <sorted by score, length is min(k,number of stored conversations>
     [ [<CRAFT derailment prediction score>, <link to conversation on reddit>], … ]
 }
```
* **Error Handling**: If any errors occur during processing, returns `{‘when’: -1, ‘ranking’: null }`

### `/viewtimes` - POST
* **Description**: Get a list of all the update times stored on the system.
* **Intended Use**: To fetch the past update times, so a client can then ask for scores produced at valid past update times.
* **Returns**: json in the following form:
```
{ ‘times’: <sorted by time>
     [ unix time of the first update, unix time of the second update, … ]
 }
```

## System Description
At regular time intervals, download the first p posts from r/changemyview hot section. Parse the comments in these posts into a convokit corpus, run CRAFT on the corpus to generate derailment scores, update the data structures and back up the data structures to the pickle files in [the data folder](https://github.com/jschluger/CRAFT-backend/tree/master/data). 

Maintain the data structures [`POSTS`](https://github.com/jschluger/CRAFT-backend/blob/2f2f22d279e9525f835b04138562d0fd699a0699/data.py#L23) and [`SCORES`](https://github.com/jschluger/CRAFT-backend/blob/2f2f22d279e9525f835b04138562d0fd699a0699/data.py#L22):
* For each update time `t`, `SCORES[t]` is a list of (CRAFT score, Leaf comment) tuples for each conversation processed during that update, sorted in decreasing order by CRAFT score. 
* For each post `P` ever seen, for each update time `t` in which `P` was seen, for each conversation in the comments of `P` with leaf comment `C`, `POSTS[P][t][C]` is the index of conversation `C` in the list `SCORES[t]`.

