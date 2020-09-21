**Welcome to the Bacterial Pesticidal Protein Database Resource Center (BPPRC) wiki!**

**Admin Documentation**

What are the softwares required to run the BPPRC site?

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


2. 