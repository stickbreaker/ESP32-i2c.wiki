```
Commands:
  ?,help  : Help, this Screen
  off     : Shutdown continuous display
  scan    : Run I2C Device Scan
  size    : Run I2C eeprom size Probe 0x50:0x57, 16bit addressing
  nr      : (polled) newRequestFrom() with Internal Wire Buffers
  stat    : control of background process to display I2C register values, help 'stat ?'
  big     : (polled) newRequestFrom() using provided buffer, disp content
  explode : (polled) execute 'big' continuously while BlockLen++ and addr--, minimal display
  dev     : (intr) Request Manufactures Device ID for all Devices on I2C bus
  tran    : (intr) issue beginTransmision(id),write(addr),transact(BlockLen)
  ints    : (intr) Display Interrupt Capture Buffer from esp32-hal-i2c.c
  speed   : Set i2c bus speed in Hz, default=100000
  cmd     : display current I2C Command[] buffer
  pins    : DigitalRead of SCL and SDA
  toggle ack stop "string" : manual Stimulate SCL,SDA via Diodes from 19,23
     "string" : will be send out as binary data, so, chr1 is High Addr chr2 is lowByte
         to facilitate address bytes standard \xnn escapes are processed
  clr 0xnn : clear Interrupts int_clr.val=nn
  fifo    : empty rx_fifo (status_reg.rx_fifo_cnt !=0, fifo_data.data)
  block   : set BlockLen(dec)
  id      : set I2C device address(hex)
  repeat  : set repeat(dec) 1..49(sec) 50>(milliseconds)
  addr    : set address pointer for read
```
