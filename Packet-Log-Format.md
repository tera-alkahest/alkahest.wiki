This page describes the `.pkt` packet log format used by Alkahest.

* C/C++-like primitive types, `enum`s, `struct`s, and `union`s will be used.
* `bool` is equivalent to `uint8_t` but only allows the values `true` (`1`) and `false` (`0`).
* Integers (`uint8_t`, `int8_t`, `uint16_t`, `int16_t`, etc) are little endian.
* `float` and `double` are IEEE 754 `binary32` and `binary64`, respectively.
* `string`s are written as `NUL`-terminated UTF-16LE.
* Fields are laid out in the declared order with no implied padding anywhere (except as needed in `union`s).

# Overall Structure

The overall structure can be described like this:

```c
struct PacketLogFile
{
    PacketLogHeader header;
    PacketLogExtendedHeader ex_header;
    PacketLogServerList server_list;
    PacketLogEntry entries[];
};
```

# File Header

A packet log file starts with this initial header:

```c
struct PacketLogHeader
{
    uint8_t magic[4];
    uint8_t compressed;
};
```

`magic` shall be the bytes `0x54`, `0x50`, `0x50`, `0x4C`, which is the string `"TPPL"` (TERA Proxy Packet Log) encoded as ASCII.

`compressed`, if non-zero, indicates that the rest of the file is compressed with the Deflate algorithm. It is recommended, although not required, that `compressed` is used to indicate the compression level used when writing the file; that is, it should be a value from `0` (no compression) to `9` (best compression).

# Extended Header

After the basic file header, extended information needed to understand the rest of the file follows:

```c
struct PacketLogExtendedHeader
{
    uint32_t file_version;
    PacketLogRegion region;
    uint32_t client_version;
};
```

`file_version` is currently `0`.

Valid `region` values are as follows:

```c
enum PacketLogRegion : uint8_t
{
    PACKET_LOG_DE = 0,
    PACKET_LOG_FR = 1,
    PACKET_LOG_JP = 2,
    PACKET_LOG_KR = 3,
    PACKET_LOG_NA = 4,
    PACKET_LOG_RU = 5,
    PACKET_LOG_SE = 6,
    PACKET_LOG_TH = 7,
    PACKET_LOG_TW = 8,
    PACKET_LOG_UK = 9,
};
```

`PACKET_LOG_DE` and `PACKET_LOG_FR` are only separate regions in the sense that they use different SLS addresses than `PACKET_LOG_UK`. A writer is allowed to just use `PACKET_LOG_UK` instead of differentiating between these three.

`client_version` is used to indicate which set of opcodes and packet definitions to use when processing the packet log. It might be `311383` or `313577`, for example.

# Server List

Following the extended header is the server list:

```c
struct PacketLogServerList
{
    uint32_t count;
    PacketLogServer list[count];
};
```

Each server entry is encoded as such:

```c
struct PacketLogServer
{
    int32_t id;
    string name;
    bool ipv6;
    uint8_t real_ip[ipv6 ? 16 : 4];
    uint16_t real_port;
    uint8_t proxy_ip[ipv6 ? 16 : 4];
    uint16_t proxy_port;
};
```

`id`, `name`, `real_ip`, and `real_port` shall be the original values from the official SLS. `id` uniquely identifies a server. `name` shall be taken from the `raw_name` attribute on the `name` element in the SLS response.

`real_ip` and `real_port` indicate where the official game server was listening. `proxy_ip` and `proxy_port` indicate where the proxy server was listening.

Currently, `ipv6` is always `false`.

# Packet Entry

The rest of the file is a series of packet entries until EOF is reached:

```c
struct PacketLogEntry
{
    uint64_t timestamp;
    int32_t server_id;
    PacketLogDirection direction;
    uint16_t code;
    uint16_t length;
    uint8_t payload[length];
};
```

`timestamp` is Unix time in milliseconds.

`server_id` is used to correlate the packet with one of the servers in the header.

Valid `direction` values are as follows:

```c
enum PacketLogDirection : uint8
{
    PACKET_LOG_C2S = 0,
    PACKET_LOG_S2C = 1,
};
```

`code` indicates what kind of packet is being read. It shall be a valid operation code per `client_version` in the header.

`length` shall be the length of `payload` in bytes. `payload` shall not include the packet header.