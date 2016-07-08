This is the third version of _wbxml-stream_ library. This is a library that implements a StAX parser for the JavaSE. The release can be download from [here](https://github.com/rickyepoderi/wbxml-stream/releases/tag/0.3.0).

Remember that WBXML needs some definitions to work. Right now the library includes some of them (typical languages that use WBXML) but maybe you need to [define a new one](Language Definition). Check the examples of [how to use it](How to use it).

# New features

* Finally (I think that) I understand that the ATTRIBUTE event should not be returned in any reader (stream or event). The [javadoc for the Attribute](https://docs.oracle.com/javase/8/docs/api/javax/xml/stream/events/Attribute.html) says: "Attributes are reported as a set of events accessible from a StartElement. Other applications may report Attributes as first-order events, for example as the results of an XPath expression." So it seems that ATTRIBUTE event is never returned.

* Previously the _wbxml-stream_ library managed its own events in the Event stream. Now it was decided to replace them for a [XMLEventAllocator](https://docs.oracle.com/javase/8/docs/api/javax/xml/stream/util/XMLEventAllocator.html) and a [XMLEventFactory](https://docs.oracle.com/javase/8/docs/api/javax/xml/stream/XMLEventFactory.html). Sadly The default allocator cannot be obtained (the StAX API is not very well thought), so the library implements its own _WbXmlEventAllocator_ which is (more or less) a copy of the openjdk one.

* Now the _WbXmlInputFactory_ also manages the standard _javax.xml.stream.allocator_ property. This way you can change the event allocator for creating the event reader. By default the internal _WbXmlEventAllocator_ is used with the default _XMLEventFactory_ (_XMLEventFactory.newFactory()_).

* The library has added support for filtered readers (_createFilteredReader_ for stream and event reader). The implementation is based in saving the stream reader status and restore it later (to calculate the next accepted event).

* Some minor fixes.

# Current Status

All the StAX needed classes are implemented (WbXmlStreamRreader, WbXmlStreamWriter, WbXmlEventReader, WbXmlEventWriter, WbXmlOutputFactory and WbXmlInputFactory) but there are some limitations:

* The JAXB classes for the default definitions are not included in the library. There are some (created from DTD files of the definition) but in the test part, which is not included in the final library. If you need JAXB please create your own classes (XJC).

Please submit bugs or questions using github.