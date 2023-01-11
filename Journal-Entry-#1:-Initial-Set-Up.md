# Objectives
1. The goal is to finish the contents of lecture 1: welcome and lecture 1: docker. 
2. Finish the first assignment: initial set up.
3. Get familiar with GitHub and how to write journals in the student wiki.
4. Document everything that was done and learned in the first journal.<be>

***

Date started: 1/10/2023<br>
Date finished: 1/11/2023<br>
Time estimated: 1h<br>
Time took: 3h<br>

# Procedures
1. Watch the 2 lecture videos of the first week.
2. Go to the organization of bcb420-2023 on GitHub, and enter a new issue containing my name and GitHub name for being added into the organization.
3. Wait for the invitation to be added. 
4. Go to [Student-wiki ](https://github.com/bcb420-2023/Student-wiki) and add my own GitHub repository and the student wiki link to the list.
5. Download [Docker](https://www.docker.com/products/docker-desktop/).
6. Updates a few packages and restart Docker.
7. Create a new image and container from the BCB420 [dockerfile]( https://hub.docker.com/repository/docker/risserlin/bcb420-base-image).
8. Open Windows PowerShell, navigate to the Desktops/BCB420/docker/ folder, and enter `docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`.
9. Open a new browser, and navigate to "localhost:8787". The rStudio is opened, and a new file is saved into the local folder. 

# Results:
* GitHub account is set up. The BCB420 organization page is joined, and the student wiki page is set up. 
* Docker is downloaded, and the image and container from the BCB420 dockerfile are created.
* learned how to write a journal on the student wiki.




