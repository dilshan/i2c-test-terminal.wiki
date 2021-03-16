**Format:** `stop`

Issue this command to raise the I2C _STOP_ condition. A Stop condition always denotes the END of a transmission.

**Example:**

      > init 100
      > start
      > write-address 0xE1
      > write 10
      > stop