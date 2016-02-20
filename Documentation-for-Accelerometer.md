## Outputs
**Notice:** These may not be the accelerometer outputs as these are labelled differently than the other accelerometer registers.       


Output for X axis, Low: 0x28
Output for X axis, High: 0x29

Output for Y axis, Low: 0x2A
Output for Y axis, High: 0x2B

Output for Z axis, Low: 0x2C
Output for Z axis, High: 0x2D

## Control Registers

**Page 55 and onward**

Control Register 0: 0x1F, Default: 0x00, Changed to: --    
_FIFO and High pass filtering enabling_                               

Control Register 1: 0x20, Default: 0x07, Changed to: 0x57   
_Data rate selection and axis enabling_                       

Control Register 2: 0x21, Default: 0x00, Changed to: --                          
 _Bandwidth, self test and SPI mode selection_                  

Control Register 3: 0x22, Default: 0x00, Changed to: 0x04^    
_Interrupts_                                
 
Control Register 4: 0x23, Default: 0x00, Changed to: 0x04^    
_More interrupts_                                                             

Control Register 5: 0x24, Default: 0x18, Changed to: 0x14   
_Temperature and Magnetometer selection/enabling_                       

Control Register 6: 0x25, Default: 0x20, Changed to: 0x00           
_Magnetic scale selection_                     

Control Register 7: 0x26, Default: 0x01, Changed to: 0x00^^          
_More Magnetometer stuff_                                              
                                                               
                                                                         
^Was changed back to 00, possibly fixed problem. Do not use 04.                                                          
^**IMPORTANT** Disables continuous mode                                

For further reference see the Terms page
If you want to know more, look at this link: https://cdn.sparkfun.com/assets/f/6/1/f/0/LSM9DS0.pdf
