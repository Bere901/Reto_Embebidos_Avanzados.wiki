Para poder usar este servicio se tuvo que crear una cuenta en Thingspeak para poder publicar en tiempo real, aunque cabe destacar que como se esta haciendo uso del servicio en su versión gratuita, solo se logra publicar cada 30 segundos.

Para poder sincronizar tanto los datos mandados de la Raspberry pi como el ESP32, tenemos de destacar estos 2 datos, la appikey y el channel donde se busca publicar.
![Think2](https://user-images.githubusercontent.com/99983026/205352079-c1b13dc4-6a7e-46bd-991d-7a894328ef83.jpg)
![Think1](https://user-images.githubusercontent.com/99983026/205352101-22db8600-a5d1-47e3-baf9-51962fd3c59c.jpg)

Para poder lograr publicar se hace uso del código general generado en arduino.

Por último a si se ve nuestra paltaforma de Thingspeak publicando los valores de la Raspberry y el ESP32.
![think3](https://user-images.githubusercontent.com/99983026/205352287-c640277d-46f9-4849-aa89-3b6e68a99fbf.jpg)

También enseñamos que el código logra recibir todos los valores que se envían desde la ESP32 y la Raspberry pi.

![think4](https://user-images.githubusercontent.com/99983026/205352439-e822a60c-6f56-4551-9f67-a016392e1dfe.jpg)
