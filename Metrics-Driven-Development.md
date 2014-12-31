See [MDD](http://blog.librato.com/posts/2014/7/16/metrics-driven-development).

OeScript is instrumented using [statsd](https://github.com/etsy/statsd/). _*TODO*_

Collection and display of the stats can be done with SAAS products like Librato or Datadog or with [Graphite](http://graphite.wikidot.com/).

An easy way to install and use Graphite is via this [docker image](https://github.com/hopsoft/docker-graphite-statsd).  Also, built from that repo, there is navicore/graphite in on Docker Hub, ready to use.

`docker run -d --name graphite -p 80:80 -p 2003:2003 -p 8125:8125/udp navicore/graphite`

Then http://<Docker Container Runner IP>:80

See [this](https://github.com/hopsoft/docker-graphite-statsd#a-note-on-disk-space) for guidance about disk space mapping.
