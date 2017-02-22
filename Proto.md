# Flashing Protocol

Message format:

```
+----------+-----+---------+-------+----- ... ---+
| Report ID| CMD | DataLen | CRC16 | Data ...    |
+----------+-----+---------+-------+----- ... ---+

```

Where:

* Report ID: USB standar report ID for feature report, for now we use 0x1 (Generic Desktop Command)
* CMD: Command ID [see table](CmdTable)
* DataLen: Dimension in byte of data section
* CRC: Computed CRC on all message packet length
* Data: Payload

All message have same format, when the host send message and when the slave replay.