This is the first version of _wbxml-stream_ library. This is a library that implements a StAX parser for the JavaSE. The branch version is located [here](https://github.com/rickyepoderi/wbxml-stream/tree/wbxml-stream-0.1.0)  and it can be download from [here](https://sourceforge.net/projects/wbxml-stream/files/wbxml-stream-0.1.0/).

Remember that WBXML needs some definitions to work. Right now the library includes some of them (typical languages that use WBXML) but maybe you need to [define a new one](Language Definition). Check the examples of [how to use it](How to use it).

# Current Status

All the StAX needed classes are implemented (WbXmlStreamRreader, WbXmlStreamWriter, WbXmlEventReader, WbXmlEventWriter, WbXmlOutputFactory and WbXmlInputFactory) but there are some limitations:

* The ATTRIBUTE event is never returned. Please get the attributes in the START_ELEMENT (this happens in all readers of the JavaSE so it can be used in any place).
* The JAXB classes for the default definitions are not included in the library. There are some (created from DTD files of the definition) but in the test part, which is not included in the final library. If you need JAXB please create your own classes (XJC).
* The filtered readers in the WbXmlInputFactory throw unsupported exception (they are not implememted).

Please submit bugs or questions using github.
