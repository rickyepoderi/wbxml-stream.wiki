The WBXML specification defines some extensions in the chapter 5.8.4.2 (Global Extension Tokens). The exact definition is as follows:

<pre>
extension = [switchPage] (( EXT_I termstr ) | ( EXT_T index ) | EXT)
switchPage = SWTICH_PAGE pageindex
pageindex = u_int8
termstr = charset-dependent string with termination (0x00)
index = mb_u_int32 // integer index into string table.
</pre>

So there are three different types of extensions:

* EXT_I extensions (tokens EXT_I_0=0x40, EXT_I_1=0x41 and EXT_I_2=0x42). Those extensions are just the token and a character string associated.
* EXT_T extensions (tokens EXT_T_0=0x80, EXT_T_1=0x81 and EXT_T_2=0x82). The T extensions are the token and a number associated (the number is meant to reference a string in the [string table](/rickyepoderi/wbxml-stream/wiki/The String Table or STRTBL) or STRTBL) but it should be used for any other purpose).
* EXT tokens (tokens EXT_0=0xC0, EXT_1=0xC1 and EXT_2=0xC2). The EXT extensions are just the token (no string or any other information is associated).

The WBXML specification gives no meaning or interpretation for the extensions, they can be used for a specific language for whatever it wants. An extension can be found in any element value or attribute. It is another extensible aspect of the standard that can be used for a specific language.

The extensions were not implemented (or partially implemented) until version 0.4.0. That version defines three interfaces to handle each type of xstension:

* es.rickyepoderi.wbxml.document.ExtensionIPlugin: Interface to manage a EXT_I extension.
* es.rickyepoderi.wbxml.document.ExtensionTPlugin: Interface to manage a EXT_T extension.
* es.rickyepoderi.wbxml.document.ExtensionPlugin: Interface to manage a EXT extension.

When reading a document, if the parser finds an extension it gets the associated interface and call it in order to get the correct value. For that reason three new options can be used in a language to define the classes that handle extensions (if extensions are used in the language).

<pre>
wbxml.extension.EXT_I={class} // EXT_I tokens
wbxml.extension.EXT_T={class} // EXT_T token
wbxml.extension.EXT={class}   // EXT tokens
</pre>

So, it is clear how the library manages extensions when parsing/reading a WBXML document (if a extension is found, the parser looks up the class that manages that type and executes the parse method, it throws an exception if no extension class is defined in the language). But how to handle the encoding/writing?

For the moment a OpaqueContentPlugin and/or OpaqueAttributePlugin is recommended. It is quite weird and shoddy but now it is the only way (version 0.4.0). Maybe in future versions all the interfaces are re-thought and things are more consistent (but an API breakage is also necessary so it is going to be done cautiously). 