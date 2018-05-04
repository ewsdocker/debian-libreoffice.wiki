### Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-libreoffice** container built as simply as possible.  

____  

#### Downloading ewsdocker/debian-libreoffice (optional)  

Although downloading the **ewsdocer/debian-libreoffice** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-libreoffice

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-libreoffice:1.0.2  

will download the **1.0.2** version of the docker _image_.  

____  

#### Installing the _Run_ script and LibreOffice Application icons  

The following command will install the **office.run** script into the designated **/userbin** folder on the docker host, and copy the **LibreOffice** application hi-color, scalable icons into the designated **/root** configuration volume (see **office.run**, below):  

    docker run --rm -v ${HOME}/bin:/userbin -v ${HOME}/.config/libreoffice:/root ewsdocker/debian-libreoffice setup  

____  
#### office.run  

Assuming that the following volume definition 

    -v ${HOME}/bin:/userbin  

as shown in the example above, the **office.run** script can be started with  

    ~/bin/office.run

The script is a sample and should be modified for personal use.  Refer to the discussion below.

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/libreoffice:/root \
               -v ${HOME}/docker:/workspace \
               -v ${HOME}/Documents:/documents \
               --name=office \
           ewsdocker/debian-libreoffice:latest  

____  

#### LibreOffice Application Icons  

The **LibreOffice** application icons are copied from the installation to the location designated as the **/root** (configuration) volume, in a folder named _icons_.  If the configuration shown above is used, this will locate the icons in the _~/.config/libreoffice/icons_ folder:

    libreoffice6.0-base.svg
    libreoffice6.0-calc.svg
    libreoffice6.0-draw.svg
    libreoffice6.0-impress.svg
    libreoffice6.0-main.svg
    libreoffice6.0-math.svg
    libreoffice6.0-startcenter.svg
    libreoffice6.0-writer.svg

____  

### Mapping docker host resources to the docker container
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
### Persistence
In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/libreoffice:/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/libreoffice** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
### Timestamps
It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
### About the X11 Server / GUI Stack
The **ewsdocker/debian-libreoffice** image is built on the [EarthWalkSoftware/debian-base-gui](https://github.com/EarthWalkSoftware/debian-base-gui/wiki) docker image, which provides the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  LibreOffice](https://github.com/ewsdocker/debian-libreoffice/wiki/LibreOffice)  
