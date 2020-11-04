# 3Dscript.server manual

<img align="left" src="https://imagej.net/_images/d/d9/3Dscript-Logo.png" alt="drawing" width="80"/>

3Dscript.server is a Fiji plugin that is intended to run as a service on a shared workstation and allows 3Dscript.clients to submit jobs to be rendered with 3Dscript.

Details about 3Dscript can be found [here](https://bene51.github.io/3Dscript)

## Overview
Typically, the following procedure is recommended:
* Select a workstation on which 3Dscript.server should be run (this machine should have a modern graphics card with as much (Graphics) memory as possible, the more the better.
* Install 3Dscript.server via its update site.
* Configure the workstation to start the server plugin upon booting.
* Install 3Dscript.server on a client via its update site.
* Run the client plugin to submit rendering jobs to the server plugin.

## Publication
Schmid, B.; Tripal, P. & Fraaß, T. et al. (2019), ["3Dscript: animating 3D/4D microscopy data using a natural-language-based syntax"](https://www.nature.com/articles/s41592-019-0359-1), _Nature methods_ **16(4)**: 278–280, PMID 30886414.

## Installation
Installation of client and server plugin is identical:
* Start Fiji
* Click on Help>Update
* Click on "Manage update sites"
* If 3Dscript is not yet installed, check the box in front of "3Dscript"
* Click on "Add update site"
* Enter Name: 3Dscript.server
* Enter URL: https://romulus.oice.uni-erlangen.de/imagej/updatesites/3Dscript-server/
* Click on "Close"
* Click on "Apply changes"
* Restart Fiji
* Additionally, [FFmpeg](https://ffmpeg.org/) needs to be installed and in the PATH.

## Running the server plugin
The server is simply started by clicking on _Plugins>3Dscript>3Dscript server_

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/bene51/3Dscript.server/images/server-screenshot1.png" width="400">
</p>

## Running the client plugin
The client is started by clicking on _Plugins>3Dscript>3Dscript client_

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/bene51/3Dscript.server/images/fijiclient-screenshot1.png" width="300">
</p>

* Choose an image source, either _OMERO_ or _Shared file system_, then click on _Configure_ (see below)
* Enter the desired width of the resulting video
* Enter the desired height of the resulting video
* Choose an animation script (a file that was, e.g., generated with 3Dscripts Interactive Animation, for details see [[https://bene51.github.io/3Dscript]])
* Click on _Run remotely_ to choose a processing server (see below).

### Using _OMERO_ as an image source

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/bene51/3Dscript.server/images/fijiclient-screenshot2.png" width="250">
</p>

Enter (in order)
* The server address
* The OMERO user account under which to access the image
* The corresponding OMERO password
* The OMERO ID of the image to be rendered

### Using _Shared file system_ as an image source

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/bene51/3Dscript.server/images/fijiclient-screenshot3.png" width="350">
</p>

Enter (in order)
* The URL of the dataset to render, in the form of \\\\\<server\>\\path|series\
> On Windows, it is also possible to drag and drop the file (if it is mounted locally); the local path will automatically be converted to a valid URL\
> Series can be a single number or a range.
* The user (and domain) to access the shared file system
* The corresponding password

### Selecting a processing server
Click on _Detect servers in local network_

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/bene51/3Dscript.server/images/fijiclient-screenshot4.png" width="300">
</p>

After a few seconds, all available servers (which run 3Dscript.server) in the local network are listed. You can exclude detected servers by removing them from the list using the minus button. If a server is not listed (e.g., because it is in a different subnet), you can add it manually by adding its hostname or IP address after clicking the plus button.

All servers that remain in the list when OK is clicked will be used for processing.
