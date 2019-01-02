### QuickStart  
The information on this page has been tailored to get the <b>ewsdocker/debian-libreoffice</b> container <i>up-and-running</i> as quickly as possible.
____  
#### Installing ewsdocker/debian-libreoffice  

The following scripts will download the selected **ewsdocker/debian-libreoffice** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

____  
**ewsdocker/debian-libreoffice:latest**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-latest:/root \
               --name=debian-libreoffice-latest \
           ewsdocker/debian-libreoffice lms-setup  

____  
**ewsdocker/debian-libreoffice:9.6.0**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0:/root \
               --name=debian-libreoffice-9.6.0 \
           ewsdocker/debian-libreoffice:9.6.0 lms-setup  

____  
**ewsdocker/debian-libreoffice:9.6.0-gtk2**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0-gtk2:/root \
               --name=debian-libreoffice-9.6.0-gtk2 \
           ewsdocker/debian-libreoffice:9.6.0-gtk2 lms-setup  

____  
**ewsdocker/debian-libreoffice:9.6.0-gtk2-firefox**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0-gtk2-firefox:/root \
               --name=debian-libreoffice-9.6.0-gtk2-firefox \
           ewsdocker/debian-libreoffice:9.6.0-gtk2-firefox lms-setup  

____  
Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=0>
 <thead>
  <tr>
   <th>&nbsp;Container Volume&nbsp;</th>
   <th>&nbsp;Docker Host Directory&nbsp;</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>&nbsp;/userbin</td>
   <td>&nbsp;~/bin</td>
  </tr>
  <tr>
   <td>&nbsp;/usrlocal</td>
   <td>&nbsp;~/.local</td>
  </tr>
  <tr>
   <td>&nbsp;/conf</td>
   <td>&nbsp;~/.config/docker</td>
  </tr>
  <tr>
   <td>&nbsp;/root</td>
   <td>&nbsp;~/.config/docker/debian-libreoffice-9.6.0&nbsp;</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table border=0>
 <thead>
  <tr>
   <th>&nbsp;Container Variable&nbsp;</th>
   <th>&nbsp;Suggested value&nbsp;</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>&nbsp;LMS_BASE</td>
   <td>&nbsp;set to same value as /usrlocal&nbsp;<br>&nbsp;&nbsp;&nbsp;&nbsp;(used only for <b>lms-setup</b>)&nbsp;</td>
  </tr>
 </tbody>
</table>
</ul>  

____  
#### Running the installed scripts

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:
<ol>
 <li>the execution scripts have been copied to <b>~/bin</b>;</li>
 <li>the application desktop file(s) have been copied to <b>~/.local/share/applications</b>, and are availablie in any <i>task bar</i> menu;</li>
 <li>the associated <b>debian-libreoffice-"version"</b> execution script (shown below) will be found in <b>~/.local/bin</b>, and <i>should</i> be customized with proper local volume names.</li>
</ol> 

____  
**ewsdocker/debian-libreoffice:latest**

    docker run -e DISPLAY=unix${DISPLAY} \
               --device /dev/snd \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v /media/sf_Stories:/stories \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-latest:/root \
               --name=debian-libreoffice-latest \
           ewsdocker/debian-libreoffice  

____  
**ewsdocker/debian-libreoffice:9.6.0**

    docker run -v /etc/localtime:/etc/localtime:ro \
               --device /dev/snd \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0:/root \
               --name=debian-libreoffice-9.6.0 \
           ewsdocker/debian-libreoffice:9.6.0  

____  
**ewsdocker/debian-libreoffice:9.6.0-gtk2**

    docker run -e DISPLAY=unix${DISPLAY} \
               --device /dev/snd \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice-9.6.0-gtk2:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0-gtk2:/root \
               --name=debian-libreoffice-9.6.0-gtk2 \
          ewsdocker/debian-libreoffice:9.6.0-gtk2  

____  
**ewsdocker/debian-libreoffice:9.6.0-gtk2-firefox**

    docker run -e DISPLAY=unix${DISPLAY} \
               --device /dev/snd \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice-9.6.0-gtk2-firefox:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-9.6.0-gtk2-firefox:/root \
               --name=debian-libreoffice-9.6.0-gtk2-firefox \
          ewsdocker/debian-libreoffice:9.6.0-gtk2-firefox  

____  
#### <a name="mapping"></a>Mapping docker host resources to the docker container  

The following is a list of exposed volumes and the intended use:  

<dl>
 <dt>/document</dt>
  <dd>A user-defined directory that maps the <b>/document</b> directory on the docker <i>container</i> to a directory on the docker <i>host</i>.
  <br>
  <br>
  For example,
  <ul>

    -v ${HOME}/Documents:/document

   </ul>
  will map the <b>/document</b> directory on the docker <i>container</i> to the user's <b>~/Documents</b> directory on the docker <i>host</i>.
  </dd>

 <br>
 <dt>/userbin</b></dt>
  <dd>Maps the <b>/userbin</b> directory on the docker <i>container</i> to the <b>bin</b> directory on the docker <i>host</i>.
  <br>
  <br>
  For example,
  <ul>

    -v ${HOME}/bin:/userbin

  </ul>  
  will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
  </dd>

 <br>
 <dt>/workspace</dt>
  <dd>Maps the <b>/workspace</b> directory on the docker <i>container</i> to the <b>workspace</b> directory on the docker <i>host</i>.  
  <br>
  <br>
  For example,
  <ul>

    -v ${HOME}/workspace:/workspace
    
  </ul>  

  will map the <b>/workspace</b> directory on the docker <i>container</i> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
  </dd>

</dl>  

____  
#### LibreOffice Application Icons  
The <b>LibreOffice</b> application icons are copied from the installation location on the container to the location designated as the <b>/root</b> (configuration) volume, in a folder named _icons_.  If the configuration shown above is used, this will locate the icons in the _~/.config/docker/libreoffice/icons_ folder:
<ul>

    libreoffice6.0-base.svg
    libreoffice6.0-calc.svg
    libreoffice6.0-draw.svg
    libreoffice6.0-impress.svg
    libreoffice6.0-main.svg
    libreoffice6.0-math.svg
    libreoffice6.0-startcenter.svg
    libreoffice6.0-writer.svg

</ul>  

____  
#### LibreOffice State Persistence  

In order to persist the <b>LibreOffice</b> application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:
<ul>

    -v ${HOME}/.config/docker/debian-libreoffice:/root  

</ul>  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-libreoffice** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
#### Timestamps  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:
<ul>

    -v /etc/localtime:/etc/localtime:ro  

</ul>  

____  
#### About the X11 Server / GUI Stack  

The <b>ewsdocker/debian-libreoffice</b> image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image, which provides the <b>X11-Server</b> stack and several <b>GUI</b> system elements.  The <b>X11-Server</b> stack is configured in the <i>docker run</i> command as follows:
<ul>

    docker run -e DISPLAY=unix${DISPLAY} \
               --device /dev/snd \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

</ul>  

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  LibreOffice](https://github.com/ewsdocker/debian-libreoffice/wiki/LibreOffice)  
