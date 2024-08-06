1. Begin transmission.
2. Write byte `0x3E`, which means calling the _AltManufacturingAccess_ function.
3. Write the DF address in Little Endian.
4. Write data in Little Endian.
5. End transmission.
6. Begin transmission.
7. Write byte `0x60`, which means calling the _MacDataChecksum_ function.
8. Write checksum byte.
9. Write length byte - it will automatically be sent to the following `0x61` _MacDataLength_ function.
10. End transmission.

Сhecksum is calculated by summing the bytes of the DF address and the data bytes, followed by inversion and truncation to one byte.

Length is the total number of bytes: `address length` + `data length` + `checksum length` + `length length` itself.

Or in other words: `data length` + `4`.

For example you want to change the "Charge Term Taper Current":
- DF address: `0x4693`
- DF address length: 2 bytes
- Data length for I2 DF type: 2 bytes
- Data (new value): 16 mA = `0x0010`
- Checksum length: 1 byte
- Length length: 1 byte

> Basically, if we have a value 0xAAaa, it means:
> - byte 0xaa goes to the address 0x4693
> - byte 0xAA goes to the address 0x4694

Send the data:
```
beginTransmission
write: 0x3E - call the function AltManufacturingAccess
write: 0x[ 93 46 ] - the DF address in Little Endian
write: 0x[ 10 00 ] - the data in Little Endian
endTransmission
```

All bytes sent during the session: `[ 3E 93 46 10 00 ]`

Calculate the checksum:
```
0x93 + 0x46 + 0x10 + 0x00 = E9
byte(~0x00E9) = byte(0xFF16) = 0x16
```

Calculate the length:
```
2 + 2 + 2 = 6
```

Send the checksum and length:
```
beginTransmission
write: 0x60 - call the function MACDataChecksum
write: 0x16 - calculated checksum
write: 0x06 - calculated length
endTransmission
```

All bytes sent during the session: `[ 60 16 06 ]`

## Credits
* User "silomilo" from the Texas Intruments forum:
  - https://e2e.ti.com/support/power-management-group/power-management/f/power-management-forum/738029/bq28z610-data-flash-access-issues/2726302#2726302

## Sources
* [data_flash_access.cpp#dfWriteBytes()](https://github.com/asilichenko/bq28z610-arduino-driver/blob/master/data_flash_access.cpp#L133)
* [utils.cpp#sendData()](https://github.com/asilichenko/bq28z610-arduino-driver/blob/master/utils.cpp#L101)