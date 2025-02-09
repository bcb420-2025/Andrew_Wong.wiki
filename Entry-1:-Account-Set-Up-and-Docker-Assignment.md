**Objective**  
Setting up account and completing Docker assignment.

**Estimated Duration**  
- 2 hours

**Actual Duration**  
- **Work Time**: 5 hours.

**Procedure**  

1. Downloaded Docker VSCode extension and Docker

2. Pulled the Docker image

3. Made the Docker file to download new packages 
   - Added R packages: `DESeq2`, `pheatmap`, `enrichplot`.

4. In the Dockerfile directory, I ran 
```docker build -t amcwong/bcb420-custom-image:winter2024 .```
The Docker file is required to build the image. This image will be used to make a container with the new imports. Named custom-image temporarily for this docker assignment.

5. Ran this command to open the container R Studio instance on port 8787.
```
docker run -e PASSWORD=changeit \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  amcwong/bcb420-custom-image:winter2024
```

6. I opened up http://localhost:8787/ on Firefox and signed in with the following information:
username: rstudio
password: changeit

7. In RStudio, I clicked on File > New File > R Notebook.
Saved the notebook in the mounted projects directory.

8. Wrote code for the results below in [homework-assignment-journal-entry](https://github.com/bcb420-2025/Andrew_Wong/tree/main/homework-assignment-journal-entry)

9. Executed code and saved notebook to [homework-assignment-journal-entry](https://github.com/bcb420-2025/Andrew_Wong/tree/main/homework-assignment-journal-entry).

10. Pushed notebook to GitHub.

Note: To run the base image we use this command below.
```
docker run -e PASSWORD=changeit \
    -v "$(pwd)":/home/rstudio/projects \
    -p 8787:8787 \
    risserlin/bcb420-base-image:winter2025-arm64
```

**Results**  
- <Summarizing key findings.>  
- <Attach or link images, code snippets, or files as necessary.>  


<img width="491" alt="image" src="https://github.com/user-attachments/assets/f3fded9c-18c2-43af-9967-54bb50e67b59" />
<img width="570" alt="image" src="https://github.com/user-attachments/assets/74f2361f-7b98-4140-ba7f-a51a4b4359f0" />




Run after step 4: 
```
docker images

REPOSITORY                    TAG          IMAGE ID       CREATED          SIZE
amcwong/bcb420-custom-image   winter2024   a20206eb8c22   44 seconds ago   5.11GB
risserlin/bcb420-base-image   latest       c8fdefabc4d7   10 days ago      5.49GB
amazonlinux                   2            f59fcf99e7b7   4 months ago     196MB
amazonlinux                   <none>       7318682d804c   5 months ago     196MB
```

It is concerning that new image is smaller...

Run after step 5. RStudio compiles. However, The Docker image amcwong/bcb420-custom-image:winter2024 and the one it is built off of is built for the AMD64 architecture (linux/amd64) likely for Intel and AMD processors and not the apple M1 ones.
```
andrewwong@Andrews-MacBook-Pro-8 homework-assignment-journal-entry % docker run -e PASSWORD=changeit \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  amcwong/bcb420-custom-image:winter2024

WARNING: The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01_set_env: executing... 
skipping /var/run/s6/container_environment/HOME
skipping /var/run/s6/container_environment/PASSWORD
skipping /var/run/s6/container_environment/RSTUDIO_VERSION
[cont-init.d] 01_set_env: exited 0.
[cont-init.d] 02_userconf: executing... 
[cont-init.d] 02_userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```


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


