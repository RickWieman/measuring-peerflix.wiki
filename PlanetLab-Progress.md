# PlanetLab Progress

The idea of this wiki page is to give some insights in the progress toward deployment on PlanetLab and the experienced issues/challenges.


## Provisioning

There seem to be to Fedora versions in use: Fedora Core 8 (on PLC nodes) and Fedora 14 (on PLE nodes). Currently, provisioning is only supported for (and tested on) Fedora Core 8.

To start provisioning, use the approach below. This basically boils down to installing git, cloning the repo and opening the provision directory.

```
sudo yum install -y git
git clone git://github.com/RickWieman/measuring-peerflix.git
cd measuring-peerflix
git branch planetlab origin/planetlab
git checkout planetlab
cd provision
chmod +x *.sh
```

Afterwards, you can run your preferred provisioning script.

## Some Thoughts
This section contains some ideas for improvements on the setup of the experiment.

### Big Buck Bunny
Especially interesting for seeder nodes: the movie(s) can be downloaded from http://bbb3d.renderfarming.net/download.html. It sounds like a good idea to use the already installed torrent client to download our movie. Then remove that torrent and start our own torrent. Done!

### Deployment idea
Launch the script inside `screen`. Add curl requests to bash script, that contact a central server, so that it reports each stage, including hostname and the executed provision (seeder/peerflix). Also report when it's done.
This way, following provisioning becomes much easier and we can easily keep track of our nodes.

## Currently Touched Nodes

### Initial nodes
* planetlab1.ewi.tudelft.nl - Peerflix, Seeder [EXPERIMENTAL NODE]
* planetlab1.unl.edu - Tracker
* planetlab2.unl.edu - Seeder, contains only partial data at this time (I guess)

### Auto-provisioned nodes
* planetlab4.mini.pw.edu.pl - Peerflix

### Unused
(there might be more, but they haven't really been touched)
* onelab3.info.ucl.ac.be (Fedora 14)