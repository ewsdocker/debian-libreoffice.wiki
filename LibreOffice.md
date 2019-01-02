<h2><u><b>LibreOffice</b></u></h2>  

The latest **LibreOffice** release for Linux is loaded and installed from the <a href="https://download.documentfoundation.org/libreoffice/stable/"><b>LibreOffice Repository</b></a> (mirror):
<ul>

    OFFICE_VER=6.1.4  
    OFFICE_LANG_VER=2
    
    mkdir -p /usr/local/share/libreoffice  
    cd /usr/local/share/libreoffice  
    wget -q https://download.documentfoundation.org/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz  
    tar -xvf LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz  
    dpkg -i /usr/local/share/libreoffice/${OFFICE_DIR}/DEBS/*.deb  
    PATH=$PATH:/opt/libreoffice${OFFICE_VER}/program  

</ul>  

The <i>U.S.</i> version of the <i>English Language Help</i> package for the **LibreOffice**  version above is loaded and installed from the same repository mirror and in the same container directory:
<ul>

    cd /usr/local/share/libreoffice  
    wget -q https://download.documentfoundation.org/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_en-US.tar.gz  
    tar fxvz LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_en-US.tar.gz  
    dpkg -i /usr/local/share/libreoffice/LibreOffice_${OFFICE_VER}.${OFFICE_LANG_VER}_Linux_x86-64_deb_helppack_en-US/DEBS/*.deb  

</ul>  
    
This final step makes the executable available by typing **libreoffice** from the container's command line.
<ul>

    ln -s /opt/libreoffice${OFFICE_REL}/program/soffice /usr/bin/libreoffice  

</ul>  

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/Home)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command Line Interface](https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface)  