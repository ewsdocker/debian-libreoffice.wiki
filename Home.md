## ewsdocker/debian-libreoffice:9.5.11  
**Libre Office 6.1.3 (complete) in a Debian 9.5 Docker image.**  

The **ewsdocker/debian-libreoffice** image is available in 3 different release branches (all branches are built upon a related **debian-openjre** version):

- **master** branch  
   Based on the **gtk3** graphics library and **Firefox-esr** (required for expanded Help);  


- **gtk2** branch  
   Based on the **gtk2** graphics library; and  


- **gtk2-firefox** branch  
   Based on **gtk2** graphics library and **Firefox-esr**  (required for expanded Help).  

<table border=1>
  <tr>
    <th colspan="3">NOTE</th>
  </tr>
  <tr>
    <td colspan="3">
      <ul><br><b>ewsdocker/debian-libreoffice</b> is designed to be used on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s.  Refer to <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview">ewsdocker Containers and Docker User Namespaces</a> for an overview and additional information.
      </ul> 
    </td>
  </tr>
</table>  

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
#### Latest Versions  

<ul>

<table border=1>
  <thead>
    <tr>
      <th>Docker Tag</th>
      <th>Git Tag</th>
      <th>Git Branch</th>
      <th>&nbsp;debian-openjre&nbsp;</th>
      <th>&nbsp;LibreOffice&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=5><br>Master Branch<br><br></th></tr>
    <tr>
      <td><center><b>latest</b></center></td>
      <td><center>9.5.11</center></td>
      <td><center>master</center></td>
      <td><center>9.5.9-gtk3</center></td>
      <td><center>6.1.3</center></td>
    </tr>
    <tr>
      <td><center><b>9.5.11</b></center></td>
      <td><center>9.5.11</center></td>
      <td><center>master</center></td>
      <td><center>9.5.9-gtk3</center></td>
      <td><center>6.1.3</center></td>
    </tr>
    <tr><td colspan=5>&nbsp;</td></tr>
    <tr>
      <td><center><b>edge</b></center></td>
      <td><center>9.5.12</center></td>
      <td><center>master</center></td>
      <td><center>9.5.9-gtk3</center></td>
      <td><center>6.1.3</center></td>
    </tr>
    <tr><th colspan=5><br>gtk2 Branch<br><br></th></tr>
    <tr>
      <td><center><b>9.5.11-gtk2</b></center></td>
      <td><center>9.5.11-gtk2</center></td>
      <td><center>gtk2</center></td>
      <td><center>9.5.9-jre-8</center></td>
      <td><center>6.1.3</center></td>
    </tr>
    <tr><td colspan=5>&nbsp;</td></tr>
    <tr>
      <td><center><b>edge-gtk2</b></center></td>
      <td><center>9.5.12-gtk2</center></td>
      <td><center>gtk2</center></td>
      <td><center>9.5.9-jre-8</center></td>
      <td><center>6.1.3</center></td>
    </tr>
    <tr><th colspan=5><br>gtk2-firefox Branch<br><br></th></tr>
    <tr>
      <td><center>&nbsp;<b>9.5.11-gtk2-firefox</b>&nbsp;</center></td>
      <td><center>&nbsp;9.5.11-gtk2-firefox&nbsp;</center></td>
      <td><center>&nbsp;gtk2-firefox&nbsp;</center></td>
      <td><center>&nbsp;9.5.9-jre-8&nbsp;</center></td>
      <td><center>&nbsp;6.1.3&nbsp;</center></td>
    </tr>
    <tr><td colspan=5>&nbsp;</td></tr>
    <tr>
      <td><center>&nbsp;<b>edge-gtk2-firefox</b>&nbsp;</center></td>
      <td><center>&nbsp;9.5.12-gtk2-firefox&nbsp;</center></td>
      <td><center>&nbsp;gtk2-firefox&nbsp;</center></td>
      <td><center>&nbsp;9.5.9-jre-8&nbsp;</center></td>
      <td><center>&nbsp;6.1.3&nbsp;</center></td>
    </tr>
  </tbody>
</table>  
</ul>  

Details of the meaning of other the docker tags, and what the image contains, are available on the [Docker Tags](https://github.com/ewsdocker/debian-libreoffice/wiki/DockerTags) page.  

____  
[NEXT&nbsp;&nbsp;==>  Quick Start](https://github.com/ewsdocker/debian-libreoffice/wiki/QuickStart)  
