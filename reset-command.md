**Format:** `reset`

This command resets both power and internal data buffers of the I2C test terminal.

**Example:**

      > init 100
      > start
      > write-address 0xE0
      > write 10
      > stop
      > reset
      > init 400
      > start
      > write-address 0xE0
      > write 50
      > stop      