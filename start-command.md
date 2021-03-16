**Format:** `start`

Issue this command to raise the I2C _START_ condition. Each I2C session initiated by the I2C test terminal must start with a _START_ condition.

**Example:**

      > init 100
      > start
      > write-address 0xE0
      > write 10
      > stop