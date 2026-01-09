# (Legacy) Building Docker Images

***CAUTION:** Building a docker container can take a while. Try to complete this step in one sitting.*

Navigate to the project directory using the `cd` command (Ex: `cd ~/git/AEAC2026`).Then navigate to the docker image folder `docker-dev` and build the image:

```bash
docker build -t qadt-image .
```

The '.' (which always means your current working directory) specifies the directory in which the Dockerfile is located to build the image. In this case, if you navigated to the correct directory, `AEAC2026/docker-dev`. We use the `-t` argument, which corresponds to the image tag, to give the image a name `qadt-image`.

You can always list the docker images you have built using:

```
docker images
----------------
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
qadt-image   latest    cae451abaf44   12 days ago   17.6GB
```

Run the container using the `runContainer.sh` script found under `AEAC2026/docker-dev` by executing the following:

```bash
./runContainer.sh
```

The `./` at the beginning means to execute. If `runContainer.sh` existed in another directory, you would instead enter: `./path/to/script/runContainer.sh`.

If this does not work, enable permissions to execute the script with:

```bash
sudo chmod +x runContainer.sh
```

`chmod` changes the file mode bits of files or directories to set read, write, and execute permissions for the owner, group, and others. In this case, we used `+x` which to enables execution of the script.

Once the container is running, you'll notice that the user is set to `qadt@container`.

Username: `qadt`
Password: `aero`

You will need to enter the password `aero` when typing `sudo` commands in the container shell.

Feel free to explore the home directory of the dev container.

Once you want to exit the container, enter `exit`.

Confirm that no docker container is running by listing the running containers:

```bash
docker ps     # To see running containers
docker ps -a  # To see all containers
```

If you ever need to stop a container explicitly, run:

```bash
docker stop qadt-dev
```

Or stop it in the Docker Desktop GUI.

If you want to resume your container session, run:

```bash
docker start -i qadt-dev # '-i' means interactive and will attach to its terminal
```
