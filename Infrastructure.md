![OeScript Project Infrastructure](https://github.com/navicore/OeScript/blob/master/docs/diagrams/tmp/infrastructure.png)

### SCM

Using git of coarse.

https://github.com/navicore/OeScript

### Documentation

Here at the github wiki.

TODO: publish the scaladoc output to the gh-pages branch.

### Issues Tracking

Starting out with the github [issues](https://github.com/navicore/OeScript/issues) area.

### Build Tools

Using [sbt](http://www.scala-sbt.org/).  Also using [Wart Remover](https://github.com/puffnfresh/wartremover) Scala lint tool with aggressive settings.

### Continous Integration

[![Build Status](https://travis-ci.org/navicore/OeScript.svg?branch=master)](https://travis-ci.org/navicore/OeScript)

Using [Travis CI](https://travis-ci.org/navicore/OeScript).  Builds are triggered on pull requests and on merges to master.

### Binary Artifacts

<a href='https://bintray.com/navicore/maven/oescript-http/view?source=watch' alt='Get automatic notifications about new "oescript-http" versions'><img src='https://www.bintray.com/docs/images/bintray_badge_color.png'></a>

Using [Bintray](https://bintray.com/navicore/maven).  Publishing to Bintray occurs when a new tag is applied to the github repo.

[ ![Download](https://api.bintray.com/packages/navicore/maven/oescript-http/images/download.svg) ](https://bintray.com/navicore/maven/oescript-http/_latestVersion)

Using [bintray-sbt](https://github.com/softprops/bintray-sbt).

and this `.travis.yml` stanza
```
after_success: 
  - >
    test "${TRAVIS_PULL_REQUEST}" = 'false' && 
    test "${TRAVIS_TAG}" && 
    sh "$TRAVIS_BUILD_DIR/.travis.credentials.sh" && 
    sbt publish
```

### Linux Containers

Find the OeScript containers on [Docker Hub](https://registry.hub.docker.com/u/navicore/oescript/).  The CI system is not yet publishing containers.  When Travis lets us publish containers (or just invoke "sudo docker" commands from sbt), we will automate.  For now, there are docker files in the repos that let you create smallish clean images from your builds.

```
sbt clean assembly
cd http
docker build -t navicore/oescript:latest .
docker run -it navicore/oescript bash
```

The images contain just the super jars from the sbt assembly task and the openjdk jre - no bloat due to compiling tools like jdk, gcc, etc...

```
FROM pallet/ubuntu-nodoc
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends openjdk-7-jre-headless
RUN apt-get -y autoremove
RUN apt-get -y autoclean
RUN apt-get -y clean
ADD target/scala-2.11/oescript-http-assembly-* /opt/oescript/bin/
```