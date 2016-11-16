You need a unix system for anything to work.

This guide will show how to use the code. First clone the git repo, and switch the branch to working-model-0.1
```shell
git clone https://github.com/amirothman/genre-erkennung-pipeline
cd genre-erkennung-pipeline
git checkout working-model-0.1
```

Now you should have all the code. But not yet all the data and the dependencies. But first, let's go through the requirement:

  * keras (deep learning python framework)
  * sklearn (machine learning library)
  * matplotlib (plotting)
  * hdf5 (file format)
 
On Mac OS X hdf5 can be installed via `brew`
```shell
brew install homebrew/science/hdf5
```
  
To install the python libraries:
  * `sudo python3 -m pip install keras`
  * `sudo python3 -m pip install h5py`
  * `sudo python3 -m pip install sklearn`
  * `sudo python3 -m pip install matplotlib`

Outside of the python libraries we also require some command line tools:

  * [sonic-annotator](http://vamp-plugins.org/sonic-annotator/) (Vamp plug-in host, extraction utility)
  * youtube-dl (to query data)
  * ffmpeg (to split song in a 30 second batch)

Youtube-dl can be installed via
```shell
sudo curl https://yt-dl.org/latest/youtube-dl -o /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```
And we also need to install some Vamp plugins:

  * [QM-Vamp Plugins](https://code.soundsoftware.ac.uk/projects/qm-vamp-plugins/files)
  * [BBC Vamp Plugins](https://github.com/bbcrd/bbc-vamp-plugins/releases)

Refer to [here](http://mtg.upf.edu/technologies/melodia?p=Download%20and%20installation) for instructions to install vamp plugins on different platforms.