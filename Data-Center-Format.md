This page describes the packed `.dat` data center format used by TERA, and the unpacked `.dec` format used by Alkahest and other third-party projects. C-like primitive types, `enum`s, and `struct`s will be used.

* `bool` is equivalent to `uint8` but only allows the values `true` (`1`) and `false` (`0`).
* Integers (`uint8`, `int8`, `uint16`, `int16`, etc) are little endian.
* `float` and `double` are IEEE 754 `binary32` and `binary64`, respectively.
* `string`s are written as `NUL`-terminated UTF-16LE.

# Omissions

Before reading, please understand that this page omits two key details:

* The string normalization function.
* The string hash function.

These are not necessary for interpreting the format; they are only relevant if one wishes to construct or modify a data center file for consumption by the game. As doing so would (unfortunately) enable a staggering amount of exploits, this page intentionally omits these. Of course, they can be found by reverse engineering `TERA.exe`, but this is beyond the average malicious actor's abilities, hence this decision.

# Encryption & Compression

The packed data center files shipped with the game (`.dat`) are encrypted and compressed. Encryption is done with the Rijndael algorithm in CFB mode, using zero padding, and with block/key sizes both set to 128 bits. Note that the final block is often smaller than the block size and not correctly padded with zeros as it should be. Compression is done with the Deflate algorithm.

Encryption is applied after compression. So, a writer would compress the data first, then encrypt it. Conversely, a reader would decrypt the data first, then decompress it.

After decryption, there is a small header of the form:

```c
struct DataCenterPackedHeader
{
    uint32 decompressed_size;
    uint16 zlib_header;
};
```

`decompressed_size` is the size of the data center file once inflated.

`zlib_header` is a [zlib](https://tools.ietf.org/html/rfc1950) (§2.2) header. For packed data center files, it is always of the form `0x78 0x9c`, with all the facts that this implies about the compression method.

Immediately after this header, the compressed data follows.

Unpacked data center files (`.dec`) used by Alkahest and other third-party projects simply contain the decrypted and decompressed data. The compression header above is stripped.

# Overall Structure

The overall structure can be described like this:

```c
struct DataCenterFile
{
    DataCenterHeader header;
    DataCenterSimpleRegion<DataCenterExtension, false> extensions;
    DataCenterSegmentedRegion<DataCenterAttribute> attributes;
    DataCenterSegmentedRegion<DataCenterElement> elements;
    DataCenterStringTable<1024> values;
    DataCenterStringTable<512> names;
    DataCenterFooter footer;
};
```

# File Header

A data center file starts with this header:

```c
struct DataCenterHeader
{
    uint32 file_version;
    int32 unknown1;
    int16 unknown2;
    int16 unknown3;
    uint32 client_version;
    int32 unknown4;
    int32 unknown5;
    int32 unknown6;
    int32 unknown7;
};
```

`file_version` is currently `6`.

`unknown1`, `unknown2`, `unknown3`, `unknown4`, `unknown5`, `unknown6`, and `unknown7` are all currently `0`. Some of them are actually part of more complex tree structures, but released data centers always have them zeroed.

`client_version` is usually (but not always) the value sent in `C_CHECK_VERSION` by the client.

# File Footer

A data center file ends with this footer:

```c
struct DataCenterFooter
{
    int32 unknown1;
};
```

`unknown1` is currently `0`.

# Regions

Most of the data in data center files is arranged into regions, which may be segmented. The region structures used throughout the format are described here:

```c
struct DataCenterSimpleRegion<type T, bool off_by_one>
{
    uint32 count;
    T elements[off_by_one ? count - 1 : count];
};

struct DataCenterSegmentedSimpleRegion<type T, uint32 count>
{
    DataCenterSimpleRegion<T, false> segments[count];
};

struct DataCenterRegion<type T>
{
    uint32 full_count;
    uint32 used_count;
    T elements[full_count];
};

struct DataCenterSegmentedRegion<type T>
{
    uint32 count;
    DataCenterRegion<T> segments[count];
};
```