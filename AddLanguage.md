<h2><u><b>Install Additional Language and Help Packs</b></u></h2>  

The **ewsdocker/debian-libreoffice** image is pre-loaded with <i>U.S. English</i> (<i>en-US</i>) <b><i>language / help packs</i></b>.  Additional <b><i>language / help packs</i></b> can be installed in the running container.

<h3><u>Determine the Lanuage Package Country Abbreviation</u></h3>  

The first step is to determine the country abbreviation used when the **LibreOffice** language package was created.  The easiest way is to go to the current repository and try to find the country abbreviation by looking in the listed packages.  

<b><u>For instance</u></b>, 
<ul>
The language package for the <i>Spanish</i> (<i>Espanol</i>) language is

    LibreOffice_6.1.4_Linux_x86-64_deb_langpack_es.tar.gz  

The language abbreviation in this case is <b>es</b>.  

</ul>  

____  

<h3><u>addLanguage Script</u></h3>  

The <b>addLanguage</b> script will download and install the requested <b><i>language / help packs</i></b>.  The script should only be executed when the <b>ewsdocker/debian-libreoffice</b> container is running.  

The general syntax for the <b>addLanguage</b> execute command is
<ul>

    docker exec -it debian-libreoffice addLanguage lang=abbrev [ quiet=0|1 ]  

</ul>  

where <i>abbrev</i> = (required) the language abbreviation
      <i>quiet</i> = (optional) 0 = verbose, non-zero = quiet

For example, to install the German <b><i>language / help packs</i></b>, the following command could be used:
<ul>

    docker exec -it debian-libreoffice addLanguage lang=de

</ul>  

The following steps should be performed to install new <b><i>language / help packs</i></b>:
<ol>
 <li>Select the proper language abbreviation, as described above;<br><br>
 </li>
 <li>From the docker host console, connect to the <b><i>running</i></b> container named <b>debian-libreoffice</b>:
 
    docker exec -it debian-libreoffice addLanguage lang=abbrev [ quiet=0|1 ]  

 </li>
 <li>After a successful installation, restart the container to put the changes into effect.  From the docker host console,
  
    docker restart debian-libreoffice  

 </li>
 <li>These changes are volatile.  If the container to which they were applied is removed, the changes will no longer exist in a new container.  In other words, these changes are container only.  They DO NOT affect the image that the container is created from.<br><br>  
</li> 
</ol>  

____  

<h4>Manual Installation</h4>  
To <b><i>manually</i></b> install additional <b><i>language / help packs</i></b>, perform the following:
<ol>
<li>
Follow the steps on the <a href="https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface">Command Line Interface</a> page to get to a <b>#</b> prompt on the <b>debian-libreoffice</b> console.<br><br>
</li>

<li>
 Set the 3 following variables from the console prompt, modifying as appropriate (<b><i>OFFICE_VER</i></b> is the version, <b><i>OFFICE_LANG</i></b> is the language abbreviation, <b><i>OFFICE_LANG_VER</i></b>):
 
    OFFICE_VER=6.1.4  
    OFFICE_LANG="es"
    OFFICE_LANG_VER=2
    cd /usr/local/share/libreoffice  

</li>
<li>
<b>Install the <i>language pack</i></b>.<br>Copy and paste the following lines (all together, or one at a time) into the console interface: 

    wget http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_langpack_${OFFICE_LANG}.tar.gz  
    tar fxvz LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_langpack_${OFFICE_LANG}.tar.gz  
    dpkg -i /usr/local/share/libreoffice/LibreOffice_${OFFICE_VER}.${OFFICE_LANG_VER}_Linux_x86-64_deb_langpack_${OFFICE_LANG}/DEBS/*.deb  
    
</li>    
<li>
<b>Install the <i>help pack</i></b>.<br>Copy and paste the following lines (all together, or one at a time) into the console interface: 

    wget http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_${OFFICE_LANG}.tar.gz  
    tar fxvz LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_${OFFICE_LANG}.tar.gz  
    dpkg -i /usr/local/share/libreoffice/LibreOffice_${OFFICE_VER}.${OFFICE_LANG_VER}_Linux_x86-64_deb_helppack_${OFFICE_LANG}/DEBS/*.deb  
    
</li>    
 <li>After a successful installation, restart the container to put the changes into effect.  From the docker host console,
  
    docker restart debian-libreoffice  

 </li>
 <li>These changes are volatile.  If the container to which they were applied is removed, the changes will no longer exist in a new container.  In other words, these changes are container only.  They DO NOT affect the image that the container is created from.<br><br>  
</li> 
</ol>  

____  
[CommandLineInterface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Persistence](https://github.com/ewsdocker/debian-libreoffice/wiki/Persistence)  