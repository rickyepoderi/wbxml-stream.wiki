![wbxml-stream icon](http://blogs.nologin.es/rickyepoderi/uploads/categories/wbxml-stream.png) The _wbxml-stream_ library is a Java StAX implementation for the WBXML format. [StAX - Streaming API for XML](http://docs.oracle.com/javase/tutorial/jaxp/stax/index.html) is a standard API inside JavaSE for parsing XML documents. [WBXML - WAP binary XML](http://en.wikipedia.org/wiki/WBXML) is a binary representation of XML used mainly for transmitting XML in a more compact way. In other words the _wbxml-stream_ library lets java parse and encode WBXML documents using StAX.

In order to understand the WBXML standard (very strange and weird) [it is documented in open mibile alliance](http://technical.openmobilealliance.org/tech/affiliates/wap/wap-192-wbxml-20010725-a.pdf). This implementation is mainly based in [libwbxml C library](https://libwbxml.opensync.org/). A lot of things are copied or based on that implementation.

At this moment the library is not distributed in binary format. It is early to distribute a complete version but it is suppose to work quite well (at least it works with all the samples that _libwbxml_ provides). So the only way of getting it is compiling from github.

The progress of the project is commented [in my blog](http://blogs.nologin.es/rickyepoderi/index.php?/categories/23-wbxml-stream).

## Some informational links

* [How it works](wiki/How it works)
* [Language Definition](wiki/Language Definition)
* [Example of a new language definition](wiki/Example of a new Language)
* [The String Table and wbxml-stream](wiki/The String Table or STRTBL)
* [How to compile wbxml-stream from github](wiki/Compiling from github)
* [How to use it](wiki/How to use it)