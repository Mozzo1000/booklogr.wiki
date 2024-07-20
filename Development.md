This document is intended to get you started developing and contributing to `booklogr` as quick as possible.

# Prerequisites
You will need to have the following installed on your computer:
* [Python 3](https://python.org/)
* [Docker](https://docker.com)
* [NodeJS](https://nodejs.org/)

# Getting started
A few steps need to be taken before starting development on the front- and backend.

## Backend
The backend consists of three parts, the API which is a Python Flask server, an accompanying database running PostgreSQL and an authentication service using [Auth Server](https://github.com/Mozzo1000/auth-server).

### Setup environment variables
Copy `.env.example` file and name it `.env`in the root folder. You do not need to change anything unless you want to or run into problems. See [ENV variables](https://github.com/Mozzo1000/booklogr/wiki/ENV-variables) for more information.

### API
First, make sure you have [poetry](https://python-poetry.org/) installed. If you do not have `poetry` installed run, `python -m pip install poetry`.

From the `api` folder, install all dependencies by running,
```
poetry install
```

### Start API server
From the `api` folder run the following to start the development API server:
```
poetry run flask run
```
If you aren't going to develop anything on the API side then you can instead run `docker compose up booklogr-api`. This will spin up an API server on port 5002. 

### Database & authentication
From the root folder run the following to retrieve the latest docker images and setup the PostgreSQL database and authentication server:
 ```
 docker compose up booklogr-db auth-db auth-api
 ```

Once the services are up and running, run the following to add all necessary tables to the `booklogr` database:
```
poetry run flask db upgrade
```

## Frontend
The frontend is a React website that communicates to the API to retrieve and send information.

From the `web` folder run the following to install:
```
npm install
```
### Setup environment variables
Copy `.env.example` file and name it `.env`in the `web` folder. You do not need to change anything unless you want to or run into problems. See [ENV variables](https://github.com/Mozzo1000/booklogr/wiki/ENV-variables) for more information.

### Start the frontend server
From the `web` folder run the following to start the development frontend server:
```
npm run dev
```

You should now be all good to go in order to start developing. If you have any questions or problems, feel free to get in contact by opening a issue.