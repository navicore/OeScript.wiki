### SAAS

OeScript is using free-for-Open-Source services [GitHub](https://github.com/navicore/OeScript), [Bintray](https://bintray.com/navicore/maven/), [Travis CI](https://travis-ci.org/navicore/OeScript), and [Docker Hub](https://hub.docker.com/u/navicore/).

![OeScript Project Infrastructure](https://github.com/navicore/OeScript/blob/master/docs/diagrams/tmp/infrastructure.png)

### SCM

Using git of coarse.

https://github.com/navicore/OeScript

### Documentation

Here at the github wiki.

TODO: publish the scaladoc output to the gh-pages branch.

### Issues Tracking

The github [issues](https://github.com/navicore/OeScript/issues) area.

### Build Tools

Using [sbt](http://www.scala-sbt.org/).  Also using [Wart Remover](https://github.com/puffnfresh/wartremover) Scala lint tool with aggressive settings.

### Continous Integration

[![Build Status](https://travis-ci.org/navicore/OeScript.svg?branch=master)](https://travis-ci.org/navicore/OeScript)

Using [Travis CI](https://travis-ci.org/navicore/OeScript).  Builds are triggered on pull requests and on merges to master.

### Binary Artifacts

<a href='https://bintray.com/navicore/maven/oescript_http/view?source=watch' alt='Get automatic notifications about new "oescript_http" versions'><img src='https://www.bintray.com/docs/images/bintray_badge_color.png'></a>

Using [Bintray](https://bintray.com/navicore/maven).  

[ ![Download](https://api.bintray.com/packages/navicore/maven/oescript_http/images/download.svg) ](https://bintray.com/navicore/maven/oescript-http/_latestVersion)

Using [bintray-sbt](https://github.com/softprops/bintray-sbt).

and this `.travis.yml` stanza
```yaml
after_success: 
  - >
    test "${TRAVIS_PULL_REQUEST}" = 'false' && 
    test "${TRAVIS_TAG}" && 
    sh "$TRAVIS_BUILD_DIR/.travis.credentials.sh" && 
    sbt publish
```
Publishing to Bintray occurs when a new tag is applied to the github repo thanks to the above "after_sucess" yaml stanza.

### Linux Containers

Find the OeScript containers on [Docker Hub](https://registry.hub.docker.com/u/navicore/).  The CI system is not yet publishing containers.  When Travis lets us publish containers using their secure-ish hashed credentials, we will automate.  For now, sbt using [sbt docker](https://github.com/marcuslonnberg/sbt-docker) will build and publish containers.

to build Docker image:

1. checkout the repo to the version tag you want to containerize

2. `sbt clean docker`

to push Docker image:

```
docker login
sbt dockerPush
```

to build and push Docker image:

```
docker login
sbt dockerBuildAndPush
```

_note, sbt is hard set to publish the the navicore repo, TODO: query docker for login_

If you wish to make your own Dockerfile from the build system, you can use sbt-docker's generated Dockerfile as a starting point.  Find the sbt plugin's working image at `http/target/docker/Dockerfile` after you run `sbt docker`.

The images contain just the superjars from the sbt assembly task and the openjdk jre - no bloat due to compiling tools like jdk, gcc, etc...

The Dockerfile that the sbt-docker settings were crafted after is:
```
FROM pallet/ubuntu-nodoc
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends openjdk-7-jre-headless
RUN apt-get -y autoremove
RUN apt-get -y autoclean
RUN apt-get -y clean
ADD target/scala-2.11/oescript-http-assembly-* /opt/oescript/bin/
```

This image's size is about halfway between the size of a regular Ubuntu 14.04 image that that of a busybox image.

### Testing at Scale Infrastructure

I'll be testing on [Google Compute Engine](https://cloud.google.com/compute/), [Amazon Web Services](http://aws.amazon.com/), and [Digital Ocean](https://www.digitalocean.com) with whatever credits I can get.  The containerized builds of the various supporting Open Source infrastructure products used will be published at [Docker Hub](https://hub.docker.com/u/navicore/).