# Technical Description of the binary format

## Supported formats in messages

Each field of a message can be of one of the following types:

- char - 8 bit integer,
- boolean - same size as char, 0 - false, !0 - true,
- int - 32 bit integer,
- long - 64 bit integer,
- float - 32 bit floating point,
- double - 64 bit floating point,
- string - utf-8 encoded string of size up to 65KB.
- composite - a field which itself encodes a set of fields of the above-mentioned types(can be nested),
- association - a map of Int to encodable element type,
- list - a more compact list of fields when they have the same type.

All fields in a message can also be marked as optional or required.

## Object binary description

Every message serialized into this binary format consists of the following structure:

1. Object Header
2. Fields
3. Object Footer

On top of that, every individual field consists of the following structures:

1. Field Header
2. Field payload
3. Field Footer

## Object Header

Object Header contains information about this serialized message:

1. Version - 2 bytes
    - Top byte disambiguates serialization incompatibility
    - Bottom byte is used for minor compatible versioning differences.

2. Total bytes that this message is expected to contain - 2 bytes
    - While 2 bytes for message size are limiting the maximum size of the message to 65KB, it also allows us
      to create ways of reading messages that prevent buffer overruns.

3. Message sequence id - 4 bytes
    - This allows users to place custom sequence ids into the message, more easily managing handling of multiple messages.


## Object Footer

The Object Footer is mostly used for message correctness verification and consists of the following information:

1. 4 byte CRC-32 field
2. Footer flag sentinel - `0x73736266`.

## Fields

Fields are serialized in this binary format simply as byte sequences in the message.

### Fields Header

Every field contains a header that contains metadata about the field. The contents of the field header are as follows:

1. field type - 1 byte
    - this field tells the deserializer what the expected type of the field is, as well as how to process it. 
2. control type - 1 byte
    - This is a special type field, which is a byte mask that holds information about whether this field is optional, whether it is present(should be processed),
      is a list, is an association. Other mask bits are reserved for future use.
3. composite type id - 2 bytes
   - In the case of the field being of composite type, this will be set to non-zero value that applications can use to disambiguate
     which type this composite type actually defines.
   - If the field type is not composite, this will be set to 0.

If a field is marked as optional and also not present in the message, the entire field payload is not present.

### Field Payload

Field payload stores the actual bytes of the field inside the message.

Payload format depends on which type this field is, as well as whether its a list/association. All fields inside a list or an association
must be of the same field type as the field itself.

For simple non-list non-association fields:

1. Every field with ahead-of-time bound size(char, bool, its, floats) are plainly stored with no extra data.
2. string type is stored as a 2byte size followed by that many bytes of utf-8 encoded string byte sequence.
3. Composite field stores full field definitions for all fields inside that composition.

If the field is declared to be a list or an association, the payload is prepended with 2 byte size information, followed
by that many fields.

On top of that, if a field is an association, its payload will instead be 2 fields:

1. 4 byte int key
2. serialized field payload.

Associations guarantee that there can be no 2 entries with the same key. 

In essence, a list field and a composite field are serialized in the same manner, as a flat list of subfields.

### Field Footer

The field footer consists of a single 1 byte bit-sum checksum, for individual field validation purposes.