<h2><u><b>LibreOffice</b></u></h2>  

The latest **LibreOffice** release for Linux is loaded and installed from the <a href="http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/"><b>LibreOffice Repository</b></a> (mirror):

    OFFICE_VER=6.0.4  
    cd /usr/local/share  
    wget -q http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz  
    tar -xvf LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz  
    dpkg -i /usr/local/share/libreoffice/${OFFICE_DIR}/DEBS/*.deb  
    PATH=$PATH:/opt/libreoffice${OFFICE_VER}/program  

The <i>U.S.</i> version of the <i>English Language Help</i> package for the **LibreOffice**  version above is loaded and installed from the same repository mirror:

    wget -q http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_en-US.tar.gz  
    tar fxvz LibreOffice_${OFFICE_VER}_Linux_x86-64_deb_helppack_en-US.tar.gz  
    dpkg -i /usr/local/share/libreoffice/LibreOffice_${OFFICE_VER}.2_Linux_x86-64_deb_helppack_en-US/DEBS/*.deb  
    
This final step makes the executable available by typing **libreoffice** from the container's command line.

    ln -s /opt/libreoffice${OFFICE_VER}.2/program/soffice /usr/bin/libreoffice  

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/Home)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command Line Interface](https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface)  