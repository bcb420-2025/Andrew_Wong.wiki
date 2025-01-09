### <Header Number> - <Descriptive Title>

**Objective**  
<One sentence summarizing the task.>

**Estimated Duration**  
<Number of hours you expect the task to take.>

**Actual Duration**  
- **Work Time**: <Number of hours worked.>  
- **Elapsed Time**: <Duration between starting and finishing.>

**Procedure**  
<Step-by-step documentation of your actions. Include details on tools, commands, and methods used. Ensure reproducibility.>

**Results**  
- <Summarize key findings.>  
- <Attach or link images, code snippets, or files as necessary.>  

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