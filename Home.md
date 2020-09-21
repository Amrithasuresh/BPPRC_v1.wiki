**Welcome to the Bacterial Pesticidal Protein Database Resource Center (BPPRC) wiki!**

**Admin Documentation**

What are the softwares required to run the BPPRC site? [Linux]

1. [Celery](https://docs.celeryproject.org/en/stable/index.html) is an open-source asynchronous task queue or job queue which is based on distributed message passing. It supports scheduling too. The message-broker for celery here is [Redis](https://redis.io/).

* How to install [Celery](https://pypi.org/project/celery/)? <br />

    `pip install celery`

* How to run Celery from the base project directory? Here, it will be _~/database/_ django base directory <br/>

    `celery worker -A BPPRC --loglevel=info`

* How to install the [Redis server](https://redis.io/topics/quickstart)? <br />

    `wget http://download.redis.io/redis-stable.tar.gz` <br />
    `tar xvzf redis-stable.tar.gz` <br />
    `cd redis-stable` <br />
    `make` <br />

* How to start Redis server? <br/>

   `sudo service redis start`

* How to check the status of Redis server? <br/>

   `sudo service redis status`


2. [PostgresSQL](https://www.postgresql.org/) is a powerful, open source object-relational database system.

* How to [install PostgreSQL](https://djangocentral.com/using-postgresql-with-django/) PostgreSQL? <br/>

   `sudo apt-get install python-dev` <br/>
   `sudo apt-get install postgresql-server-dev-9.1` <br/>
   `sudo apt-get install python-psycopg2 - Or sudo pip install psycopg2` <br/>
   `sudo apt-get install postgresql pgadmin3`  <br/>

* Change default password

    ` sudo su <br/>
      su postgres -c psql postgres <br/>
      ALTER USER postgres WITH PASSWORD 'YourPassWordHere'; <br/>
      \q` <br/>

* Create the database

    `sudo su` <br/>
    `su postgres -c psql postgres`<br/>
    `CREATE DATABASE dbname;`<br/>
    `CREATE USER djangouser WITH ENCRYPTED PASSWORD 'myPasswordHere';` <br/>
    `GRANT ALL PRIVILEGES ON DATABASE dbname TO djangouser;` <br/>

* Settings.py file

    `DATABASES = { `<br/>
         `'default': { `<br/>
         `'ENGINE': 'django.db.backends.postgresql_psycopg2',` <br/>
         `'NAME': 'dbname', `<br/>
         `'USER': 'postgres', `<br/>
         `'PASSWORD': 'postgres', `<br/>
         `'HOST': '', `<br/>
         `'PORT': '', `<br/>
       `}` <br/>
     `}` <br/>


3. 

   