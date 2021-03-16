**Format:** `write-address [VALUE]`

Write slave address into the I2C bus. In this command, `[VALUE]` is a combination of a 7-bit slave address with a read/write flag bit. The `[VALUE]` parameter accepts (base 10) integer or hexadecimal value. All hexadecimal values must begin with the `0x` prefix.

**Example:**

      > init 100
      > start
      > write-address 0xE0
      > write 10
      > stop