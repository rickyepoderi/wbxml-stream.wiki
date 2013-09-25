One of the odd things about the WBXML format is the *String table* or STRTBL. In any WBXML document the strings that the document contains can be directly inserted in the document using a STR_I or it can be just a pointer to a string placed in the STRTBL. If you look to the specification of the format any string is defined like this:

    string      = inline | tableref
    inline      = STR_I termstr
    tableref    = STR_T index
    termstr     = charset-dependent string with termination
    index       = mb_u_int32  // integer index into string table.

A _inline_ (STR_I) string is just a charset dependent string placed between a STR_I token (0x03) and the termination token (0x00) but a _tableref_ (STR_T) string is the STR_T token (0x83) and a number which marks the start of this string in the STRTBL. Besides the _tableref_ strings, some other things can also be placed in the STRTBL (for example a tag element which has no numeric assigment, or the FPI of a language when it has no public id). Usually using the STRTBL for anything which is not a _tableref_ string is rare (and possibly an error in the encoding). 

Therefore this STRTBL or String Table can be present in a document or not. An encoding process can decide to use STR_T or STR_I strings, the former needs the STRTBL and the second option does not use it. Besides the STRTBL is placed at the beginning of the WBXML document, so if the encoding use this table it needs two phases: in the first one the STRTBL is calculated; in the second phase the document can be written. The STRTBL is calculated during the first phase (strings are added to it while they are found), so it is impossible to write it before the real data until the second phase.

For all those reasons the _wbxml-stream_ lets create all the encoder objects (WbXmlEncoder and WbXmlStreamWriter) specifying which is the use the STRTBL is going to have. Inside the WbXmlOutputFactory the type of encoding is managed as a property. Three options are used:

* **IF_NEEDED**: All the string are encoded using _inline_ or STR_I (no use of the STRTBL is done) but, if some weird condition needs the use the STRTBL, the second phase is performed. Using this type of encoding usually only one phase is executed. But obviously this option needs to first encode the WBXML in a ByteArray and then write it to the real OutputStream (if second phase is not needed the array is written directly, if the second phase is necessary the second phase is performed directly against the real output stream). This is the default when no type is specified.
* **ALWAYS**: All the strings are encoded using _tableref_ or STR_T, so the STRTBL is always used. Two phases are always performed. The first one performs the process against a ByteArray and calculates the STRTBL, the second phase writes the real WBXML document against the output stream.
* **NO**: As in the first type the strings are writen _inline_ or STR_I. But if the STRTBL is needed for some reason it throws an Exception. This way only one phase is always done. This options is recommended if the language is well defined and it is known the STRTBL is not going to be used.


