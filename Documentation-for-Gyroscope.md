# Communication Format

**We use I2C**

## Outputs

Output for X, Low: 0x28
Output for X, High: 0x29

Output for Y, Low: 0x2A
Output for Y, High: 0x2B

Output for Z, Low: 0x2C
Output for Z, High: 0x2D



## Control Registers  
  
**Page 41 and onward**

Control Register 1: 0x20, Default: 0x07, Changed to: 0x0F           
       _Enables axis and powered mode. Also Output data rate and Bandwidth selection._


Control Register 2: 0x21, Default: 0x00, Changed to: -       
       _High-pass filter settings_

Control Register 3: 0x22, Default: 0x00, Changed to: 0x88                    
       _Interrupts_

Control Register 4: 0x23, Default: 0x00, Changed to: -                       
       _Block data updates, endian data selection, self-test and SPI serial interface mode selection_

Control Register 5: 0x24, Default: 0x00, Changed to: -                               
       _Memory content reboot, FIFO and high-pass filter enabling_




For further reference see the Terms page
If you want to know more, go look at this page: https://cdn.sparkfun.com/assets/f/6/1/f/0/LSM9DS0.pdf     
           Alternatively: https://github.com/TrinityTrihawks/2016/blob/master/LSM9DS0.pdf







