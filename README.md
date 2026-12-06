# Nodered-Domusa
Domusa read out on Node red + settings settings in node red to get the max out off the heat pump

for this project i use : 

https://www.waveshare.com/rs485-to-eth.htm 

https://www.victronenergy.com/communication-centres/cerbo-gx

The waveshare RS485 to ethernet is to get an Modbus TCP connection between the Domusa heat pump and Nodered.
Node red is running on the Cerbo-Gx from victron to get it on the same device as running the home battery.

Hardware connection:
<img width="3072" height="4080" alt="IMG_20261206_190512085" src="https://github.com/user-attachments/assets/07f904c4-5063-4795-aa0f-9c93fbccdd33" />
use the RS485connection where also the screen is connected to and wire it parralel on to the screen. see photo for more info

for the network connection: it needs to be connected to the same local network as the device you going to use with Node-Red on it and in the same ip range.

for the software setup on the Waveshare you need to set the parameters correct:
on the page "Serial Port" 
Baud Rate         :    9600
Data Size         :    8
Parity            :    None
Stop Bits         :    1
Local Port Number :    Set this the same as your nodered device for me this is "5002"
Remote Port Number:    Set this the same as your nodered device for me this is "5002"
Work Mode         :    TCP Client
Remote Server Addr:    This is the Ip adress from the device where Node-Red is on. 
Reset             :    0
Link              :    1
Index             :    0
Similar RFC2217   :    1

after you have set this Save it. 
this is how my Waveshare looks like :
<img width="904" height="718" alt="image" src="https://github.com/user-attachments/assets/f98a8d29-c68a-492e-9839-90d3c32afa77" />

For the software setup on the Cerbo Gx:
first step make shure to follow the steps on : https://www.victronenergy.com/live/venus-os:large
when you have Node-Red running on the device you can Import the "flows(9).json" https://github.com/PatrickBrink1993/Nodered-Domusa/blob/main/flows%20(9).json 

if you done this you get to see this on the screen: <img width="762" height="235" alt="image" src="https://github.com/user-attachments/assets/dffa304e-4ef3-4bba-8b33-d16a86d49803" />

Open TCP:5002 by dubbelclick 
Change Port number to the number you have set on the Waveshare device (a note on this is that Victron doesn't allow to use port 502). Click on save to save the settings.
If you Deploy the Flow you will be able to see al the values from Domusa in the Context screen on "flow"

See screenshot:
<img width="234" height="831" alt="image" src="https://github.com/user-attachments/assets/7794cfed-6246-408d-9e23-285df7601498" />

To use values in the Nodered you can use The Change function that is called: "0Outdoor-Temp-Scale" See the Domusa List of values in the files to see what number is which value.

Dubbelclick on the "0Outdoor-Temp-Scale". change : payload.registers.reg0.scaled to the number you like to use for instance number 3 (Solar-Temp) than this is going to be: payload.registers.reg3.scaled. change the name how you like to see it and click on save deploy and you can use the output from the change function for the function.









