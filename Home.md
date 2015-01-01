## Welcome

***

**_Status:_**

* _The OeScript software project is **UNDER CONSTRUCTION** and there is no usable product yet.  Watch these pages starting Jan 1, 2015 as OeScript gets designed and built._

***

[OeScript](https://github.com/navicore/OeScript) is Open Source server software with a tuplespace [coordination language](http://en.wikipedia.org/wiki/Linda_(coordination_language)) supporting "read", "write", "take", leases, and transactions, and with the additional feature of "attachments".

<img src="https://github.com/navicore/OeScript/blob/gh-pages/diagrams/out/space.png"
 alt="Tuplespace" title="Tuplespace" align="right" />

There are serious challenges to implementing OeScript.  Tuplespaces that support future matching tend to have non-deterministic performance as the number of entries grow, are prone to race conditions and performance issues around transactions and the exclusive control of objects required by the "take" operator, support for duplicates required by the "space as a bag" metaphor requires different indexing logic, etc...

The primary purpose of the project is to learn.  The secondary purpose comes from the fact that I really want to program using OeScript - this is something I want to exist so that I can use it.

If you see anything interesting here, have questions, want to help, then please [[talk to us | Talk to Us]] !

## A Reason to Watch

The minimal results from the OeScript project should be:

1. CI Example

    A cut-and-paste-reusable continuous integration example

1. Scala Example

    Some best practices and lessons learned programming in Scala

1. Product Evaluations

    An evaluation of several big-data Open Source projects that will provide OeScript's runtime infrastructure

1. "Test at Scale" Example

    Documentation of my effort to [test at scale](http://blog.cloudera.com/blog/2014/12/5-pitfalls-of-benchmarking-big-data-systems/) - I will be applying for all the free credits at GCE, AWS, and Digital Ocean that I can get and I will use them

A bonus result will of coarse be realized if the challenge turns out to not be a windmill, that OeScript actually works - that it turns out to be a nice way to write parallel distributed programs.

## Contents

1. [[Project License | Copyright and License]]

1. [[Project Infrastructure | Project Infrastructure]]

1.  [[Features | Features]]

1. [[Metrics Driven Development | https://github.com/navicore/OeScript/wiki/Metrics-Driven-Development]]
