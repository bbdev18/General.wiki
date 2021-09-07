

# Getting Started

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

# Write to SPIFFS file
- Use example code in Arduino for SPIFFS_Test
- First run test code as I think you need to format it first.
```

void loop(){
    
  readFile(SPIFFS, "/log.txt");
  randNumber = random(300);
  Serial.println(randNumber);
  delay(1000);
  buffer = itoa(randNumber, cstr, 10);
  strcat(buffer,"\n");
  appendFile(SPIFFS, "/log.txt", buffer);
  readFile(SPIFFS, "/log.txt"); 
  

}
```

# File Uploader Plugin

https://github.com/me-no-dev/arduino-esp32fs-plugin/releases/

# Analog Input
https://randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide/

https://microcontrollerslab.com/adc-esp32-measuring-voltage-example/

# Web Server
https://randomnerdtutorials.com/esp32-access-point-ap-web-server/

https://randomnerdtutorials.com/esp32-web-server-sent-events-sse/

https://techexplorations.com/blog/esp32/blog-esp32-how-to-retrieve-a-file-from-the-spiffs/

https://randomnerdtutorials.com/esp32-esp8266-input-data-html-form/

https://www.iotsharing.com/2019/07/copy-data-to-from-spiffs-without-mkspiffs.html

http://www.iotsharing.com/2017/05/how-to-turn-esp32-into-web-server.html

http://www.iotsharing.com/2018/01/esp32-multipart-upload-file-and-download-via-http.html