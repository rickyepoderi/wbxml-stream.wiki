The _wbxml-stream_ is a StAX implementation, so it is used exactly like any other StAX implementation. For example this is [the documentation for StAX in JavaEE 5](http://docs.oracle.com/javaee/5/tutorial/doc/bnbdv.html). Since JavaSE 6 StAX is part of the SE implementation as one of the ways for dealing with XML.

The important thing is that with _wbxml-stream_ you can move from DOM to WBXML and vice-versa and even from objects to WBXML (using JAXB). There are some limitations:

* The Reader classes (event and stream) do not return ATTRIBUTES. So please read them from the START_ELEMENT (no further implementation in JavaSE seems to require it).
* No JAXB classes are packaged inside the library. If the library is going to be used for JAXB the corresponding DTD / XSD should be transformed (using XJC). In the testing part there are some classes for some languages but they are only used for testing the library and not packaged inside the final library.

Let's show some examples.

### Reading Si WBXML using StAX

If we want to read the following XML but in WBXML:

    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <!DOCTYPE si PUBLIC "-//WAPFORUM//DTD SI 1.0//EN" "http://www.wapforum.org/DTD/si.dtd">
    <si>
      <indication created="1999-06-25T15:23:15Z" 
                  href="http://www.xyz.com/email/123/abc.wml" 
                  si-expires="1999-06-30T00:00:00Z">
        You have 4 new emails
      </indication>
    </si>

The reading using nextTag method is more or less the following:

    XMLInputFactory f = new WbXmlInputFactory();
    XMLStreamReader reader = f.createXMLStreamReader(new FileInputStream("si-001.wbxml"));
    // read next tag
    int type = reader.nextTag();
    // it should be "si"
    Assert.assertEquals(type, XMLStreamConstants.START_ELEMENT);
    Assert.assertEquals(reader.getName().getLocalPart(), "si");
    Assert.assertEquals(reader.getAttributeCount(), 0);
    // read the next tag
    type = reader.nextTag();
    // it should be "indication"
    Assert.assertEquals(type, XMLStreamConstants.START_ELEMENT);
    Assert.assertEquals(reader.getName().getLocalPart(), "indication");
    Assert.assertEquals(reader.getAttributeCount(), 3);
    Assert.assertEquals(reader.getAttributeValue(null, "created"), "1999-06-25T15:23:15Z");
    Assert.assertEquals(reader.getAttributeValue(null, "href"), "http://www.xyz.com/email/123/abc.wml");
    Assert.assertEquals(reader.getAttributeValue(null, "si-expires"), "1999-06-30T00:00:00Z");
    // read the element text and position to END "indication"
    Assert.assertEquals(reader.getElementText(), "You have 4 new emails");
    // read next tag
    type = reader.nextTag();
    // "si" end
    Assert.assertEquals(type, XMLStreamConstants.END_ELEMENT);
    reader.close();

But it can also be read using a loop that reads START_ELEMENTS and does the staff (getting values, attributes and so on):

    XMLInputFactory f = new WbXmlInputFactory();
    XMLStreamReader reader = f.createXMLStreamReader(new FileInputStream("si-001.wbxml"));
    boolean foundSi = false;
    boolean foundIndication = false;
    while (reader.hasNext()) {
        if (reader.getEventType() == XMLStreamConstants.START_ELEMENT) {
            if ("si".equals(reader.getLocalName())) {
                foundSi = true;
            } else if ("indication".equals(reader.getLocalName())) {
                foundIndication = true;
                Assert.assertEquals(reader.getAttributeCount(), 3);
                Assert.assertEquals(reader.getAttributeValue(null, "created"), "1999-06-25T15:23:15Z");
                Assert.assertEquals(reader.getAttributeValue(null, "href"), 
                    "http://www.xyz.com/email/123/abc.wml");
                Assert.assertEquals(reader.getAttributeValue(null, "si-expires"), "1999-06-30T00:00:00Z");
                Assert.assertEquals(reader.getElementText(), "You have 4 new emails");
            }
        }
        reader.next();
    }
    Assert.assertTrue(foundSi);
    Assert.assertTrue(foundIndication);
    reader.close();

### Writing a Si object using StAX into a ByteArray

A simple example to write the Si (but in an Object) into a ByteArray:

    Indication indication = new Indication();
    indication.setCreated("1999-06-25T15:23:15Z");
    indication.setHref("http://www.xyz.com/email/123/abc.wml");
    indication.setSiExpires("1999-06-30T00:00:00Z");
    indication.setvalue("You have 4 new emails");
    Si si = new Si();
    si.setIndication(indication);
    // write the "si" object
    XMLOutputFactory fact = new WbXmlOutputFactory();
    ByteArrayOutputStream bos = new ByteArrayOutputStream();
    XMLStreamWriter xmlStreamWriter = fact.createXMLStreamWriter(bos);
    xmlStreamWriter.writeStartDocument();
    xmlStreamWriter.writeStartElement("si");
    xmlStreamWriter.writeStartElement("indication");
    xmlStreamWriter.writeAttribute("created", si.getIndication().getCreated());
    xmlStreamWriter.writeAttribute("href", si.getIndication().getHref());
    xmlStreamWriter.writeAttribute("si-expires", si.getIndication().getSiExpires());
    xmlStreamWriter.writeCharacters(si.getIndication().getvalue());
    xmlStreamWriter.writeEndElement();
    xmlStreamWriter.writeEndElement();
    xmlStreamWriter.writeEndDocument();
    xmlStreamWriter.close();

### Transforming from DOM to WBXML

Here it is a simple example of how using the library to write a DOM document into a WBXML file.

    // read the XML using DOM
    InputStream in = new FileInputStream("syncml-001.xml");
    DocumentBuilderFactory domFact = DocumentBuilderFactory.newInstance();
    domFact.setNamespaceAware(true);
    domFact.setIgnoringElementContentWhitespace(true);
    DocumentBuilder domBuilder = domFact.newDocumentBuilder();
    Document doc = domBuilder.parse(in);
    Element element = doc.getDocumentElement();
    // locate the definition of the WBXML using the name
    WbXmlDefinition definition = WbXmlInitialization.getDefinitionByName("SI 1.0");
    // create the StAX stream writer using the definition
    OutputStream out = new FileOutputStream("syncml-001.wbxml");
    XMLOutputFactory fact = new WbXmlOutputFactory();
    fact.setProperty(WbXmlOutputFactory.DEFINITION_PROPERTY, definition);
    XMLStreamWriter xmlStreamWriter = fact.createXMLStreamWriter(out);
    // create a transformer to convert DOM into StAX
    Transformer xformer = TransformerFactory.newInstance().newTransformer();
    Source domSource = new DOMSource(doc);
    StAXResult staxResult = new StAXResult(xmlStreamWriter);
    xformer.transform(domSource, staxResult);

### Read a WBXML file into a JAXB Object

Because Java has the nice JAXB, you can use the StAX reader to read a WBXML into a JAXB object. Obviously the JAXB _Si_ class should be created using the _xjc_ command. This implementation does not give any JAXB classes for the definitions. Only some of them were created but only for testing purposes (the classes are in the testing part of the maven project). Here it is a example of reading the object from a WBXML file and then writing it to the standard output as XML.

    // read the wbxml input file from a StAX stream
    InputStream in = new FileInputStream("si-001.wbxml");
    XMLInputFactory fact = new WbXmlInputFactory();
    XMLStreamReader reader = fact.createXMLStreamReader(in);
    // create the object from the StAX stream reader
    JAXBContext jc = JAXBContext.newInstance(Si.class);
    Unmarshaller unmarshaller = jc.createUnmarshaller();
    Si si = unmarshaller.unmarshal(xmlStreamReader);
    // create a default marshaller for XML output
    Marshaller marshaller = jc.createMarshaller();
    marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);
    marshaller.marshal(obj, System.out);

### Handling previous versions

Since version 0.2.0 the _wbxml-stream_ library let you specify the version (WBXML version from 1.0 to 1.3) for encoding/writing. For example if you want to transform a SL 1.0 XML document to WBXML version 1.0 you can specify the version in the factory (new property). It is the same example than before but now you can add the _WbXmlOutputFactory.VERSION_PROPERTY_ to specify the output WBXML version.

    // read the XML using DOM
    InputStream in = new FileInputStream("sl-001.xml");
    DocumentBuilderFactory domFact = DocumentBuilderFactory.newInstance();
    domFact.setNamespaceAware(true);
    domFact.setIgnoringElementContentWhitespace(true);
    DocumentBuilder domBuilder = domFact.newDocumentBuilder();
    Document doc = domBuilder.parse(in);
    Element element = doc.getDocumentElement();
    // locate the definition of the WBXML using the name
    WbXmlDefinition definition = WbXmlInitialization.getDefinitionByName("SL 1.0");
    // create the StAX stream writer using the definition
    OutputStream out = new FileOutputStream("sl-001.wbxml");
    XMLOutputFactory fact = new WbXmlOutputFactory();
    fact.setProperty(WbXmlOutputFactory.DEFINITION_PROPERTY, definition);
    fact.setProperty(WbXmlOutputFactory.VERSION_PROPERTY, WbXmlVerision.VERSION_1_0);
    XMLStreamWriter xmlStreamWriter = fact.createXMLStreamWriter(out);
    // create a transformer to convert DOM into StAX
    Transformer xformer = TransformerFactory.newInstance().newTransformer();
    Source domSource = new DOMSource(doc);
    StAXResult staxResult = new StAXResult(xmlStreamWriter);
    xformer.transform(domSource, staxResult);

### Using a filtered stream

Version 0.3.0 of the library adds support for the filtered readers (stream and event). The filtered readers lets you to only report some events. The following example checks the implementation only returning the START_ELEMENT event of a _Si_ WBXML file containing the same XML presented at the beginning.

        XMLInputFactory f = new WbXmlInputFactory();
        XMLStreamReader reader = f.createXMLStreamReader(in);
        StreamFilter filter = new StreamFilter() {
            @Override
            public boolean accept(XMLStreamReader reader) {
                return reader.getEventType() == XMLStreamConstants.START_ELEMENT;
            }
        };
        reader = f.createFilteredReader(reader, filter);
        // it should be start document
        Assert.assertEquals(XMLStreamConstants.START_DOCUMENT, reader.getEventType());
        // read next => it should be "si"
        Assert.assertEquals(XMLStreamConstants.START_ELEMENT, reader.next());
        Assert.assertEquals("si", reader.getName().getLocalPart());
        Assert.assertEquals(0, reader.getAttributeCount());
        // next it should be "indication"
        Assert.assertEquals(XMLStreamConstants.START_ELEMENT, reader.next());
        Assert.assertEquals("indication", reader.getName().getLocalPart());
        Assert.assertEquals(3, reader.getAttributeCount());
        Assert.assertEquals("1999-06-25T15:23:15Z", reader.getAttributeValue(null, "created"));
        Assert.assertEquals("http://www.xyz.com/email/123/abc.wml", reader.getAttributeValue(null, "href"));
        Assert.assertEquals("1999-06-30T00:00:00Z", reader.getAttributeValue(null, "si-expires"));
        Assert.assertEquals("You have 4 new emails", reader.getElementText());
        Assert.assertEquals(XMLStreamConstants.END_ELEMENT, reader.getEventType());
        // no more start elements
        Assert.assertFalse(reader.hasNext());