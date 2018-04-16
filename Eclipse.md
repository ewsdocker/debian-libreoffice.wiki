## LibreOffice

The latest **LibreOffice** release for Linux is loaded and installed from the [**LibreOffice** Repository](http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/) (mirror):

    OFFICE_VER=6.0.3
    cd /usr/local/share
    wget -q http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/${OFFICE_VER}/deb/x86_64/LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz
    tar -xvf LibreOffice_${OFFICE_VER}_Linux_x86-64_deb.tar.gz 
    PATH=$PATH:/opt/libreoffice${OFFICE_VER}/program 
    ln -s /opt/libreoffice${OFFICE_VER}.2/program/soffice /usr/bin/libreoffice  

The final step above makes the executable available by typing **libreoffice** from the container's command line.

____  
[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command Line Interface](https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface)  