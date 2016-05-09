# Quick install of the test environment

## Install Docker

To test the different projects we are using Docker (it allows us to run the programs we need in isolated environments). 

* Download and install Docker engine: https://docs.docker.com/engine/installation/
* Install docker-compose (to run multiple containers): https://docs.docker.com/compose/install/


## Deploy it

* Put the [docker-compose.yml](https://github.com/agroportal/documentation/blob/master/tests/docker-compose.yml) in a directory
* Run `docker-compose up` in this directory
* The 6 containers used for testing should now be running

# Details of the environments

To run BioPortal tests we need to run special versions of some softwares:

* **4store**: the triplestore that will store all the BioPortal data
https://hub.docker.com/r/vemonet/bioportal-4store/

* **mgrep**: used by the annotator to match concepts
https://hub.docker.com/r/vemonet/bioportal-mgrep/

* **solr**: used to index concepts labels
https://hub.docker.com/r/vemonet/bioportal-solr/

* **redis**: a key-value cache store used for annotator and HTTP caching 
https://hub.docker.com/_/redis/