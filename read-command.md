**Format:** `read {FLAG}`

Read data byte available in the I2C bus. In this command, `{FLAG}` is an optional value to specify the _ACK_ (`ack`) or _NACK_ (`nack`) condition. If `{FLAG}` is not specified, the I2C terminal issue _NACK_ to the I2C slave device.

The `{FLAG}` parameter also accepts integer values as _ACK_ or _NACK_. For the _ACK_, specify `1` for the `{FLAG}` parameter, and use `0` for the _NACK_ condition.

**Example:**

      > init 100
      > start
      > write-address 0xA0
      > write 10
      > start
      > write-address 0xA1
      > read ack
      > read ack
      > read
      > stop
