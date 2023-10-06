Welcome to the 2023-A1-VR-ESP32CAM wiki!
## Semana 1 (11 - 17 de septiembre)
Se realizo la impresion de la torreta en una impresora 3d ([Link](https://www.thingiverse.com/thing:2038433)). Se monto la estructura incorporando los servomotores y se definio el angulo de rotacion de los mismos. El servomotor vertical tiene una limitacion de rotacion de 0 a 130 grados.

Se investigó el funcionamiento de MQTT y qué alternativas brinda el mercado, entre ellas, se eligió Mosquitto como broker MQTT. 
Se investigó la posibilidad de usar la herramienta Node-RED y la librería "paho.mqtt" de Python 3.

## Semana 2 (18 - 24 de septiembre) 
Se investigó cómo programar el ESP-WROOM-32 (placa ESP32S).
En [este link](https://www.taloselectronics.com/blogs/tutoriales/programar-esp32-con-ide-arduino) se encontró toda le información. A su vez, probando se llegó a la conclusión de que, una vez realizados todos los pasos del tutorial, la placa a seleccionar en el Arduino IDE es la ESP32-WROOM-DA Module.

Se realizaron las primeras pruebas de transmision del streaming de video utilizando el protocolo TCP con el web server en el ESP32 conectado en modo Access Point. Los host se conectan a la red local de la placa para poder interactuar con la GUI

Se levantó un AP en el servidor central (la notebook). Se creó una máquina virtual Debian 12 donde se levantó el servidor Mosquitto, se lo configuró para funcionar on-boot. En esta VM correran los demás servicios necesarios.
Se investigó el funcionamiento de la liberería <PubSubClient.h> de Arduino para la comunicación MQTT desde la ESP32 al servidor central.

## Semana 3 (25 de septiembre - 6 de octubre)
En cuanto a la transmision del streaming de video, esta vez se concetó el ESP32 a una WiFi externa. Se observa que hay una mayor latencia en el streaming de video con diversos cortes. En pruebas futuras se modificará el protocolo utilizado a UDP y se migrará el webserver a la PC principal.
Se comenzo a trabajar en la funcionalidad de cambiar la resolucion de la transmision y el frame size desde la GUI.

Se desarrolló un programa "publicador" de python para leer teclas del teclado de una computadora personal y publicarlas en un tópico del servidor MQTT de mosquito. Se utilizó la liberería "paho.mqtt"
Se desarrolló un programa "suscriptor" de python para suscuribirse a un tópico del servidor mosquitto y recibir las teclas publicadas por el publicador. Se utilizó la librería "paho.mqtt".
Se desarrolló un programa para la ESP32-CAM que controlará el movimiento del auto que establece la conexión MQTT con el servidor y se suscribe a un tópico.
