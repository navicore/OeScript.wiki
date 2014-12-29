In the early 2000s I read [How to Write Parallel Programs](http://www.amazon.com/How-Write-Parallel-Programs-Course/dp/026203171X/ref=sr_1_1?s=books&ie=UTF8&qid=1419820048&sr=1-1&keywords=how+to+write+parallel+programs) and it made an impression.  I understood that there were challenges implementing Linda and that parallel programming was progressing using different approaches.  However, the idea of cooperating processes working together with the Linda operators read, take, write, with Prolog'y pattern matching and timeouts (leases) and transactions just _felt_ right.  I wanted such a system.

This is my third implementation of OeScript.  

The first was in 2004 in Java in support of an XMPP presence protocol implementation.  The [second](https://github.com/navicore/oescript_c) was in 2009 in C.  Both were embeddable libraries.  The C implementation supported many different language bindings.

The first two OeScript implementations started out as [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) API implementations similar to the way SQL is used from within host languages or as Javascript is used from within HTML, hence the "Script" in the name. This new OeScript implementation is realized as a code API rather than as a DSL.

This third implementation is implemented in the [Scala](http://www.scala-lang.org/) programming language and will use current large-scale data processing Open Source technologies.

The "Oe" part of the name comes from the years I worked as an independent software developer under the name OnExtent, LLC.  Extent is an old mainframe disk space concept.