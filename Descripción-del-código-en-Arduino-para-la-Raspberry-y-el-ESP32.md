El código en su totalidad viene documentado, por lo que en este espacio explicaremos muy generalmente la función de dicho c´doigo.

En este código lo que se hace es obtener los datos desde el código en Simulink, y mandarlos a Thingspeak.
De igual manera en el código con el ESP32 se obtienen los audios del micrófono y se modifican, agregándoles un filtro y obteniendo los decibeles A los cuales de igual forma se publican en Thingspeak.
Por último todos esos valores que se suben a Thingspeak también se imprimen en el puerto serial de la plataforma de arduino como se observa a continuación:
![think4](https://user-images.githubusercontent.com/99983026/205354660-716b0fbe-2cd9-4cb8-89ea-e9521bf2694d.jpg)
