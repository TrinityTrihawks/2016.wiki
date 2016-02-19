# Communication Format

**We use I2C**

## Outputs

Output for X, Low: 28
Output for X, High: 29

Output for Y, Low: 2A
Output for Y, High: 2B

Output for Z, Low: 2C
Output for Z, High: 2D



## Control Registers  
  
**Page 41 and onward**

Control Register 1: 20, Default: 07, Changed to: 0F           
       _Enables axis and powered mode. Also Output data rate and Bandwidth selection._


Control Register 2: 21, Default: 00, Changed to: -       
       _High-pass filter settings_

Control Register 3: 22, Default: 00, Changed to: 88                    
       _Interrupts_

Control Register 4: 23, Default: 00, Changed to: -                       
       _Block data updates, endian data selection, self-test and SPI serial interface mode selection_

Control Register 5: 24, Default: 00, Changed to: -                               
       _Memory content reboot, FIFO and high-pass filter enabling_





If you want to know more, go look at this page: https://cdn.sparkfun.com/assets/f/6/1/f/0/LSM9DS0.pdf     
           Alternatively: https://github.com/TrinityTrihawks/2016/blob/master/LSM9DS0.pdf






