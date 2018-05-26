## ewsdocker/debian-libreoffice

__LibreOffice in a Debian image.__  
____  

Latest and Stable Versions.  

<table>
  <thead>
    <tr>
      <th>Label</th>
      <th>Version</th>
      <th>LibreOffice</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
    <tr>
      <td><b>Latest</b></td>
      <td>1.1.1</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>Edge</b></td>
      <td>1.1.2</td>
      <td>6.0.4</td>
    </tr>
    <tr>
      <td><b>Stable</b></td>
      <td>1.1.1</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>0.1.0-stable</b></td>
      <td>0.1.0</td>
      <td>5.4.6</td>
    </tr>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
  </tbody>
</table>  

**docker pull** will pull the **latest** image by default.  The Docker **latest** tag is based on the GitHub **master** source, which is the development version, and quite possibly **unstable**.  

Other Docker versions (or tags) can be selected on the Docker [Tags](https://hub.docker.com/r/ewsdocker/debian-libreoffice/tags/) page.  

Details of the meaning of the docker tags, and what the image contains, are available on the [Docker Tags](https://github.com/ewsdocker/debian-libreoffice/wiki/DockerTags) page.  
____  

### Download and Install ewsdocker/debian-libreoffice

The information on this page has been tailored to get the **ewsdocker/debian-libreoffice** container "up and running" as quickly as possible.  

____  

<b><u>Downloading ewsdocker/debian-libreoffice</u></b> (optional)  

Although downloading the **ewsdocker/debian-libreoffice** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-libreoffice

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-libreoffice:1.1.2  

will download the **1.1.2** version of the docker _image_.  

<u>Note</u>:  If a <i>tag</i> version other than <i>latest</i> is pulled, it must be re-tagged to <i>latest</i>, or the associated scripts will not work without modification.  

    docker tag ewsdocker/debian-libreoffice:1.1.2 ewsdocker/debian-libreoffice:latest  


____  


<b><u>Setup ewsdocker/debian-libreoffice</u></b>  

<dl>  
<dt>Installing docker host scripts</dt>  
 <dd>  
 <br>
 The following command will 
 <ol>  
  <li>Install the <b>debian-office.run</b> script into the designated <b>/userbin</b> folder on the docker host;  
  </li>  
  <li>On version 1.1.1, or newer, copy the <b>LibreOffice</b> application hi-color, scalable icons into the designated <b>/root</b> configuration volume; and  
  </li>  
  <li>On version 1.1.2, or newer, install a <b>docker-libreoffice.desktop</b> file in the same folder as the icons (<i>${HOME}/.config/docker/libreoffice</i>), and copies the associated <b>debian-libreoffice.run</b> script to the specified <i>/userbin</i> folder.  
  </li>  
  </ol>  
  </dd>  
 </dt>  
</dl>  

        docker run --rm -v ${HOME}/bin:/userbin -v ${HOME}/.config/docker/libreoffice:/root ewsdocker/debian-libreoffice setup  

<dl>  
<dt>Modify the .desktop template (optional)</dt>  
 <dd>  
 <br>  
The <b>docker-libreoffice.desktop</b> application template file is 100% compatable with <i>LXDE</i> and <i>MATE</i> desktops, and should be compatable with <i>GNOME</i> desktop.  
<br><br>
The file should be edited prior to moving it to the applications folder.  The 2 fields which need modification are  
 </dd>  
</dt>  
</dl>  

        Exec=/home/jay/bin/docker-office-start.run  
        Icon=/home/jay/.config/docker/libreoffice/icons/libreoffice6.0-writer.svg  

<ul><dl>  
 <dt>Exec</dt>  
 <dd>Change to point to the location of the <b>debian-office-start.run</b> script.</dd>  
 <dt>Icon</dt>  
 <dd>Change to the location of the selected icon on the docker host.</dd>  
</dl></ul>

<dl>  
<dt>Install the .desktop template file (optional)</dt>  
 <dd>
 <br>  
 The <b>docker-libreoffice.desktop</b> template file should be moved to the <i>~/.local/share/applications</i> folder and given <i>644</i> permissions:  
 </dd>  
</dt>  
</dl>  


        mkdir -p ~/.local/share/applications
        cp ${HOME}/.config/docker/libreoffice/docker-libreoffice.desktop ~/.local/share/applications  
        chmod 644 ~/.local/share/applications/docker-libreoffice.desktop  

The specified icon for <b>LibreOffice</b> will be available in the <i>Office</i> category of panel menu selections.  

____  


<b><u>Modify debian-libreoffice.run</u></b>  

Assuming the following volume definition  

    -v ${HOME}/bin:/userbin  

was used in the <i>setup</i> step, the **debian-libreoffice.run** script may be started manually with  

    ~/bin/debian-libreoffice.run  

The script is a sample and should be modified for personal use.  Refer to the discussion below.  

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/docker/libreoffice:/root \
               -v ${HOME}/docker:/workspace \
               -v ${HOME}/Documents:/documents \
               --name=debian-libreoffice \
           ewsdocker/debian-libreoffice:latest  

____  

<b><u>docker-office-start.run</u></b>  

Beginning with <i>version 1.1.2</i>, the <b>docker-office-start.run</b> script is included in the container, and is copied to the specified <b>/userbin</b> volume during setup. The script is used by the <b>docker-libreoffice.desktop</b> template to create and/or start the <b>debian-libreoffice</b> container.  
<br>
<b>docker-office-start.run</b> may be used to automatically create and run a new container, or start an existing stopped <b>debian-libreoffice</b> container.  


<b>docker-office-start.run</b> performs the following steps to start an <b>ewsdocker/debian-libreoffice</b> container:  

<ol>
  <li>
   Checks for a running container with the name <i>debian-libreoffice</i>.  If it is running, it emits a message, and exits without doing anything; otherwise
  </li>
  <li>
   Searches for the existence of a container with the name <i>debian-libreoffice</i>. If it exists, it starts the container with <b>docker start</b>, and exits; if not,
  <li>
   Creates a new <b>debian-libreoffice</b> container using the <b>debian-libreoffice.run</b> script.
  </li>
</ol>

____  

<b><u>LibreOffice Application Icons</u></b> (<i>Version 1.1.1, or newer</i>)  

The <b>LibreOffice</b> application icons are copied from the installation location on the container to the location designated as the <b>/root</b> (configuration) volume, in a folder named _icons_.  If the configuration shown above is used, this will locate the icons in the _~/.config/docker/libreoffice/icons_ folder:

    libreoffice6.0-base.svg
    libreoffice6.0-calc.svg
    libreoffice6.0-draw.svg
    libreoffice6.0-impress.svg
    libreoffice6.0-main.svg
    libreoffice6.0-math.svg
    libreoffice6.0-startcenter.svg
    libreoffice6.0-writer.svg

____  

<b><u>Mapping docker host resources to the docker container</b></u>  

The following is a list of exposed volumes and the intended use:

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
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace:/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the docker <i>container> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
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
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/library</b></td>
    <td>
      A user-defined directory that maps the <b>/library</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v /usr/local/share/library:/library</b>
      <br><br>
      will map the <b>/library</b> directory on the docker <i>container</i> to the <b>/usr/local/share/library</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/source</b></td>
    <td>
      A user-defined directory that maps the <b>/source</b> directory on the docker <i>container</i> to a directory on the docker <i>host</i>.<br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/Documents:/source</b>
      <br><br>
      will map the <b>/source</b> dirctory on the docker <i>container</i> to the user's <b>${HOME}/Documents</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<b><u>Persistence</b></u>  

In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/dockerlibreoffice:/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/libreoffice** docker _host_ directory to the **/root** directory in the docker _container_.  
____  

<b><u>Timestamps</b></u>  
It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  

<b><u>About the X11 Server / GUI Stack</b></u>  

The <b>ewsdocker/debian-libreoffice</b> image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image, which provides the <b>X11-Server</b> stack and several <b>GUI</b> system elements.  The <b>X11-Server</b> stack is configured in the <i>docker run</i> command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[NEXT&nbsp;&nbsp;==>  LibreOffice](https://github.com/ewsdocker/debian-libreoffice/wiki/LibreOffice)  
