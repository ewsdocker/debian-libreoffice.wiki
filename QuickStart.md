**QuickStart**  
____  

<table>
 <tr>
  <th>
   <u>Quick Start</u>
   <br>
   Create an ewsdocker/debian-libreoffice Container
  </th>  
 </tr>
 <tr>
  <td>The information on this page has been tailored to get the <b>ewsdocker/debian-libreoffice</b> container <i>up-and-running</i> as quickly as possible.</td>  
 </tr>
</table>

____  

**Installing ewsdocker/debian-libreoffice**  

The following scripts will download the the selected **ewsdocker/debian-libreoffice** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

____  

**Execution scripts**  

**ewsdocker/debian-libreoffice:9.5.7**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7:/root \
               --name=debian-libreoffice-9.5.7 \
           ewsdocker/debian-libreoffice:9.5.7 lms-setup  

____  

**ewsdocker/debian-libreoffice:9.5.7-gtk2**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7-gtk2:/root \
               --name=debian-libreoffice-9.5.7-gtk2 \
           ewsdocker/debian-libreoffice:9.5.7-gtk2 lms-setup  

____  

**ewsdocker/debian-libreoffice:9.5.7-gtk2-firefox**

 
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7-gtk2-firefox:/root \
               --name=debian-libreoffice-9.5.7-gtk2-firefox \
           ewsdocker/debian-libreoffice:9.5.7-gtk2-firefox lms-setup  

____  

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root</td>
   <td>~/.config/docker/debian-libreoffice-9.5.7</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>
 </tbody>
</table>
</ul>  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:
<ol>
 <li>the execution scripts have been copied to <b>~/bin</b>;</li>
 <li>the application desktop file(s) have been copied to <b>~/.local/share/applications</b>, and are availablie in any <i>task bar</i> menu;</li>
 <li>the associated <b>debian-libreoffice-"version"</b> execution script (shown below) will be found in <b>~/.local/bin</b>, and <i>should</i> be customized with proper local volume names.</li>
</ol> 

____  

**Execution scripts**  

**ewsdocker/debian-libreoffice:9.5.7**

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice-9.5.7:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7:/root \
               --name=debian-libreoffice-9.5.7 \
          ewsdocker/debian-libreoffice:9.5.7  

____  

**ewsdocker/debian-libreoffice:9.5.7-gtk2**

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice-9.5.7-gtk2:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7-gtk2:/root \
               --name=debian-libreoffice-9.5.7-gtk2 \
          ewsdocker/debian-libreoffice:9.5.7-gtk2  

____  

**ewsdocker/debian-libreoffice:9.5.7-gtk2-firefox**

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Documents:/documents \
               -v ${HOME}/workspace-libreoffice-9.5.7-gtk2-firefox:/workspace \
               -v ${HOME}/.config/docker/debian-libreoffice-9.5.7-gtk2-firefox:/root \
               --name=debian-libreoffice-9.5.7-gtk2-firefox \
          ewsdocker/debian-libreoffice:9.5.7-gtk2-firefox  

____  

<a name="mapping"></a>  

**Mapping docker host resources to the docker container**  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between <b>docker run</b> commands.  

<ul>
<table>
 <tbody>
  <tr>
    <td><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the user-defined <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace-libreoffice-9.5.7:/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the <b>Docker</b> <i>container</i> to the user's <b>~/workspace-libreoffice-9.5.7</b> directory on the <b>Docker</b> <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/documents</b></td>
    <td>
      A user-defined directory that maps the <b>/documents</b> directory on the <b>Docker</b> <i>container</i> to a directory on the <b>Docker</b> <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace-libreoffice-9.5.7:/library</b>
      <br><br>
      will map the <b>/documents</b> directory on the <b>Docker</b> <i>container</i> to the <b>~/Documents</b> directory on the <b>Docker</b> <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  
<b><u>LibreOffice Application Icons</u></b> (<i>Version 1.1.1, or newer</i>)  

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

<b><u>Mapping docker host resources to the docker container</b></u>  

The following is a list of exposed volumes and the intended use:

____  

<table>
  <tr>
    <td ><b>/document</b></td>
    <td>
      A user-defined directory that maps the <b>/document</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
 <tr>
  <td colspan=2>
  For example,
  <ul>

    -v ${HOME}/Documents:/document

   </ul>
  will map the <b>/document</b> directory on the docker <i>container</i> to the user's <b>~/Documents</b> directory on the docker <i>host</i>.
  </td>
 </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the <b>bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 <tr>
  <td colspan=2>
  For example,
  <ul>

    -v ${HOME}/bin:/userbin

  </ul>  

  will map the <b>/userbin</b> directory on the docker <i>container> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the <b>workspace</b> directory on the docker <i>host</i>.
    </td>
 </tr>
 <tr>
  <td colspan=2>
  For example,
  <ul>

    -v ${HOME}/workspace:/workspace
    
  </ul>  

  will map the <b>/workspace</b> directory on the docker <i>container> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<b><u>LibreOffice State Persistence</b></u>  

In order to persist the <b>LibreOffice</b> application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:
<ul>

    -v ${HOME}/.config/dockerlibreoffice:/root  

</ul>  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/libreoffice** docker _host_ directory to the **/root** directory in the docker _container_.  
____  

<b><u>Timestamps</b></u>  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:
<ul>

    -v /etc/localtime:/etc/localtime:ro  

</ul>  

____  

<b><u>About the X11 Server / GUI Stack</b></u>  

The <b>ewsdocker/debian-libreoffice</b> image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image, which provides the <b>X11-Server</b> stack and several <b>GUI</b> system elements.  The <b>X11-Server</b> stack is configured in the <i>docker run</i> command as follows:
<ul>

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

</ul>  

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

<ul>

<table border=1>
  <thead>
    <tr>
      <th>Docker Tag</th>
      <th>Git Tag</th>
      <th>Git Branch</th>
      <th>debian-openjre</th>
      <th>LibreOffice</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=5>&nbsp;</th></tr>
    <tr>
      <th><b>edge</b></th>
      <th>9.5.8</th>
      <th>master</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
    <tr>
      <th><b>9.5.7</b></th>
      <th>9.5.7</th>
      <th>master</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
    <tr><th colspan=5>&nbsp;</th></tr>
    <tr>
      <th><b>edge-gtk2</b></th>
      <th>9.5.8-gtk2</th>
      <th>gtk2</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
    <tr>
      <th><b>9.5.7-gtk2</b></th>
      <th>9.5.7-gtk2</th>
      <th>gtk2</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
    <tr><th colspan=5>&nbsp;</th></tr>
    <tr>
      <th><b>edge-gtk2-firefox</b></th>
      <th>9.5.8-gtk2-firefox</th>
      <th>gtk2-firefox</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
    <tr>
      <th><b>9.5.7-gtk2-firefox</b></th>
      <th>9.5.7-gtk2-firefox</th>
      <th>gtk2-firefox</th>
      <th>10-jre-9.5.5</th>
      <th>6.1.1</th>
    </tr>
  </tbody>
</table>  
</ul>  

Details of the meaning of other the docker tags, and what the image contains, are available on the [Docker Tags](https://github.com/ewsdocker/debian-libreoffice/wiki/DockerTags) page.  
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  LibreOffice](https://github.com/ewsdocker/debian-libreoffice/wiki/LibreOffice)  
