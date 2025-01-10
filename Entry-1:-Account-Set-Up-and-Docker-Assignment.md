**Objective**  
Setting up account and completing Docker assignment.

**Estimated Duration**  
2 hours

**Actual Duration**  
- **Work Time**: 3 hours.

**Procedure**  
<Step-by-step documentation of actions. Include details on tools, commands, and methods used. Ensure reproducibility.>

1. Downloaded Docker VSCode extension and Docker

2. Pulled the Docker image

3. Made the Docker file to download new packages

4. In the Dockerfile directory, I ran "docker build -t amcwong/bcb420-custom-image:winter2024 ."
The Docker file is required to build the image. This image will be used to make a container with the new imports. Named custom-image temporarily for this docker assignment.

5. Ran 
```
docker run -e PASSWORD=changeit \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  amcwong/bcb420-custom-image:winter2024
```

6. 

**Results**  
- <Summarize key findings.>  
- <Attach or link images, code snippets, or files as necessary.>  

Run after step 4: docker images
REPOSITORY                    TAG          IMAGE ID       CREATED          SIZE
amcwong/bcb420-custom-image   winter2024   a20206eb8c22   44 seconds ago   5.11GB
risserlin/bcb420-base-image   latest       c8fdefabc4d7   10 days ago      5.49GB
amazonlinux                   2            f59fcf99e7b7   4 months ago     196MB
amazonlinux                   <none>       7318682d804c   5 months ago     196MB

It is concerning that new image is smaller...



**Cross-References**  
- <Links to relevant journal entries or resources.>  

**Conclusion**  
<Brief reflection on what was learned, challenges faced, or key insights.>

**Next Steps**  
- <Bullet points of tasks or improvements for future work.>



# Instructions
submit issue in the Student Wiki repo - issues
Links to an external site. with your github name ( You will not be able to do the following until you have been added to the bcb420 repository so please do not submit your issue last minute )
Set up your Student Wiki Page in the repo that you get added to.
Start your course journal on your repo wiki.
Add links to your wiki and repo to the main Student Wiki page
download and install docker.
create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
Document your progress as a new entry in your journal


# Commands

docker pull risserlin/bcb420-base-image:winter2024
    - Downloads the bcb420-base-image with the winter2024 tag from Docker Hub

docker images
    - lists docker images

docker run -e PASSWORD=default \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2024
    - Running Docker Container, did not run with default.
    -e PASSWORD=changeit: Sets the RStudio Server password. Change changeit to a secure password of your choice.
    -v "$(pwd)":/home/rstudio/projects: Mounts the current directory to /home/rstudio/projects inside the container.
    -p 8787:8787: Maps port 8787 of your local machine to port 8787 of the container.
    amcwong/bcb420-custom-image:winter2024: Specifies the image and tag to use.


