# Module 5 - Number Systems

## Number Systems Overview

Networking uses three main number systems:

| Number System | Base (Radix) | Digits |
| --- | ---: | --- |
| Decimal | 10 | 0-9 |
| Binary | 2 | 0-1 |
| Hexadecimal | 16 | 0-9, A-F |

In positional notation, each digit's value depends on its position and the base of the number system.

## 5.1 Binary Number System

Binary represents information using two digits: 0 and 1.

- **Bit:** A single binary digit.
- **Nibble:** A group of 4 bits.
- **Byte (Octet):** A group of 8 bits.
- An octet represents 256 possible values, ranging from 0 to 255.

### Binary Positional Values

| Bit Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Power | 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

- **MSB (Most Significant Bit):** The leftmost bit with the highest positional value.
- **LSB (Least Significant Bit):** The rightmost bit with the lowest positional value.

### Binary to Decimal Conversion

Add the positional values of all bits set to 1.

Example: Convert `10110100` to decimal.

| Position Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Binary | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 |

```text
128 + 32 + 16 + 4 = 180

10110100 (Binary) = 180 (Decimal)
```

### Decimal to Binary Conversion

Start with the highest positional value and work toward the lowest.

- If the remaining decimal value is equal to or greater than the positional value, write 1 and subtract that value.
- Otherwise, write 0.
- Repeat until all eight positions are evaluated.

Example: Convert `173` to binary.

```text
173 - 128 = 45
 45 -  32 = 13
 13 -   8 = 5
  5 -   4 = 1
  1 -   1 = 0
```

| Position Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Binary | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 |

```text
173 (Decimal) = 10101101 (Binary)
```

### IPv4 Address Representation

An IPv4 address contains 32 bits divided into four 8-bit octets.

Dotted-decimal notation makes IPv4 addresses easier to read and manage.

Example:

| Octet | Decimal | Binary |
| --- | ---: | --- |
| 1 | 192 | 11000000 |
| 2 | 168 | 10101000 |
| 3 | 20 | 00010100 |
| 4 | 50 | 00110010 |

```text
Decimal: 192.168.20.50

Binary:  11000000.10101000.00010100.00110010
```

Binary conversion is fundamental to understanding IPv4 addressing, subnet masks, and subnetting.

## 5.2 Hexadecimal Number System

Hexadecimal uses 16 symbols: digits 0-9 and letters A-F.

Each hexadecimal digit represents exactly four binary bits (one nibble).

### Conversion Reference Table

| Decimal | Binary | Hexadecimal |
| ---: | --- | --- |
| 0 | 0000 | 0 |
| 1 | 0001 | 1 |
| 2 | 0010 | 2 |
| 3 | 0011 | 3 |
| 4 | 0100 | 4 |
| 5 | 0101 | 5 |
| 6 | 0110 | 6 |
| 7 | 0111 | 7 |
| 8 | 1000 | 8 |
| 9 | 1001 | 9 |
| 10 | 1010 | A |
| 11 | 1011 | B |
| 12 | 1100 | C |
| 13 | 1101 | D |
| 14 | 1110 | E |
| 15 | 1111 | F |

Two hexadecimal digits represent one byte.

### Binary to Hexadecimal Conversion

Divide the binary number into groups of four bits, starting from the right.

Convert each group into its hexadecimal equivalent.

```text
Binary:       1101 0110
Hexadecimal:    D    6

Result: D6
```

Add leading zeros if necessary to complete a four-bit group.

### Hexadecimal to Binary Conversion

Replace each hexadecimal digit with its four-bit binary equivalent.

```text
Hexadecimal:    B    9
Binary:       1011 1001

Result: 10111001
```

### Decimal to Hexadecimal Conversion

Convert the decimal value to binary, divide it into four-bit groups, and convert each group to hexadecimal.

Example:

```text
Decimal:      156
Binary:       1001 1100
Hexadecimal:    9    C

Result: 9C
```

### Hexadecimal to Decimal Conversion

Convert each hexadecimal digit to binary, then calculate its decimal equivalent.

Example:

```text
Hexadecimal:    E    5
Binary:       1110 0101

128 + 64 + 32 + 4 + 1 = 229

Result: 229
```

### Hexadecimal in Networking

Hexadecimal provides a compact representation of binary addresses.

| Address Type | Length | Representation |
| --- | --- | --- |
| IPv4 | 32 bits | Four decimal octets |
| IPv6 | 128 bits | Eight hexadecimal hextets |
| Ethernet MAC | 48 bits | Twelve hexadecimal digits |

#### IPv6 Addresses

An IPv6 address contains eight hextets in its full representation.

Each hextet contains 16 bits represented by four hexadecimal digits.

Example:

```text
2001:0db8:0000:0000:0000:0000:0000:0025
```

IPv6 addresses are not case-sensitive.

#### MAC Addresses

A standard Ethernet MAC address contains 48 bits represented by 12 hexadecimal digits.

Common representation formats:

```text
00:1A:2B:3C:4D:5E
00-1A-2B-3C-4D-5E
001A.2B3C.4D5E
```

## Quick Reference

| Decimal | Binary | Hexadecimal |
| ---: | --- | --- |
| 0 | 00000000 | 00 |
| 1 | 00000001 | 01 |
| 16 | 00010000 | 10 |
| 32 | 00100000 | 20 |
| 64 | 01000000 | 40 |
| 128 | 10000000 | 80 |
| 192 | 11000000 | C0 |
| 224 | 11100000 | E0 |
| 240 | 11110000 | F0 |
| 248 | 11111000 | F8 |
| 252 | 11111100 | FC |
| 254 | 11111110 | FE |
| 255 | 11111111 | FF |