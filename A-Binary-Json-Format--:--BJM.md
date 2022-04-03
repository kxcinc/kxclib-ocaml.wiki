(status : early design memo)

Here we introduce a binary data exchange format mostly based on the popular JSON format and inspired by the OCaml non-blocking JSON library---Jsonm ( https://github.com/dbuenzli/jsonm ). We'd like to name the encoding scheme "BJM".

There are two variants of BJM: `bjmr` and `bjmc`, where the `c`-suffix means "canonical" and is designed to be a canonical encoding in the sense that two equivalent JSON value should be encoded into exactly the same string; the `r`-suffix (often omitted when there is no ambiguity) means "relaxed" and is the default variant.

We'd like to suggest to name files that contains a single JSON value encoded in BJM with extensions `.json.bjm` and `.json.bjmc`; and files that contains multiple (i.e. 0 or more) JSON values `.jsonl.bjm` or `.jsonl.bjmc`.

## ref: Jsonm tokens
```ocaml
type jsonm_token = [
  | `Null
  | `Bool of bool
  | `String of string
  | `Float of float
  | `Name of string (* object field name *)
  | `As (* start of array *)
  | `Ae (* end of array *)
  | `Os (* start of object *)
  | `Oe (* end of object *)
  ]
```

## todo: +bjmf -- BJM Feast
a variant that directly encodes jsonm_token sequences. does not need versioning. file extension ".json.bjmf" or ".jsonl.bjmf"; multiple values simply concatenated together.

header = magic : e2 98 ba (unicode : U+263A "White Smiling Face")

uses :
- same token for null, true/false, As/Ae, Os/Oe
- 01(b{6}) starting and 10(b{6}) starting for Name and String; but use raw byte encoding
- 00(b{6}) or 1110_10_00/01/10/11 for Float, following bjmc encoding rule


## basic structure
each JSON value is encoded as a sequence of `token`s (of variable but deterministic length) and `blob`s (of fixed length). an encoded value always starts with a bjm-document-header (currently min 5bytes)

multiple JSON encoded values appearing in the same file/input-source can (in case of bjmc, only the second form or a single value (i.e. a single header per file/input-source) is acceptable)
1. be simply concatenated, each with their own bjm-document-header; or
2. share a single bjm-document-header, in which case the second token in the document should be an element-count-token that gives
  the exact number of how many values this header should be applied to;
  in this case, the doc-len and checksum (if included) in the header covers all the values; or
3. a mix of the above

## versioning
in text, use the format `BJM.[version-number][optionally, "c"/"r"]`, e.g.
- `BJM.0` => BJM, Version 0
- `BJM.1` => BJM, Version 1
- `BJM.0c` => BJM Canonical, Version 0
- `BJM.0r` => BJM Relaxed, Version 0

as an code-string, use the format `bjm[optionally, "c"/"r"][version-number]`, e.g.
- `bjm0` => BJM, Version 0 (in case both c&r are acceptable or could be produced, it is recommended for producer to specify c/r)
- `bjmc0` => BJM Canonical, Version 0
- `bjmr0` => BJM Relaxed, Version 0

## tags
- 

## primitive encodings

- 

notes
```
## tags necessary

- [x] bjm header
      (version, relaxed/canonical, magic,
       unicode version, checked/not-checked,
       doc-length)
- [x] null
- [x] true / false
- [x] small nat
- [x] number and integer
- [x] field-name string
- [x] utf-8 string
- [x] element-counter / var-number
- [x] As / Ae
- [x] Os / Oe
- [x] byte string (base64-encoded, optional utf-8 prefix)
- [x] checksum (pre/post, algorithm, contents byte-length, checksum byte-length)
- [x] stuffing

## Unicode normalization convention
- unassigned code-point should be left as is
- encoder should give warnings when normalization changes any original utf-8 strings
- encoder should give error when NFKC normalization for field-names causes collision

## tag decoding
- 00(b{6}) => small natural number 2^(b); range = 0~63
- 01(b{6}) => field-name string in NFKC, 2^(b) byte-length if b not all 1's,
              in which case next tokens being 2 nats,
              - first signifying the byte-len > 62
              - second sigifying the byte-len minus character count
              no unassigned codepoint allowed
- 10(b{6}) => utf-8 string in NFC, 2^(b) byte-length if b not all 1's,
              in which case next tokens being 2 nats,
              - first signifying the byte-len > 62
              - second sigifying the byte-len minus character count
                (if containing unassigned code-point,
                 this should equals to byte-len+1)
              - unassigned code-point should be left as is
- 110(b{5}) => element count token: 2^(b) elements follows if b not all 1's,
               in which case next token being nat siginfying the count > 30
- 1110_0001 => i.e. 0xE2, start of BJM-document header
- 1110_0000 => null
- 1110_0010 => false
- 1110_0011 => true
- 1110_0100 => As; in bjmc As must be followed by an element count token
- 1110_0101 => Os, in bjmc,
               - Os must be followed by an element count token
               - field names ordered lexicographically as byte string (UTF-8 NFKC)
- 1110_0110 => Ae/Oe
- 1110_0111 => element length, followed by an nat, in case of Object,
               in bjmc, exactly complex elements must have length tags as preamble;
               "complex elements" are values (in case of obj, comb of key and value) whose
               total length requires parsing >= 5 tokens
- 1110_10_00/01/10/11 => 8/16/32-bit 2's-comp int / 64-bit IEEE 754 double-precision float
  - bjmc should always encode integers as shortest int when possible;
    i.e. also when 0 <= n < 64, n should be encoded as 00(n)_2

- 1110_11_00 => 1-byte stuffing, not allowed in bjmc
- 1110_11_01/10/11 => stuffing, followed by 1/3/7byte len-bytes, and len bytes more stuffing,
                      not allowed in bjmc

- 1111_1111 => "data-stream interrupted" symbol
- 1111_11_00/01/10 => reserved 
    - ideas: big-int/rational/float, envelop, multi-byte-tag
    - ideas: holes/missing-data/partial-data/shape(schema?)/datatype(/class?)-tag
    - ideas: uuid/timestamp(also date, etc.)
    - ideas: header extension field (flag about could/could-not ignore when not supported)
    - ideas: nested BJM document / compressed blob/nested-doc
    - ideas: element index

- 1111_010_0/1 => checksum for previous/next value;
                  followed by 1 numeric symbol value, one nat, and 1 lenth-byte, where
                  - the numeric symbol value signifies the checksum algorithm family
                  - the nat signifies the byte-len of data being checked
                  - the length-byte unsigned int gives the byte-len of checksum
                  note that the combination of the algorithm family and the checksum length
                  should uniquely decides the checksum algorithm (i.e., select a function
                  CHECK : (data_len : nat)*(data_stream : bytes) -> (checksum : byte^len))
                  not allowed in bjmc (note: you could still checksum a whole document in header)
- 1111_011_0/1 => same as 1111_010_0/1 but an placeholder, which means the checksum
                  might be invalid; the 7th bit (MSB-order) is called the "placeholder flag"
- 1111_1000 => field-name for non-NFKC / name containing unassigned code-point
               in utf-8 and next token nat signifying byte-len;
               not allowed in bjmc
- 1111_1001 => utf-8 string non-NFC normalized
               in utf-8 and next token nat signifying byte-len;
               not allowed in bjmc
- 1111_101_0/1 => base64-encoded (RFC 4648 alphabet) data-string,
                  - _0 variant may have "standard prefix", that is,
                    in ASCII-95 and <256 in len; followed by a byte sigifying its len
                    where an 0000_0000 means no prefix,
                    and the prefix string in ASCII where each char in range 0x20..0x7e
                  - _1 variant has a "non-standard prefix", that is,
                    not representable by the _0 variant;
                    followed by a string-value first as the prefix
                  and after the optional prefix, an nat signifying the byte-len,
                  and a byte stream of the raw databytes;
                  in bjmc, whether a string is represented using this encoding
                  (more specifically, the _0 variant) or not is determined using the
                  "canonical base64-encoded data-string decision algorithm"

## nat encoding
- n < 127 : as single byte, interpreted as unsigned int
- 127 <= n < 2^14 : as two bytes, first byte MSBs = 10, interpreted as unsigned int with MSB cleared
- n >= 2^14 (=16,384) : first byte = 11(c{6}), where c is
    - all 1's, then k = (next 2byte as uint16 (not all 1's),
      then len = (next k-bytes as unsigned int),
      then next len-bytes interpreted as unsigned int as the final value;
      in the case next 2bytes all 1's, the same scheme applies recursively
    - otherwise, len = (c as unsigned int),
      then next len-bytes interpreted as unsigned int as the final value

## canonical base64-encoded data-string decision algorithm
- if the string contains only base64 alphabet and the whole string is
  a valid base64 encoded string, then treat as base64-encoded data-string
- if 
    1. the whole string is ASCII-95 encodable; and
    2. the last non-base64 alphabet char occurs in the first 255 bytes; and
    3. the string after the last last non-base64 alphabet char is a valid
       base64 encoded string;
  then treat as base64-encoded data-string
- otherwise, do not treat as base64-encoded data-string

## checksum algorithm families in the first BJM version
properties: output length (incl. varlen w/ or w/o max), input length range
properties: valid or invalid in bjmc-header (valid unless marked so)

- 0 => byte-by-byte copy of the original data, truncated to output length keeping the front,
       invalid in bjmc-header
- 1 => SHA3, SHA3-384 being the recommended algorithm for bjmc
- 2..6 => reserved
- 7 => CRC16 (confirming to USB), invalid in bjmc-header
- 8 => CRC32 (confirming to ISO 3309 & Gzip & PNG), invalid in bjmc-header
- 9 => MD5 - deprecated, invalid in bjmc-header
- 10/11 => BLAKE2b/BLACK2s
- 12/13 => SHA1 / SHA2
- 14..30 => reserved

## magic numbers
mbjr : mbj-relaxed
mbjc : mbj-canonical

version 0 (prototype)
- bmjr = e2 99 94 (unicode : U+2654 "White Chess King")
- bmjc = e2 99 9A (unicode : U+265A "Black Chess King")

version 1
- bmjr = e2 99 95 (unicode : U+2655 "White Chess Queen")
- bmjc = e2 99 9B (unicode : U+265B "Black Chess Queen")

version n (0 <= n <= 5)
- bmjr = e2 99 (94+n)
- bmjr = e2 99 (9A+n)

## BJM header
magic number (always 3-bytes starting with 0xE2) + ..

### header for version 0
magic number
+ F1 : checked-flag&unicode-version (1-byte)
+ F2 : a nat, doc-length field (0 = no length info available, which case being invalid in bjmc)
+ F3 : (optional) checksum algo, placeholder-flag, len, value

- F1 => MSB = checked-flag, rest 7bit unsigned int as sy signifying
        a Unicode version, decided by:
        let year = 2000 + sy, the first Unicode version published in that year;
        this should be the minimal version capable to cover all codepoints in the document,
        whenever the minimal is economically derivable
- F3 := placeholder-flag&algo-family (1byte), len-byte (>0), checksum-value (len bytes)
    - placeholder-flag being the MSB, rest the algorithm family number as 7bit unsigned int
```