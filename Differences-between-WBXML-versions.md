This page does a little summary for the four wbxml specification versions (1.0 - 1.3). It summarizes the differences between them in order to properly handle their differences inside the library. Version 0.1 of wbxml-stream only manages last version 1.3 (no special handling is done for other versions). Since version 0.2.0 the library lets you specify the version to manage and takes into account the subtle differences between versions.

### WBXML_VERSION_10 (WBXML-30-Apr-98.pdf)

```
start = version publicid strtbl 1*content
strtbl = length *byte
content = element | string | extension | entity | pi

element = stag [ 1*attribute END ] [ *content END ]
stag = TAG | ( LITERAL index )
attribute = attrStart *attrValue
attrStart = ATTRSTART | ( LITERAL index )
attrValue = ATTRVALUE | string | extension | entity

extension = ( EXT_I termstr ) | ( EXT_T index ) | EXT

string = inline | tableref
inline = STR_I termstr
tableref = STR_T index

entity  = ENTITY entcode
entcode = mb_u_int32 // UCS-4 character code

pi = PI attrStart *attrValue END

version = u_int8 containing WBXML version number
publicid = mb_u_int32 | ( zero index )
termstr = charset-dependent string with termination
index = mb_u_int32 // integer index into string table.
length = mb_u_int32 // integer length.
zero = u_int8 // containing the value zero (0)
```

### WBXML_VERSION_11 (SPEC-WBXML-19990616.pdf)

```
start = version publicid charset strtbl body
strtbl = length *byte
body = *pi element *pi
element = stag [ 1*attribute END ] [ *content END ]

content = element | string | extension | entity | pi | opaque

stag = TAG | ( LITERAL index )
attribute = attrStart *attrValue
attrStart = ATTRSTART | ( LITERAL index )
attrValue = ATTRVALUE | string | extension | entity

extension = ( EXT_I termstr ) | ( EXT_T index ) | EXT

string = inline | tableref
inline = STR_I termstr
tableref = STR_T index

entity = ENTITY entcode
entcode = mb_u_int32 // UCS-4 character code

pi = PI attrStart *attrValue END

opaque = OPAQUE length *byte

version = u_int8 containing WBXML version number
publicid = mb_u_int32 | ( zero index )
charset = mb_u_int32
termstr = charset-dependent string with termination
index = mb_u_int32 // integer index into string table.
length = mb_u_int32 // integer length.
zero = u_int8 // containing the value zero (0)
```

changes:
* charset added to the start element (version 0.2.0 correctly manages encodings).
* The body is added instead of being 1*content (this is very weird and it is not managed by _wbxml_stream_).
* opaque added as a content (version 0.2.0 throws an exception if an opaque tag is found parsing a document of version 1.0, in encoding the opaque is not used and warning message is logged if opaque defined and version 1.0).

### WBXML_VERSION_12 (SPEC-WBXML-19990616.pdf)

```
start = version publicid charset strtbl body
strtbl = length *byte
body = *pi element *pi
element = ([switchPage] stag) [ 1*attribute END ] [ *content END ]

content = element | string | extension | entity | pi | opaque

stag = TAG | ( LITERAL index )
attribute = attrStart *attrValue
attrStart = ([switchPage] ATTRSTART) | ( LITERAL index )
attrValue = ([switchPage] ATTRVALUE) | string | extension | entity | opaque

extension = [switchPage] (( EXT_I termstr ) | ( EXT_T index ) | EXT)

string = inline | tableref
switchPage = SWTICH_PAGE pageindex
inline = STR_I termstr
tableref = STR_T index

entity = ENTITY entcode
entcode = mb_u_int32 // UCS-4 character code

pi = PI attrStart *attrValue END

opaque = OPAQUE length *byte

version = u_int8 containing WBXML version number
publicid = mb_u_int32 | ( zero index )
charset = mb_u_int32
termstr = charset-dependent string with termination
index = mb_u_int32 // integer index into string table.
length = mb_u_int32 // integer length.
zero = u_int8 // containing the value zero (0)
pageindex = u_int8
```
changes:
* switchPage added to element, attrStart, attrValue, extension (version 0.2.0 throws an exception if a switch is found parsing or encoding in a document of version 1.1 or 1.0).
* opaque added as attrValue (in parsing results into an exception, in encoding opaques are not used and a warning is thrown).

### WBXML_VERSION_13 (wap-192-wbxml-20010725-a.pdf)

```
start = version publicid charset strtbl body
strtbl = length *byte
body = *pi element *pi
element = ([switchPage] stag) [ 1*attribute END ] [ *content END ]

content = element | string | extension | entity | pi | opaque

stag = TAG | (literalTag index)
literalTag = LITERAL | LITERAL_A | LITERAL_C | LITERAL_AC
attribute = attrStart *attrValue
attrStart = ([switchPage] ATTRSTART) | ( LITERAL index )
attrValue = ([switchPage] ATTRVALUE) | string | extension | entity | opaque

extension = [switchPage] (( EXT_I termstr ) | ( EXT_T index ) | EXT)

string = inline | tableref
switchPage = SWTICH_PAGE pageindex
inline = STR_I termstr
tableref = STR_T index

entity = ENTITY entcode
entcode = mb_u_int32 // UCS-4 character code

pi = PI attrStart *attrValue END

opaque = OPAQUE length *byte

version = u_int8 containing WBXML version number
publicid = mb_u_int32 | ( zero index )
charset = mb_u_int32
termstr = charset-dependent string with termination
index = mb_u_int32 // integer index into string table.
length = mb_u_int32 // integer length.
zero = u_int8 // containing the value zero (0)
pageindex = u_int8
```

changes:
* added literalTag with special LITERAL_A (an unknown tag posessing attributes but no content), LITERAL_C (an unknown tag posessing content but no attributes) and LITERAL_AC (an unknown tag posessing both attributes and content). But this is just to give a proper definition because all of the literals are already defined since version 1.0. So no change between version 1.2 and 1.3.