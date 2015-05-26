It's been a while since I set up a django project. Luckily, I had a script file "spacescout_buildout.sh" which serves as a great guidance for me when I try to set up the labstats project.

### Step 1:

Go to your spacescout_builds directory. If you don't have it, clone this repository and `cd` into it:

    git clone https://github.com/uw-it-aca/spacescout_builds
    cd spacescout_builds

Clone the repository specifically for labstats:

    git clone https://github.com/uw-it-aca/spacescout_labstats
    cd ..

### Step 2:

Create a virtualenv in the labstats_proj directory:

    virtualenv --no-site-packages labstats_proj

### Step 3:

Copy the configuration file:

    cp configs/dev/labstats_local_settings.py labstats_proj/labstats_proj/local_settings.py

Edit the configuration file:

    vim labstats_proj/labstats_proj/local_settings.py

Make sure to edit the following.

* _SS_WEB_SERVER_HOST_: The URL of the spotseeker_server you are running on - e.g. http://localhost:4000

* _SECRET_KEY_: Unique random string that is impossible to remember. You don't need to remember it.

* _LABSTATS_URL_: Set this to the URL of the LabStats server you're making requests to (Set it to an empty string is okay).

* _LS_CENTER_LAT _(string) Latitude for a center point to begin the search for Spaced to update from.

* _LS_CENTER_LON_ (string) Longitude for a center point to begin the search for Spaced to update from.

* _LS_SEARCH_DISTANCE_ (string) The distance from the center point in meters to search.

Some sample settings: LS_CENTER_LAT = '47.655003' LS_CENTER_LON = '-122.306864' LS_SEARCH_DISTANCE = '3000'

Note: If you don't see any of the above setting items, just append it to your local_settings.py file.

### Step 4: 
Install requirements:

    cd labstats_proj
    source bin/activate
    pip install -r spacescout_labstats/requirements.txt

Check if you have the 'run_labstats_daemon' and 'stop_labstats_daemon' commands by doing

    ./manage.py help

You should have them.

### Step 5: 
Run it.

    ./manage.py run_labstats_daemon

If you encounter this error:
    
    No handlers could be found for logger "spacescout_labstats.management.commands.run_labstats_daemon"

Edit your settings.py:

    vim labstats_proj/settings.py

Change the value of 'LOGGING' to the following:

    LOGGING = {
         'version': 1,
         'disable_existing_loggers': False,
         'filters': {
         'require_debug_false': {
         '()': 'django.utils.log.RequireDebugFalse'
         },
     },
     'handlers': {
         'mail_admins': {
         'level': 'ERROR',
         'filters': ['require_debug_false'],
         'class': 'django.utils.log.AdminEmailHandler'
         },
         'console': {
         'level': 'WARNING',
         'class': 'logging.StreamHandler',
         },
     },
     'loggers': {
         'django.request': {
         'handlers': ['mail_admins'],
         'level': 'ERROR',
         'propagate': True,
     },
     '': {
         'handlers': ['console'],
         'level': 'WARNING',
         'propagate': True,
     },
     }
    }

### Step 6:
Check if an instance of the labstats daemon is running:

    ps ax | grep labstats