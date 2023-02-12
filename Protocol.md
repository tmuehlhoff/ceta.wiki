A RS485 device connected to the A/B RS485 port EBV Ceta 104 (likely other models as well) will receive following 40-byte datagrams every 5 seconds.
The project I took as base is https://github.com/bogeyman/gamma/wiki/Protokoll, but it's on the Gamma Model and describes the protocol between the base and the according remote control, so it deviates a lot.

Example:
```210a0a841700110000013e01af009401be0100800d00be01176d210a0a841700110000013e01af00```


I collected quite some samples, brought them into graphs, compared values with values I read of the display of the Ceta device and came to some conclusions. Unfortunately I didn't yet find all expected information, here comes what I have:

All datagrams are 40 byte long and sent in Hexadecimal, for the ease of displaying it, everything below is in Decimal.

"Bytes 0-8": Unknown, seem to be always `210a0a8417001100`
"Byte 9": 0,1 unknown
"Byte 10": unknown, seem to be always 1
"Byte 11"*256+"Byte 10"/10 (long int): Nominal Temperature Burner