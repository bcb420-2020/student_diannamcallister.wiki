## Table of Contents
* [GitHub Repo Setup & Docker Installation](#repo-setup-and-docker-installation)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
  * [Conclusion](#conclusion)
* [Notes and References](#notes-and-references)
## Repo Setup and Docker Installation
### _Duration_
* **Start:** January 7, 2020
* **End:** January 7, 2020
* **Time Took:** 2.5 hours

### _Objectives_
1. Set up Student Repo to include:
    * Create home page of wiki
    * In readme.md, add link to home page of wiki
2. Install docker
3. Create a docker image from the [BCB420 Dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile)
4. Create a docker container from the docker image

### _Progress_
1. Set up Student Repo
    * Took very minimal time as it was a similar set-up to BCH441 (prerequisite).
2. Install Docker
    * Followed the steps to install docker [here](https://docs.docker.com/docker-for-mac/install/).
3. Create a Docker Image
    * This took the most time (as well as step 4) as I never created a docker image before.
    * Needed to first create a file called ```Dockerfile``` (no extension!) from the [BCB420 Dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile). I placed this file in my folder for this course on my laptop.
    * Using terminal, go to the location of the newly-created Dockerfile on my laptop 
    * Using terminal, execute the command: ```docker build .``` in the course folder to create the docker container.
    * **To check** that the docker image was created, execute the command: ```docker images```. If the build command executed properly, then one of the listings under the heading "REPOSITORY" should be bioconductor/release_core2.
    * If you would prefer to name your image, you can instead add a tag and execute the command: ```docker build -t <name of image> .```
4. Create a Docker Container 
    * This took the most time (as well as step 3) as I never created a docker container before.
    * Using terminal, execute the command: ```docker create --name <choose name of docker> -p <choose port> bioconductor/release_core2:R3.6.0_Bioc3.9```. The exact command I had used was: ```docker create --name dianna_test -p 80:80 bioconductor/release_core2:R3.6.0_Bioc3.9```.
    * **To check** if the docker container was created, execute the command: ```docker ps -a```. If the create command executed properly, one of the listings under the heading "NAMES" should be the name of the docker container you created (in my case, it showed dianna_test) and under the heading "STATUS" in the same row as the name of your container it should say "Created". Make sure to wait a few minutes before using this check to be certain that the docker container was created correctly instead of exiting.

### _Conclusion_
* Docker containers are extremely useful to keep a working environment consistent.
* Docker containers are easy and quickly created from a docker image, however creating a Docker image takes much more time

## Notes and References
* Go [here](https://docker-curriculum.com/#dockerfile) to find out how to build a docker image using a Dockerfile.
* Go [here](https://www.scalyr.com/blog/create-docker-image/) to find out how to build a docker container using a docker image.
* If you want to remove a docker, first find the Container ID by executing: ```docker ps -a``` and looking under the heading "CONTAINER ID" that is in the same row as the name of your image, then execute the command: ```docker rm <CONTAINER ID>```