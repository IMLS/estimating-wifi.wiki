You should have cloned the repository to your local machine (perhaps to `$HOME/git/estimating-wifi`), installed Docker (and set permissions correctly, etc.), and installed golang. You might also want a development environment of some sort; our team works in tools like `vim` and VS Code from Microsoft; YMMV.

# Building the backend stack

You will need to `cd` into the `imls-backend` directory. There are multiple steps here, but the build process should not have to happen often.

## Building container images

We build our containers on multiple, open source base images. Our `postgres` image is extended with security extensions, and must be built before you can proceed. We are not (yet) hosting it on an image repository for direct pull.

```
docker build -t imls/postgres:latest -f Dockerfile.pgjwt .
```

Once you have built this container, you are ready to bring up the backend.

### Clearing the database

If this is your first run, this is not necessary. We find during development that we often want to completely restart the database backend; that means deleting all of the data and metadata in the DB. Our containers will store the data in a directory called `data`; removing that directory is the easiest way to reset the DB to a pristine state.

```
rm -rf data
```

**WARNING**: If you are unfamiliar with Linux, and you issue that command in the wrong place, you will permanently delete stuff from your system. You have been warned. We're sure we'll make this mistake someday, too, so you'll... be in good company?

### Setting up the Docker environment

To run our stack, you must have a `.env` file in the same directory as the `docker-compose.yml` with values that configure the containers. We cannot commit this file to the repository, so you will need to create it yourself.

Create `imls-backend/.env` using a text editor of your choice, and set values for each of the following variables. You can, if you want, copy-paste the values below directly into the file, and things should "just work."

```
POSTGRES_JWT_SECRET="EmpowerMuseumsLibrariesGrantmakingResearchPolicyDevelopment"
POSTGRES_USER="postgres"
POSTGRES_PASSWORD="imlsimlsimls"
POSTGRES_DB="imls"
DATABASE_URL="postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:5432/${POSTGRES_DB}?sslmode=disable"
```

Yeah, we borrowed the IMLS mission statement for the secret key. **This is for development on LOCAL MACHINES ONLY**. Under no circumstances are these environment variables appropriate for a production environment.

### Running the backend 

Once you have your environment variables in place, you should be able to use the compose file to run the backend for development purposes.

```
docker compose up
```

If this is the first time you are running our stack, a Postgrest (API) and Postgres (DB) base image will be downloaded before launch. The launch sequence involves the API container waiting for the DB container. When the DB container starts for the first time, it will load a substantial amount of SQL from the `init` directory. This *only* happens the first time the containers start up; on all subsequent restarts of the system, the `init` directory is not read. You can learn more about this [from the Postgres container documentation](https://hub.docker.com/_/postgres). (This behavior is built into the base image, and is not the result of our work.)

### Optional: Loading test data

At this point, you have a an empty system. It has no users, no data, and is ready for use... but not easily.

You probably want to load some test data and a test user. This is an optional step. However, if you're new to the stack, or want to do anything interesting at all, you're going to need some data and at least one user.

`cd` to `imls-backend/test`.

We have provided some test data from several libraries, collected in May of 2021. Please note that **the data in the file is not actually from the libraries named in the file**. It is, for all intents and purposes, completely anonymous... but using *fake* library IDs breaks many things, so there's *real* library IDs attached to (essentially) *fake* data.

We have a small script you can run to load that data.

We recommend running this script as follows:

```
source ../.env ; source setup-for-tests.sh
```

This will read in the environment variables for your containers (which we need), and then run a sequence of SQL commands to insert test data as well as create a user. That user is library `KY0069-002` (the [Berea branch of the Madison County Public Libraries](https://www.madisonlibrary.org/locations/berea) in Berea, KY) and the API key for that user is `hello-goodbye`. (One of us was probably listening to a Beatles album at the time.)

## Testing everything

You should now be able to run the unit tests. This is a good test of whether your stack is functional. The tests in this file will only pass if you have loaded the test data in the previous (admittedly optional) step.

First, create a virtual environment.

```
python3 -m venv .venv
```

Activate the environment.

```
source .venv/bin/activate
```

Now, install the tooling for the Python unit tests.

```
pip3 install -r requirements.txt
```

Finally, source the environment variables from before and run the unit tests.

```
source ../.env ; poetry run pytest
```

If all goes well, you'll see all the tests pass.

### Optional: Using a DB browser

People like to poke around databases. We recommend using DBeaver. The community edition will work just fine.

[Instructions for installing DBeaver](https://dbeaver.io/download/).

You will need to create a new database connection. The connection parameters will be the same as in the `.env` file for the docker containers. If you did not modify the environment variables, you should be able to use the username `postgres`, the database should be `imls`, and the password for that database should be `imlsimlsimls`. 

It is beyond these docs to help you use DBeaver; if you are familiar with database browsing tools, it should look familiar... or, be confusing in new and subtle ways.

## What now?

You have now stood up the API and data storage backend. This does not include either the web-based frontend for browsing the data or the code that estimates wifi device presence. So, you're only part way there if you're looking to stand up the entire system on a dev machine.

Take a break! Read a few more pages of a favorite book (one of us are huge [N.K. Jemisin](https://nkjemisin.com/) fans) before you continue.