




**LIST OF COMPONENTS**
|Sl.no|Components|Quantity|Image|
|------|----------|--------|-------|
|1.|Arduino Mega 2560|1|![WhatsApp Image 2023-06-30 at 13 35 55](https://github.com/E-Div-Evensem2023/e03repo/assets/131449995/4078c0c7-bbd7-4ad0-995f-29cbf08c8ceb)|
|2.|Stainless steel smooth Rods|3|![WhatsApp Image 2023-06-30 at 13 42 18](https://github.com/E-Div-Evensem2023/e03repo/assets/131449995/21456839-ab84-4ae6-b8f2-16a22bde02f0)|
|3.|Servo Motor|1|![WhatsApp Image 2023-06-30 at 13 46 32](https://github.com/E-Div-Evensem2023/e03repo/assets/131449995/750674d7-1214-4588-a770-1c7955d5e769)|
|4.|Dc Motors|2|![WhatsApp Image 2023-06-30 at 13 49 51](https://github.com/E-Div-Evensem2023/e03repo/assets/131449995/826deb62-e5f5-443c-af57-3f2fe7c32cef)|





## **Motor and adapter selection**

### **Motor selection**
1.
MASS OF PEN HOLDER 
Density = 1.188 g/cm^3
  Volume = 89.067 cm^3

  Mass = Density * Volume
       = 1.188 g/cm^3 * 89.067 cm^3
       = 105.811 g

2.
MASS OF STEEL RODS
Density:
Mass:
Volume:
3.MASS OF ACRYLIC SHEET
Density:
Mass:
Volume:
4.
Density:
Mass:
Volume:








POWER CALCULATIONS
For DC motor:12v
For arduino:5v
For Servo motor:5v
For 12V adapter :current of DC motor is 300mA

Number of DC motor: 2

Total current is 300mA*2=600mA=0.6A

For 5V adapter: current of Servo motor is 100mA

Number of Servo motor: 1
Total current is 100mA*1=100mA=0.1A

For 5v adapter : Arduino = 200mA
Power=voltage * current

For 5v: 5v*0.2=1W

For 5v: 5v*0.1=0.5W

For 12v: 12v * 0.3=3.6W

So for DC motor we decided to use 12v 5A adapter, For Servo motor we decided to use 5V 1A adapter and for Arduino we decided to use 5v 1A adapter.

Total current for the circuit=dc motor + servo + Arduino  = 0.6A + 0.1A + 0.2A = 0.9A
Total power= voltage X total current = 12 X 0.9 = 10.8 Watts



