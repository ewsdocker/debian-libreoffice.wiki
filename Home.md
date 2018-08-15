<h1><u><b>ewsdocker/debian-libreoffice</b></u></h1>  
  
__LibreOffice 6.1.0 in a Debian image.__  

<table>
  <tr>
    <th colspan="3">NOTE</th>
  </tr>
  <tr>
    <td>&nbsp;&nbsp;</td>
    <td>
      <ul><b>ewsdocker/debian-libreoffice</b> is designed to be used on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s.  Refer to <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview">ewsdocker Containers and Docker User Namespaces</a> for an overview and additional information.
      </ul> 
    </td>
    <td>&nbsp;&nbsp;</td>
  </tr>
</table>  

____  

**About the size of the image**  

The main design specifications of the <b>ewsdocker</b> desktop application images are:  
<ol>
 <li>Provide the same desktop experience as the user would have on a full application installation on a host desktop (including desktop menu interface, audio, video, multimedia, ...);</li>
 <li>Install the latest release directly from the software vendor's repository, or a certified mirror, reducing dependencies on host operating system implementations of the application;</li>
 <li>Leverage <b>Docker</b> container capabilities to 
 <ol type="a">
  <li>provide isolation of the <b>Docker</b> container applications from the <b>Docker</b> host;</li>
 <li>provide persistence of application settings between <b>docker run</b> commands, and between future releases, allowing fast container deletion and re-creation; and</li><li>quickly perform container replications, container updates, and recovery from software malfunction/corruption.</li></ol></ol>

Most of the <b>ewsdocker</b> desktop application images are based on the latest <b>Debian</b> docker image, since fewer problems have been encountered when implementing the desktop applications on that platform.  
<br>
Obviously, these <b>Docker</b> images tend to be rather large compared to most <b>Docker</b> images. It may take a bit longer to download, but the convenience of having the application in a <b>docker image</b> is worth the small, (usually) one time investment in download time.

____  

[NEXT&nbsp;&nbsp;==>  Quick Start](https://github.com/ewsdocker/debian-libreoffice/wiki/QuickStart)  
