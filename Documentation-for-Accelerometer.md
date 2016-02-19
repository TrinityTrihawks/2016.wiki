## Outputs
**Notice:** These may not be the accelerometer outputs as these are labelled differently than the other accelerometer registers.       


Output for X axis, Low: 28
Output for X axis, High: 29

Output for Y axis, Low: 2A
Output for Y axis, High: 2B

Output for Z axis, Low: 2C
Output for Z axis, High: 2D

## Control Registers

**Page 55 and onward**

Control Register 0: 1F, Default: 00, Changed to: --    
_FIFO and High pass filtering enabling_                               

Control Register 1: 20, Default: 07, Changed to: 57   
_Data rate selection and axis enabling_                       

Control Register 2: 21, Default: 00, Changed to: --                          
 _Bandwidth, self test and SPI mode selection_                  

Control Register 3: 22, Default: 00, Changed to: 04^    
_Interrupts_                                
 
Control Register 4: 23, Default: 00, Changed to: 04^    
_More interrupts_                                                             

Control Register 5: 24, Default: 18, Changed to: 14   
_Temperature and Magnetometer selection/enabling_                       

Control Register 6: 25, Default: 20, Changed to: 00           
_Magnetic scale selection_                     

Control Register 7: 26, Default: 01, Changed to: 00^^          
_More Magnetometer stuff_                                              
                                                               
                                                                         
^Was changed back to 00, possibly fixed problem. Do not use 04.                                                          
^**IMPORTANT** Disables continuous mode                                


If you want to know more, look at this link: https://cdn.sparkfun.com/assets/f/6/1/f/0/LSM9DS0.pdf
          