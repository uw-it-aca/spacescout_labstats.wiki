### Step 1 Install scout-vagrant:

If you don't have it, follow the instruction:

    https://github.com/uw-it-aca/scout-vagrant

### Step 2 change server auth settings:

In a new terminal...

    $ vagrant ssh

    vagrant@vagrant $ cd /vagrant/venv-server
    vagrant@vagrant $ source bin/activate
    (venv)vagrant@vagrant $ cd serverproject/serverproject

Open the settings.py, for the purpose of testing:

    SPOTSEEKER_AUTH_MODULE = 'spotseeker_server.auth.all_ok'
    SPOTSEEKER_AUTH_ADMINS = ['demo_user']

Make sure the value of SPOTSEEKER_AUTH_ADMINS matches the value in all_ok.py.
   
    cd /vagrant/venv-server/src/spotseeker-server/spotseeker_server/auth

    def authenticate_user(*args, **kwargs):
    ....
    username = getattr(settings, 'SPOTSEEKER_AUTH_ALL_USER', 'demo_user')

### Step 3 Setup k2 daemon:

In a new terminal...

    $ vagrant ssh
    vagrant@vagrant $ cd /vagrant/venv-labstats
    vagrant@vagrant $ source bin/activate
    (venv)vagrant@vagrant $ cd labstatsproject

### Step 4 install python requests package:

    $ pip install requests

### Step 5 run k2:

Make sure you have update the extended info in the django admin.
k2 api can be accessed directly by https://stf-k2.cac.washington.edu/public/maps-avail.json?noredir=1

    $ ./manage.py run_k2_daemon

### Step 6 check k2 is running:

    $ ps aux | grep k2_daemon


   



 
    