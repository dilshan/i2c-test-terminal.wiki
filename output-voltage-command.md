**Format:** `output-voltage [VOLTAGE]`

Issue this command to set the output voltage of the I2C test terminal. For this command, accepted values for `[VOLTAGE]` parameter are `3.3`, `3.3V` or `5`, `5.0`, `5V`, `5.0V`.

It is recommended to call this function and set the output voltage at the beginning of the I2C emulation. **This command is not advisable to use in the middle of the I2C session(s).**

**Example:**

      > output-voltage 3.3v
      > init 100
      > start
      > write-address 0xE1
      > write 10
      > stop
      