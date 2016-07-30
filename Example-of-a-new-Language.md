WBXML is a binary language that assigns numeric values for common tag and attribute names. So besides a DTD or XSD, in WBXML every new language needs a definition of those numeric assignments. In the _wbxml-stream_ project the numeric values are assigned using a common java properties file. In order to check what is the syntax of a definition file check [this page](Language Definition).

Then a sample new language definition will be added following the _wbxml-stream_ way. Obviously the new language is a completely invented one. Suppose the DTD of the language is the following:

    <!DOCTYPE BOOKMARKS [
    
    <!ELEMENT BOOKMARKS (BOOKMARK+)>
    <!ELEMENT BOOKMARK (NAME,DESCRIPTION?,LINK)>
    <!ELEMENT NAME (#PCDATA)>
    <!ELEMENT DESCRIPTION (#PCDATA)>
    <!ELEMENT LINK (#PCDATA)>

    <!ATTLIST BOOKMARK CATEGORY CDATA #IMPLIED>
    <!ATTLIST BOOKMARK DATE CDATA #IMPLIED>

    ]>

An example XML of the DTD could be something like the following:

    <?xml version="1.0"?>
    <!DOCTYPE BOOKMARKS>
    <BOOKMARKS>
      <BOOKMARK CATEGORY="Programming" DATE="01/02/2013">
        <NAME>wbxml-stream project</NAME>
        <LINK>https://github.com/rickyepoderi/wbxml-stream</LINK>
      </BOOKMARK>
      <BOOKMARK CATEGORY="webmail">
        <NAME>gmail</NAME>
        <DESCRIPTION>The google mail page...</DESCRIPTION>
        <LINK>https://mail.google.com</LINK>
      </BOOKMARK>
    </BOOKMARKS>

Let's start with the definition, first of all the main properties are going to be defined:

    wbxml.name=Bookmark Sample
    wbxml.publicid=0x01
    #wbxml.xmlpublicidentifier=
    #wbxml.xmlurireference=
    wbxml.rootelement=BOOKMARKS
    #wbxml.class=

Cos it is a sample it receives the unknown public identifier and no FIP or url is set for the DTD. Now all the tags tokens should be defined, in a real definition these tags will be specified in some documentation but here it is supposed that all the tags are defined incrementally starting at 5 (5 is the first possible tag in WBXML) and in only one page (0):

    wbxml.tag.0.BOOKMARKS=0x05
    wbxml.tag.0.BOOKMARK=0x06
    wbxml.tag.0.NAME=0x07
    wbxml.tag.0.DESCRIPTION=0x08
    wbxml.tag.0.LINK=0x09

Then the attributes are defined. But it is going to be assumed that _webmail_ category is a very common one. So the attribute _CATEGORY="webmail"_ is going to be hardcoded. In WBXML just one token can pack the attribute and the starting part of the value (in our case it is all the value). This way the attribute definition is like the following:

    wbxml.attr.0.CATEGORY=0x05
    wbxml.attr.0.CATEGORY.webmail=0x06
    wbxml.attr.0.CATEGORY.webmail.value=webmail
    wbxml.attr.0.DATE=0x07

Finally some extensions are defined. Because all the links have some common parts, the extensions represent those typical strings:

    wbxml.ext.http=0x04
    wbxml.ext.http.value=http://
    wbxml.ext.https=0x05
    wbxml.ext.https.value=https://
    wbxml.ext.httpwww=0x06
    wbxml.ext.httpwww.value=http://www.
    wbxml.ext.httpswww=0x07
    wbxml.ext.httpswww.value=https://www.
    wbxml.ext.com=0x08
    wbxml.ext.com.value=.com

Although _wbxml-stream_ library manages those extensions by default you have to think that this is a specific feature in your language (it is better to not include extension tokens in a definition if you want any other WBXML library to handle your documents). Since version 0.4.0 the default EXT_0 handle class should be added in order to parse those extensions:

    wbxml.extension.EXT_T=es.rickyepoderi.wbxml.document.opaque.DefaultExtTExtension
 
And that is all. The new definition is complete. A properties file _wbxml.bookmark.properties_ with those keys and values is created and placed in directory _sample/bookmark/definition_ inside my home directory. This way if I invoke the **Xml2WbXml** command including my home in the classpath and redefining definitions path, only my new definition appears:

    $ java -cp target/wbxml-stream-0.1.0.jar:/home/ricky \
      -Des.rickyepoderi.wbxml.definition.path=sample/bookmark/definition \
      es.rickyepoderi.wbxml.tools.Xml2WbXml

So if a _sample.xml_ file is created with the example presented before, it could be converted into WBXML.

    $ java -cp target/wbxml-stream-0.1.0.jar:/home/ricky \
      -Des.rickyepoderi.wbxml.definition.path=sample/bookmark/definition \
      es.rickyepoderi.wbxml.tools.Xml2WbXml -d "Bookmark Sample" ~/sample.xml ~/sample.wbxml

The WBXML file contains the following (bytes in hexa):

    03 - Version 1.3 of the WBXML
    01 - Unknown public id (as defined in the properties file)
    6a - The encoding is UTF8 (default)
    00 - The STRTBL is not used
    45 - BOOKMARKS with contents
    c6 - BOOKMARK with contents and attributes
    05 - CATEGORY attr
    03 - STR_I start
    50 72 6f 67 72 61 6d 6d 69 6e 67 - Programming
    00 - END of STR_I
    07 - DATE attr
    03 - STR_I start
    30 31 2f 30 32 2f 32 30 31 33 - 01/02/2013
    00 - END of STR_I
    01 - END attrs
    47 - NAME with contents
    03 - STR_I start
    77 62 78 6d 6c 2d 73 74 72 65 6d 61 20 70 72 6f 6a 65 63 74 - wbxml-stream project
    00 - END of STR_I
    01 - END of NAME
    49 - LINK with content
    80 - EXT_T_0 (extension)
    05 - https://
    03 - STR_I start
    67 69 74 78 75 62 - github
    00 - END of STR_I
    80 - EXT_T_0 (extension)
    08 - .com
    03 - STR_I start
    2f 72 69 63 6b 79 65 70 6f 64 65 72 69 2f 77 62 78 6d 6c 2d 73 74 72 65 61 6d - /rickyepoderi/wbxml-stream
    00 - END of STR_I 
    01 - END of LINK
    01 - END of BOOKMARK
    c6 - BOOKMARK with contents and attributes
    06 - CATEGORY=webmail attr
    01 - END attrs
    47 - NAME with contents
    03 - STR_I start
    67 6d 61 69 6c - gmail
    00 - END of STR_I
    01 - END of NAME
    48 - DESCRIPTION with contents
    03 - STR_I start
    54 68 65 20 67 6f 6f 67 6c 65 20 6d 61 69 6c 20 70 61 67 65 2e 2e 2e - The google mail page...
    00 - END of STR_I
    01 - END of DESCRIPTION
    49 - LINK with content
    80 - EXT_T_0 (extension)
    05 - https://
    03 - STR_I start
    6d 61 69 6c 2e 67 6f 6f 67 6c 65 - mail.google
    00 - END of STR_I
    80 - EXT_T_0 (extension)
    08 - .com
    01 - END of LINK
    01 - END of BOOKMARK
    01 - END of BOOKMARS

And of course the result can be reverted using the **WbXml2Xml** command:

    $ java -cp target/wbxml-stream-0.1.0.jar:/home/ricky \
      -Des.rickyepoderi.wbxml.definition.path=sample/bookmark/definition \
      es.rickyepoderi.wbxml.tools.WbXml2Xml -d "Bookmark Sample" ~/sample.wbxml -
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <BOOKMARKS>
        <BOOKMARK CATEGORY="Programming" DATE="01/02/2013">
            <NAME>wbxml-stream project</NAME>
            <LINK>https://github.com/rickyepoderi/wbxml-stream</LINK>
        </BOOKMARK>
        <BOOKMARK CATEGORY="webmail">
            <NAME>gmail</NAME>
            <DESCRIPTION>The google mail page...</DESCRIPTION>
            <LINK>https://mail.google.com</LINK>
       </BOOKMARK>
    </BOOKMARKS>

So the new definition is working.