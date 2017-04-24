This page describes the `.pkt` packet log format used by Alkahest. C-like `enum`s and `struct`s will be used. `bool` is equivalent to `uint8` but only allows the values `1` and `0`. `string`s are written as in TERA's protocol and file formats, i.e. `NUL`-terminated UTF-16LE.

# File Header

A packet log file starts with this simple header:

```c
struct PacketLogHeader
{
    uint8 magic[4];
    uint8 compressed;
};
```

`magic` shall be the bytes `0x54`, `0x50`, `0x50`, `0x4C`, which is the string `"TPPL"` (TERA Proxy Packet Log) encoded as ASCII.

`compressed`, if non-zero, indicates that the file is compressed with the DEFLATE algorithm. It's recommended, although not required, that `compressed` is used to indicate the compression level used when writing the file; that is, it should be a value from `0` (no compression) to `9` (best compression). If `compressed` is non-zero, then from this point on, the file must be decompressed.

# Extended Header

```c
enum PacketLogRegion : uint8
{
    PACKET_LOG_DE = 0,
    PACKET_LOG_FR = 1,
    PACKET_LOG_JP = 2,
    PACKET_LOG_KR = 3,
    PACKET_LOG_NA = 4,
    PACKET_LOG_RU = 5,
    PACKET_LOG_TW = 6,
    PACKET_LOG_UK = 7
};

struct PacketLogServer
{
    int32 id;
    string name;
    bool ipv6;
    uint8 real_ip[ipv6 ? 16 : 4];
    uint16 real_port;
    uint8 proxy_ip[ipv6 ? 16 : 4];
    uint16 proxy_port;
};

struct PacketLogExtendedHeader
{
    uint32 file_version;
    PacketLogRegion region;
    uint32 client_version;
    uint32 server_count;
    PacketLogServer servers[server_count];
};
```

# Packet Entry

```c
enum PacketLogDirection : uint8
{
    PACKET_LOG_C2S = 0,
    PACKET_LOG_S2C = 1
};

struct PacketLogEntry
{
    uint64 timestamp;
    int32 server_id;
    PacketLogDirection direction;
    uint16 op_code;
    uint16 length;
    uint8 payload[length];
};
```