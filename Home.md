The Elecrow ESPduino combines a Arduino UNO with a serial WiFi and can be apply on lots of project of IOT, such as Smart Home, Smart robot, Security system. The same size with more powerful function, this two in one board will give you surprise!
Same as the Arduino UNO, the ESPduino also has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator, a USB connection, a power jack, an ICSP header, a reset button, and of course a Mini USB cable, simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.

![1](https://www.elecrow.com/wiki/images/thumb/f/f9/ESPduino.JPG/600px-ESPduino.JPG)

Features:
Connection Mode:U(UART)
One high speed serial port
Working voltage:5v
802.11 b/g/n protocol
Wi-Fi Direct (P2P), soft-AP
Integrated TCP/IP protocol stack
Integrated TR switch, balun, LNA, power amplifier and matching network
Integrated PLL, regulators, and power management units
+19.5dBm output power in 802.11b mode

Interface Function:

![2](https://www.elecrow.com/wiki/images/b/b9/ESPduino_interface1.jpg)

AT Commands:
Format
Baud rate at 115200
x is the commands

![3](https://www.elecrow.com/wiki/images/thumb/5/5f/ESP8266_AT_Test.png/800px-ESP8266_AT_Test.png)

Usage：
Change the baud rate
The default baud rate of ESP8266-12E was 115200 bps, if communication with UNO software serial, it may make some mistake, we need to change it low than 19200bps.
1.upload a blink code to the ESPduino, as below:

![4](https://www.elecrow.com/wiki/images/b/bd/ESPduino1.jpg)

2.we use the hardware serial[FT232] sent the AT Command to ESP8266.Connect ESP_RX TO TX and ESP_TX TO RX. Show as below:

![5](https://www.elecrow.com/wiki/images/thumb/2/20/ESPduino2.jpg/500px-ESPduino2.jpg)

3.Open a Serial debug tool, i use the SSCOM3.2. As below:

![6](https://www.elecrow.com/wiki/images/thumb/4/42/ESPduino31.jpg/500px-ESPduino31.jpg)

4.Change the baud of the SSCOM3.2, and sent a AT to the ESP8266, test it whether change the baud rate succeed.

![7](https://www.elecrow.com/wiki/images/thumb/8/86/ESPduino41.jpg/500px-ESPduino41.jpg)

Use the ESPduino as a Webserver
1.Hardware Connection.
Connected the ESP8266 to the software serial( D7 and D8) by the jumper cap.As below:
By the way, before you do that,you need to change the ESP8266 baud rate to 9600.

![8](https://www.elecrow.com/wiki/images/thumb/a/aa/ESPduino5.jpg/500px-ESPduino5.jpg)

2.Connect the board to PC using USB cable.
3:Download the code: Webserver_for_ESP8266 or copy it to you new skecth.
#include <SoftwareSerial.h>
 
#define DEBUG true
 
SoftwareSerial esp8266(7,8); // make RX Arduino line is pin 7, make TX Arduino line is pin 8.
                             // This means that you need to connect the TX line from the esp to the Arduino's pin 7
                             // and the RX line from the esp to the Arduino's pin 8
void setup()
{
  Serial.begin(9600);
  esp8266.begin(9600); // your esp's baud rate might be different
  sendData("AT+RST\r\n",2000,DEBUG); // reset module
  sendData("AT+CWMODE=2\r\n",1000,DEBUG); // configure as access point
  sendData("AT+CIFSR\r\n",1000,DEBUG); // get ip address
  sendData("AT+CIPMUX=1\r\n",1000,DEBUG); // configure for multiple connections
  sendData("AT+CIPSERVER=1,80\r\n",1000,DEBUG); // turn on server on port 80
}
 
void loop()
{
  if(esp8266.available()) // check if the esp is sending a message 
  {
    /*
    while(esp8266.available())
    {
      // The esp has data so display its output to the serial window 
      char c = esp8266.read(); // read the next character.
      Serial.write(c);
    } */
    
    if(esp8266.find("+IPD,"))
    {
     delay(1000);
 
     int connectionId = esp8266.read()-48; // subtract 48 because the read() function returns 
                                           // the ASCII decimal value and 0 (the first decimal number) starts at 48
     
     String webpage = "<h1>Hello World!</h1>";
     String cipSend = "AT+CIPSEND=";
     cipSend += connectionId;
     cipSend += ",";
     cipSend +=webpage.length();
     cipSend +="\r\n";
     
     sendData(cipSend,1000,DEBUG);
     sendData(webpage,1000,DEBUG);
 
     String closeCommand = "AT+CIPCLOSE="; 
     closeCommand+=5; // append connection id
     closeCommand+="\r\n";    
     sendData(closeCommand,3000,DEBUG);
    }
  }
}
 
 
String sendData(String command, const int timeout, boolean debug)
{
    String response = "";
    
    esp8266.print(command); // send the read character to the esp8266
    
    long int time = millis();
    
    while( (time+timeout) > millis())
    {
      while(esp8266.available())
      {      
        // The esp has data so display its output to the serial window 
        char c = esp8266.read(); // read the next character.
        response+=c;
      }  
    }
    
    if(debug)
    {
      Serial.print(response);
    }    
    return response;
}

4.Upload the code and Open the serial monitor.You can see some configuration information.

![9](https://www.elecrow.com/wiki/images/thumb/9/93/ESPduinoconfiguration.jpg/400px-ESPduinoconfiguration.jpg)

5.PC connect to the wifi of ESP8266.

![10](https://www.elecrow.com/wiki/images/9/96/Esp8266connect.jpg)

6.Then you can visit the Webserver of the ESP8266.

![11](https://www.elecrow.com/wiki/images/thumb/d/d6/ESP8266result1.jpg/600px-ESP8266result1.jpg)











