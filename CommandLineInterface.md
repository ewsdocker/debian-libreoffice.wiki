<h2><b><u>Command-line Interface</u></b></h2>  

If a need arises for a command-line interface, maybe to install an additional Language / Help pack, do maintenance, etc., perform the following steps  

<ol>
  <li>If the container is not currently running, start (or restart) the <b>ewsdocker/debian-libreoffice</b> container;<br><br></li>  
  <li>After the GUI interface is presented, return to the docker <i>host</i> console (where the container was started) and enter the following docker <i>exec</i> command (substitute the name assigned to the container in the <i>docker run</i> command for <b>office</b> below:</li>  
<br>

    docker exec -it debian-libreoffice-9.5.12 /bin/bash  

  <li>When the startup has completed, a command prompt (<b>#</b>) will be presented.<br><br></li>  
  <li>The default user is <b>root</b>, and the default directory will be <b>/root</b> (which should have been re-mapped to a docker <i>host</i> folder by the docker <i>run</i> command).<br><br></li>  
  <li>To exit the command-line interface, type <b>exit</b> at the command prompt.<br><br></li>  
</ol>  

____  
[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Add Language](https://github.com/ewsdocker/debian-libreoffice/wiki/AddLanguage)  
