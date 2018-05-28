<h2><b><u>Command Line Interface</u></b></h2>  

If a need arises for a command-line interface, maybe to install an additional Language / Help pack, do maintenance, etc., perform the following steps  

<ol>
  <li>If the container is not currently running, start (or restart) the <b>ewsdocker/debian-libreoffice</b> container;<br><br></li>  
  <li>After the GUI interface is presented, return to the docker <i>host</i> console (where the container was started) and enter the following docker <i>exec</i> command (substitute the name assigned to the container in the <i>docker run</i> command for <b>office</b> below:</li>  
<br>

    docker exec -it debian-libreoffice /bin/bash  

  <li>When the startup has completed, a command prompt (<b>#</b>) will be presented.<br><br></li>  
  <li>The default user is <b>root</b>, and the default directory will be <b>/root</b> (which may have been re-mapped to a docker <i>host</i> folder by the docker <i>run</i> command).<br><br></li>  
  <li>To exit the command-line interface, type <b>exit</b> at the command prompt.<br><br></li>  
</ol>  

____  

<h2><b><u>Persisting Container Modifications</u></b></h2>  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  

<h2><b><u>A Hint</u></b></h2>

To make it easier to move files between the docker _host_ and the docker _container_ an additional folder, such as <b>/source</b> or <b>/library</b>, could be set up as an interface to the docker _host_ file system.  Refer to the [Home / Quick Start](https://github.com/ewsdocker/debian-libreoffice/wiki) Wiki page for information about creating this mapping.  

____  
[LibreOffice&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/LibreOffice)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Add Language](https://github.com/ewsdocker/debian-libreoffice/wiki/AddLanguage)  
