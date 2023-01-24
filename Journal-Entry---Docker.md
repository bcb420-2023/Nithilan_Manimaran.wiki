## Objective
The objective of this entry was to complete the following steps to create a docker container and have rstudio running locally.

## Steps Taken
Joined the course github
- Created a docker image by pulling the base image from [dockerHub](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image).
- Added additional libraries to the image using a Dockerfile:
  - [DESeq2Links](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
  - [pheatmapLinks](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
- Created a container by running the image through the created docker file and setup rstudio locally
- Create an RNotebook to test out some r commands and push changes to the repository under the HW_Docker folder.
## References
- https://bioconductor.org/packages/release/bioc/html/DESeq2.html
- https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf
- https://bioconductor.org/packages/release/bioc/html/DESeq2.html