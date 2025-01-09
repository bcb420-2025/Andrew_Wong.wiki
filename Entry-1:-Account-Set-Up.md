
Commands:

docker pull risserlin/bcb420-base-image:winter2024
- Downloads the bcb420-base-image with the winter2024 tag from Docker Hub

docker images
- lists docker images

docker run -e PASSWORD=default \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2024
- Running Docker Container, did not run with default.