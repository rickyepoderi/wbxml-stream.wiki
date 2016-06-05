This is the second version of _wbxml-stream_ library. This is a library that implements a StAX parser for the JavaSE. The release can be download from [here](https://github.com/rickyepoderi/wbxml-stream/releases/tag/0.2.0).

Remember that WBXML needs some definitions to work. Right now the library includes some of them (typical languages that use WBXML) but maybe you need to [define a new one](Language Definition). Check the examples of [how to use it](How to use it).

# New features

* The version 0.2.0 handles better with previous versions (the version 0.1.0 just manages last version 1.3 and handled any previous version just like 1.3). The version 0.2.0 takes into consideration the differences between versions and let you write the document in the version you like. A new property _es.rickyepoderi.wbxml.stream.version_ has been added to the _WbXmlOutputFactory_ in order to specify the version of the resulting WBXML document in a writing stream writer (and event). See [differences between versions](https://github.com/rickyepoderi/wbxml-stream/wiki/Differences-between-WBXML-versions) to know what changes from version 1.0 to last 1.3.

* The numeric character entity has been improved in order to properly handle these elements (a numeric character entity is something like _\&\#241;_ or _\&\#xF1;_ which is the UCS-4 for the character _ñ_).

* The character encoding is passed to the command _Xml2WbXml_ in order to add the correct encoding to the WBXML document (-c or --charset options). Default charset has been chaged from ASCII to UTF-8. The _Xml2WbXml_ also adds in version 0.2.0 the version (-v --version) option to specify the WBXML version to use.

* The _WbXmlInitiualization_ class let you add new definitions programmatically. 

* Minor fixes in other areas.

# Current Status

All the StAX needed classes are implemented (WbXmlStreamRreader, WbXmlStreamWriter, WbXmlEventReader, WbXmlEventWriter, WbXmlOutputFactory and WbXmlInputFactory) but there are some limitations:

* The ATTRIBUTE event is never returned. Please get the attributes in the START_ELEMENT (this happens in all readers of the JavaSE so it can be used in any place).
* The JAXB classes for the default definitions are not included in the library. There are some (created from DTD files of the definition) but in the test part, which is not included in the final library. If you need JAXB please create your own classes (XJC).
* The filtered readers in the WbXmlInputFactory throw unsupported exception (they are not implememted).

Please submit bugs or questions using github.
