Welcome to the Spokify wiki!

Spokify is a KDE Spotify client.
Its goal is to let you do everything Spotify client lets you do, and more.<br />
As a user, and because of Spotify service restrictions when using libspotify, you need to be
Premium User to login and be able to listen to music.
<hr>
# Getting Started
**Dependencies**<br />
* Spotify Premium User account
* libspotify 12
* liblastfm 1.0.1

Inorder to compile and install Spokify you will first need to install libspotify and liblastfm.
libspotify can be found [here](https://developer.spotify.com/technologies/libspotify/#download).<br />
liblastfm can usually be installed by your package manager.<br />
Make sure your packages are up to date and the liblastfm is version 1.0.1<br />

**Installation**<br />
Get the git from github by typing the following.<br />
`~$ git clone git://github.com/mostman/Spokify.git`<br />
`~$ mkdir Spokify/build`<br />
`~$ cd Spokify/build`<br />
`~$ sudo cmake .. && make && make install`<br />
**Note**: default install directory is /usr/local/bin, if you rather install in for ex. /usr/bin
then you can change the "cmake .." to "cmake -DCMAKE_INSTALL_PREFIX=/usr ..".<br />