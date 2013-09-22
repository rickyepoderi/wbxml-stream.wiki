The main idea in _wbxml-stream_ comes from the C counterpart _libwbxml_, there is an intermediate representation of the WBXML document in memory. This representation is conformed by all the classes in the _es.rickyepoderi.wbxml.document_ package. Obviously this technique means that all the document resides into memory for a short time (while encoding or parsing) but the WBXML is so weird that it is enormously complicated doing it in a direct way.

Therefore any parsing from a WBXML document is first transformed into those intermediate classes (the main class from parsing is the _WbXMLParser_) and then the StAX reader iterates over this representation to read the XML events (class _WbXMLStreamReader_). The reverse process, writing a WBXML document, performs the same steps but in  the reverse order, first the XML writer (_WbXMLStreamWriter_) constructs the intermediate structure and at the end this representation is encoded into the WBXML document (_WBXMLEncoder_ class).

In order to illustrate this idea let's see an easy example. The following is a little XML of the _SI 1.0_ language:

    <?xml version="1.0"?>
    <!DOCTYPE si PUBLIC "-//WAPFORUM//DTD SI 1.0//EN" "http://www.wapforum.org/DTD/si.dtd">
    <si>
      <indication href="http://www.xyz.com/email/123/abc.wml"
                created="1999-06-25T15:23:15Z"
                si-expires="1999-06-30T00:00:00Z">
          You have 4 new emails
      </indication>
    </si>

Following the idea explained before this XML document will be transformed in the intermediate WBXML representation. That representation can be done directly using the java classes like this:

    new WbXmlDocument(
        WbXmlVersion.VERSION_1_3, 
        WbXmlInitialization.getDefinitionByFPI("-//WAPFORUM//DTD SI 1.0//EN"), 
        IanaCharset.UTF_8, 
        new WbXmlBody(
            new WbXmlElement(
                "si", 
                new WbXmlElement(
                    "indication",
                    new WbXmlAttribute[] {
                        new WbXmlAttribute("href", "http://www.xyz.com/email/123/abc.wml"),
                        new WbXmlAttribute("created", "1999-06-25T15:23:15Z"),
                        new WbXmlAttribute("si-expires", "1999-06-30T00:00:00Z")
                    },
                    "You have 4 new emails"
                )
            )
        )
    );

As it can be seen, the intermediate representation has the version, definition and charset and then all the elements of the XML document previously presented. But all this elements are packed inside the classes of the _wbxml-stream_ project.

Finally the encoder class will convert all those classes in the real WBXML document. In this case the WBXML is not very large:

    03 - WBXML version 1.3
    05 - Public Id for "SI 1.0" language
    6a - The encoding is "UTF-8" (default)
    00 - No STRTBL is used (length zero)
    45 - "Si" element with contents and no attributes
    c6 - "indication" element with content and attributes
    0a - "created" attribute
    c3 - OPAQUE start (the date is encoded with a opaque)
    07 - length of the OPAQUE 7 bytes
    19 99 06 25 15 23 15 - "1999-06-25T15:23:15Z" in the opaque
    0d - "href=http://www." attribute
    03 - STR_I start
    78 79 7a - "xyz"
    00 - end STR_I
    85 - ".com/" attribute value
    03 - STR_I start
    65 6d 61 69 6c 2f 31 32 33 2f 61 62 63 2e 77 6d 6c - "email/123/abc.wml"
    00 - end STR_I
    10 - "si-expires" attribute
    c3 - OPAQUE start (the date is encoded with a opaque)
    04 - length of the OPAQUE 4 bytes
    19 99 06 30 - "1999-06-30T00:00:00Z" in the opaque
    01 - end of attributes of "indication"
    03 - STR_I start (content of "indication")
    59 6f 75 20 68 61 76 65 20 34 20 6e 65 77 20 65 6d 61 69 6c 73 - "You have 4 new emails"
    00 - end of STR_I
    01 - end of "indication"
    01 - end of "si"

Remember that to understand why every tag of the _Si_ language is encoded in those tokens the definition is needed. Check [this page](Language definition) in order to understand how _wbxml-stream_ library manages and defines the language definitions.

So the main idea under the library it is explained. There is a intermediate java representation of the WBXML document in memory. The stream reader and writer just use that representation to read or write (no the real WBXML binary file), and the java intermediary classes are the ones who deals with the real binary file.