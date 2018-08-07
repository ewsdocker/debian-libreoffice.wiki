<h2><u>Persisting Container Modifications</u></h2>  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

<ul>
<h3><u>Simple Persistence - Commit</u></h3>  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).  

A simple command might look like

    docker commit debian-libreoffice libreoffice-special:1.0

The above command will create a new image named <b>libreoffice-special:1.0</b> in the local repository.  


</ul>  

Of course, the best way to do persistence is to modify the Dockerfile contents, making the changes more permanent and reproducable.

____  
[Add Language&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/AddLanguage)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-libreoffice/wiki/EdgeTesting)  
