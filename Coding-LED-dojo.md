# Coding LED dojo

## Prepare IDE

1. Unzip and install drivers for UART programmer. Use `CDM212364_Setup.zip` for it.
1. Go to https://www.arduino.cc/en/software. Download and install Arduino IDE.
1. Open Preferences and add repo with ESP8266 libs.

![add_esp](https://user-images.githubusercontent.com/12181700/153606612-02623af5-f52a-4b37-bcf0-588d9cf89823.png)

`http://arduino.esp8266.com/stable/package_esp8266com_index.json`
1. Open board selection menu, find Generic ESP8266 board and set it up.
![board_setup](https://user-images.githubusercontent.com/12181700/153606643-d669c6e9-05ca-433a-8266-ffe22fc30126.png)
1. In examples you could find a lot of different samples, that could be applied to your project!
![examples](https://user-images.githubusercontent.com/12181700/153606657-0904652b-222d-4c88-b8ce-a56d98bbd3ca.png)

## How to flash board

1. Write some fab code and ensure that it can be built. 
![verify_button](https://user-images.githubusercontent.com/12181700/153606663-99f50864-6efa-466f-aae6-f84f6626e2f5.png)
1. If your code is brilliant, connect a board **holding the flash button** to a PC.
1. Then press Upload button.
![upload_button](https://user-images.githubusercontent.com/12181700/153606675-5e52e487-de25-4923-bde5-bb556428e301.png)
1. In case of success you'll see progress of builf and then progress of uploading your code to the ESP8266 in console.

## How to connect LED to the board

Read super article about LED strips - https://alexgyver.ru/ws2812_guide/

Pay attention, that we will use different power block, so we'll need to use special modules to decrease voltage!