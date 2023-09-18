# Dockerfile and Dockerhub
When a PR introduces a new dependency it is sometimes necessary to update the CI job if that dependency cannot automatically be pulled in with rosdep. The CI job runs on a Docker container pulled from Dockerhub, the following explains how to bump the Docker container to make your PR build.

Docker containers on Dockerhub are built from a Dockerfile, which is contained in the root of this repository. This process of building and pushing changes is not automatic. The Dockerfile must be built into a container on your system locally, then you can push the updated binary container to Dockerhub.

The Github actions, everything in the workflow folder, takes the image from dockerhub and builds and run the tests accordingly. 

If you are running the instructions below inside the virtual machine it is possible that you have to use sudo for the docker commands.

1. Install Docker Engine on your system: https://docs.docker.com/engine/install/ubuntu/
2. `docker build . -t uvicrover/ros:latest`. This may take a while.
3. You should see your build container with with `docker image list`
4. Now do `docker run -it uvicrover/ros:latest` to get an interactive terminal in a new session of your container
5 When you boot up, there will be requirements.txt and package.xml inside the uvic-rover folder. You just need to delete this entire folder (`rm -r uvic-rover`) and then git clone our repo, make sure the folder name is uvic-rover.
6. Create a new catkin workspace `source /opt/ros/noetic/setup.zsh` and run `catkin_init_workspace` (same level as src/)
7. Note that if the build fails, you can use the interactive session to prototype changes such as with apt install. However, any changes made here will not be reflected in the Dockerfile, so you MUST make those changes in the Dockerfile and restart the processes from step 3 once you've done so. if apt install is failing make sure to run apt update first.
8. `exit` from the container
9. Perform docker login, dm Joshua for the uvicrobotics Dockerhub credentials

## Pushing the image
1. Login into dockerhub `docker login -u uvicrobotics`
2. Tag the image `docker tag uvicrover uvicrobotics/uvicrover`
3. then push the container `docker push uvicrobotics/uvicrover`

## Testing workflows
I used this framework to test workflows locally.
https://github.com/nektos/act

1. install it in the same directory as as uvic-rover
2. a bin file now present `sudo ./act --directory ~/catkin_ws/src/uvic_rover/`

