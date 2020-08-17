## BGR to RGB  
`rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)`  
`rgb = bgr[:, :, ::-1]`

## The Reason
Value : 0x123456  
Value : 0xBBGGRR (24bit) &rarr; 0x00BBGGRR (Unsigned 32bit, for memory efficiency)  

1. Big endian : Write the MSB first  
&rarr; 0x123456  
&rarr; 0x00BBGGRR
2. Little endian : Write the LSB first  
&rarr; 0x563412  
&rarr; 0xRRGGBB00