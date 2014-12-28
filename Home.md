## Welcome

[OeScript](https://github.com/navicore/OeScript) is a networked tuplespace [coordination language](http://en.wikipedia.org/wiki/Linda_(coordination_language)) implementation supporting "read", "write", "take", leases, and transactions, but with the additional feature of "Content Attachments".

<img src="https://github.com/navicore/OeScript/blob/master/docs/diagrams/tmp/space.png"
 alt="Snowplow logo" title="Snowplow" align="right" />

This is my third implementation of OeScript.  The first was in 2004 in Java.  The [second](https://github.com/navicore/oescript_c) was in 2009 in C.  Both were embeddable libraries.  The C implementation supported many different language bindings.

The first two OeScript implementations started out as [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) API implementations similar to the way SQL is used from within host languages or as Javascript is used from within HTML, hence the "Script" in the name. This new OeScript implementation is realized as a code API rather than as a DSL.

This third implementation is implemented in the [Scala](http://www.scala-lang.org/) programming language and will use current cloud technology.

There are serious challenges to building OeScript.  Tuplespaces that support future matching tend to have non-deterministic performance as the number of entries grow, are prone to race conditions and performance issues around the exclusive control of objects required by the "take" operator within a transaction, support for duplicates required by the "space as a bag" metaphor requires different indexing logic, etc...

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

    Documentation of my effort to [test at scale](http://blog.cloudera.com/blog/2014/12/5-pitfalls-of-benchmarking-big-data-systems/) - I will be applying for all the free credits at GCE, AWS, and Digital Ocean I can get and I will use them

A bonus result will of coarse be realized if OeScript turns out to not be a windmill, to actually work - that it turns out to be a nice way to write parallel distributed programs.

## Contents

1. [[Project License | Copyright and License]]

1. [[Project Infrastructure | Project Infrastructure]]

1.  [[Features | Features]]
