## Setup Virtualenv

We highly recommended to use [Virtualenv](https://virtualenv.pypa.io/en/latest/) to manage the python environment for probr-core. After cloning the project, create a virtual environment for probr outside the probr-core directory:

```
virtualenv .env_probr
```

Activate the virtual python environment:
```
source .env_probr/bin/activate
```

## Install Probr-Core

Go into the `probr-core` directory.
Now install the python dependencies of the project:

```
pip install -r requirements.txt
```

Now, install the frontend and web dependencies using bower:

```
bower install
```

You're pretty much set to start probr-core at this moment. What is left to do is:

Create the DB tables:

```
python manage.py migrate
```

Create an admin user for the Django webproject:

```
python manage.py createsuperuser
```

Make sure the mongodb deamon is running:

```
mongod &
```

Also, the redis-server must be running before you can use probr-core

```
redis-server &
```


## Start-up

Finally, you're ready to start your probr-core server by running:

```
python manage.py runserver
```

In order for the data to be processed and entered into the database, you need to start
the celery worker:

```
celery worker -A probr
```

And you can check it out by visiting `http://localhost:8000`.