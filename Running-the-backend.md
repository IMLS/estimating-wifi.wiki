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

### Running the backend 

You should be able to use the compose file to run the backend for development purposes.

```
docker compose up
```

If this is the first time you are running our stack, a Postgrest (API) and Postgres (DB) base image will be downloaded before launch. The launch sequence involves the API container waiting for the DB container. When the DB container starts for the first time, it will load a substantial amount of SQL from the `init` directory. This *only* happens the first time the containers start up; on all subsequent restarts of the system, the `init` directory is not read. You can learn more about this [from the Postgres container documentation](https://hub.docker.com/_/postgres). (This behavior is built into the base image, and is not the result of our work.)

### Optional: Loading test data

At this point, you have a an empty system. It has no users, no data, and is ready for use... but not easily.

You may want to load some test data and a test user. This is an optional step.

`cd` to `imls-backend/test`.

ENV VARIABLES...
