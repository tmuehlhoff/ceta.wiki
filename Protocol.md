A RS485 device connected to the A/B RS485 port EBV Ceta 104 (likely other models as well) will receive following 40-byte datagrams every 5 seconds.
The project I took as base is https://github.com/bogeyman/gamma/wiki/Protokoll, but it's on the Gamma Model and describes the protocol between the base and the according remote control, so it deviates a lot. I also took https://github.com/phiresky/ebv-theta-to-mqtt as reference.

Example:
```210a0a841700110000013e01af009401be0100800d00be01176d210a0a841700110000013e01af00```


I collected quite some samples, brought them into graphs, compared values with values I read of the display of the Ceta device and came to some conclusions. Unfortunately I didn't yet find all expected information, here comes what I have:

All datagrams are 40 byte long and sent in Hexadecimal, for the ease of displaying it, everything below is in Decimal. Byte offsets are marked with #

* #0...#2: unknown, most likely start marker, seem to be always `210a0a` ? 
* #3...#4: unknown, most likely message type, seem to be always `8417` ? 
* #5...#7: unknown, seem to be always `001100` ? 
* #8: 0,1 unknown
* #9: unknown, seem to be always 1
* (#10*256+#11*256)/10 (long int): 
* (#12*256+#13*256)/10 (long int): Nominal Temperature Water
* (#14*256+#15*256)/10 (long int): Actual Temperature Burner
* #16: duplicate of 15?
* #17: another "high byte" ?
* #18: unknown, always 0
* #19: unknown, always 128 (or 1000000, so it could be bit-coded, still it remains always the same)
* #20*256+#21*256)/10 (signed long int): Outdoor Temperature
* #21*256+#22*256)/10 (long int): Nominal Temperature Burner
* #23,#24: CRC-16 checksum (over ?)

* #26...#28: unknown, most likely start marker, seem to be always `210a0a` ? 
* #29...#30: unknown, most likely message type, even though the message is different from first part, seem to be always `8417` ? 
* #31...#33: unknown, seem to be always `001100` ?
* #34: some status 0,1,2
* #35: always 1
* ("Byte 37"*256+"Byte 38"*256)/10 (long int): Actual Temperature Water
* ("Byte 39"*256+"Byte 40"*256)/10 (long int): Nominal Temperature Water - duplicate ?

According to https://github.com/phiresky/ebv-theta-to-mqtt, Bytes 1,2,3 are 