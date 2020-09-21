**Welcome to the Bacterial Pesticidal Protein Database Resource Center (BPPRC) wiki!**

**Admin Documentation**

What are the softwares required to run the BPPRC site?

1. [Celery](https://docs.celeryproject.org/en/stable/index.html) is an open-source asynchronous task queue or job queue which is based on distributed message passing. It supports scheduling too. The message-broker for celery here is [Redis](https://redis.io/).

* How to run Celery from the base project directory? Here, it will be _~/database/_ django base directory <br/>

    _celery worker -A BPPRC --loglevel=info_

* How to start Redis server? <br/>

   _sudo service redis start_

* How to check the status of Redis server? <br/>

   _sudo service redis status_


2. 