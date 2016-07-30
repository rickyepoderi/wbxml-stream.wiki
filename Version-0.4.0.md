This is the fourth version of _wbxml-stream_ library. This is a library that implements a StAX parser for WBXML parsing and decoding in the JavaSE . The release can be download from [here](https://github.com/rickyepoderi/wbxml-stream/releases/tag/0.4.0).

Remember that WBXML needs some definitions to work. Right now the library includes by default the same languages than the C counterpart _libwbxml_ library, but maybe you need to [define a new one](Language Definition). Check the examples of [how to use it](How to use it).

# New features

* This version adds a lot of new languages (wta-wml 1.2, devinf 1.0, syncml 1.0, wv-csp 1.2, wml 1.X,...) in order to be on parity with _libwbxml_ library. Sadly there are very few tests for the new languages (at least one xml and one wbxml sample document is tested for every language), so take care if you need to use them.

* The library adds support for [WBXML extensions](/rickyepoderi/wbxml-stream/wiki/WBXML-extensions). Until this version those extensions were partially covered and, mainly, bad understood. This version gives full coverage although interface definitions can be improved (but in order to do that API breakage is needed, for the moment this version respects previous interfaces and definitions).

* Some minor fixes.

# Current Status

All the StAX needed classes are implemented (WbXmlStreamRreader, WbXmlStreamWriter, WbXmlEventReader, WbXmlEventWriter, WbXmlOutputFactory and WbXmlInputFactory) but there are some limitations:

* The JAXB classes for the default definitions are not included in the library. There are some (created from DTD files of the definition) but in the test part, which is not included in the final library. If you need JAXB please create your own classes (XJC).

* Extension interfaces just handle extension parsing (reading a WBXML document) but an opaque plugin interface is needed for encoding (writing). This is quite weird and maybe an API modification is needed.

Please submit bugs or questions using github.