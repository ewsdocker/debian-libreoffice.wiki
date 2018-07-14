### Docker Tags
____
The following table shows the relationship between the **Docker Tag** name, **GitHub Branch** name, **LibreOffice** version, and **Debian** version:  

<table>
  <thead>
    <tr>
      <th colspan=4>&nbsp;</th>
    </tr>
    <tr>
      <th>Label</th>
      <th>Tag</th>
      <th>Branch</th>
      <th>LibreOffice</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>edge</b></td>
      <td>1.1.6</td>
      <td>master</td>
      <td>6.0.5</td>
    </tr>
    <tr>
      <td><b>latest</b></td>
      <td>1.1.6</td>
      <td>master</td>
      <td>6.0.5</td>
    </tr>
    <tr>
      <td><b>stable</b></td>
      <td>1.1.5</td>
      <td>master</td>
      <td>6.0.4</td>
    </tr>
    <tr><td colspan="4">&nbsp;</td></tr>
      <td><b>1.1.6</b></td>
      <td>1.1.6</td>
      <td>master</td>
      <td>6.0.5</td>
    </tr>
    <tr>
      <td><b>1.1.5</b></td>
      <td>1.1.5</td>
      <td>master</td>
      <td>6.0.4</td>
    </tr>
    <tr><td colspan="4">&nbsp;</td></tr>
    <tr>
      <td><b>1.1.2</b></td>
      <td>1.1.2</td>
      <td>master</td>
      <td>6.0.4</td>
    </tr>
    <tr>
      <td><b>1.1.1</b></td>
      <td>1.1.1</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>1.1.0-stable</b></td>
      <td>1.1.10-stable</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>1.1.0</b></td>
      <td>1.1.0</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>1.0.6</b></td>
      <td>1.0.6</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>1.0.7</b></td>
      <td>1.0.7</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td><b>1.0.6</b></td>
      <td>1.0.6</td>
      <td>master</td>
      <td>6.0.3</td>
    </tr>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
    <tr>
      <td><b>0.1.0-stable</b></td>
      <td>0.1.0-stable</td>
      <td>master</td>
      <td>5.4.6</td>
    </tr>
    <tr>
      <td><b>0.0.7</b></td>
      <td>0.0.7</td>
      <td>master</td>
      <td>5.4.6</td>
    </tr>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
  </tbody>
</table>  

**NOTES**:  
  - The **highest numbered** Docker tag (e.g. - _2.0.0_) is the same as the Docker **latest** tag.  
----
## About Docker Tags  

**docker pull** will pull the **latest** image by default.  The Docker **latest** tag is based on the GitHub **master** source, which is the development version, and quite possibly unstable.  Other Docker versions (or tags) can be selected on the Docker [Tags](https://hub.docker.com/r/ewsdocker/debian-libreoffice/tags/) page; GitHub source tags can be selected in the **Branch** selection box.  

The most stable Docker version is the 3-number tag (1.x.x, 2.x.x) which ends in a 0 (1.x.0, 2.x.0).  This is intended to be a stable base tag. Otherwise it is a patch to the base tag, and is designed to apply fixes or experimental features.  When the fixes / features are stable, the middle number is increased by 1 and the last number is reset to 0, indicating a stable version and a new base tag.  
____  
[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-libreoffice/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-libreoffice/wiki)  


