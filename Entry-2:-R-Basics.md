# Estimated Time
5 hours

# Actual Time
N/A

## Chapter 2 and 3

### Docker
Definitions:
- Images are the blueprint for a container, built from a Docker file.
- Containers are instances of images

Why use Docker? Ensure consistent environments and can change dependencies without disrupting other projects.

#### Docker Volumes
Anything written on a container will be erased when the container is erased ( or crashes) but anything written on a filesystem that is separate from the contain will persist even after a container is turned off.

A [volume](https://docs.docker.com/storage/volumes/) is a way to assocaited data with a container that will persist even after the container. * maps a drive on the host system to a drive on the container.
Here is an example. The -v option is used to specify a volume, which maps a directory on your host machine to a directory inside the Docker container.

In the command to create the Docker container, 
```
docker run -e PASSWORD=changeit --rm \
  -v /Users/risserlin/bcb420_code:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025
```

the statement:
```-v ${PWD}:/home/rstudio/projects```
maps the directory ${PWD} to the directory /home/rstudio/projects on the container. Anything saved in /home/rstudio/projects will actually be saved in ${PWD}.

### Package Management
- library(): displays all installed packages
- library(help="package_name")
- install.packages("package_name")
- search(): notes loaded packages
- ls("package:package_name"): notes all functions in package_name

### Important commands
- getwd() notes current wd
- Set the current working directory with setwd('Path/To/Your/Folder')
- list.files("named_dir") produce a character vector of the names of files or directories in the named directory.
- ls notes objects in dir
- rm to remove item

## Chapter 4, 5, 6
### Syntax
- ```2 ^ n``` for exponents (not **)
- ```%%``` for modulo (not %)
-```%/%``` for integer division (not //)
- ```&``` for and
- ```|``` for or
- ```!``` for not


### Completed Tasks: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
