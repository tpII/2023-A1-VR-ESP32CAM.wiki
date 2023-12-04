Welcome to the 2023-A1-VR-ESP32CAM wiki!
## Semana 1 (11 - 17 de septiembre)
### Impresión de la torreta y configuración inicial
Se realizo la impresion de la torreta en una impresora 3d ([Link](https://www.thingiverse.com/thing:2038433)). Se monto la estructura incorporando los servomotores y se definio el angulo de rotacion de los mismos. El servomotor vertical tiene una limitacion de rotacion de 0 a 130 grados.

Se investigó el funcionamiento de MQTT y qué alternativas brinda el mercado, entre ellas, se eligió Mosquitto como broker MQTT. 
Se investigó la posibilidad de usar la herramienta Node-RED y la librería "paho.mqtt" de Python 3.

## Semana 2 (18 - 24 de septiembre) 
### Placa ESP para giroscopio
Se investigó cómo programar el ESP-WROOM-32 (placa ESP32S).
En [este link](https://www.taloselectronics.com/blogs/tutoriales/programar-esp32-con-ide-arduino) se encontró toda le información. A su vez, probando se llegó a la conclusión de que, una vez realizados todos los pasos del tutorial, la placa a seleccionar en el Arduino IDE es la ESP32-WROOM-DA Module.

### Streaming
Se realizaron las primeras pruebas de transmision del streaming de video utilizando el protocolo TCP con el web server en el ESP32 conectado en modo Access Point. Los host se conectan a la red local de la placa para poder interactuar con la GUI

Se levantó un AP en el servidor central (la notebook). Se creó una máquina virtual Debian 12 donde se levantó el servidor Mosquitto, se lo configuró para funcionar on-boot. En esta VM correran los demás servicios necesarios.
Se investigó el funcionamiento de la liberería <PubSubClient.h> de Arduino para la comunicación MQTT desde la ESP32 al servidor central.

## Semana 3 (25 de septiembre - 6 de octubre)
### Streaming
En cuanto a la transmision del streaming de video, esta vez se concetó el ESP32 a una WiFi externa. Se observa que hay una mayor latencia en el streaming de video con diversos cortes. En pruebas futuras se modificará el protocolo utilizado a UDP y se migrará el webserver a la PC principal.
Se comenzo a trabajar en la funcionalidad de cambiar la resolucion de la transmision y el frame size desde la GUI.

### Servidor MQTT y movimiento del auto
Se desarrolló un programa "publicador" de python para leer teclas del teclado de una computadora personal y publicarlas en un tópico del servidor MQTT de mosquito. Se utilizó la liberería "paho.mqtt"
Se desarrolló un programa "suscriptor" de python para suscuribirse a un tópico del servidor mosquitto y recibir las teclas publicadas por el publicador. Se utilizó la librería "paho.mqtt".
Se desarrolló un programa para la ESP32-CAM que controlará el movimiento del auto que establece la conexión MQTT con el servidor y se suscribe a un tópico.

### Pruebas MPU3050, servo y ESP
Se descargaron las librerías para leer los daatos del MPU y se intentó mover el servo en base a la rotación de uno de los ejes (en particular el x).
Despues de varas pruebas se observó que es necesario truncar el dato obtenido a dos decimales, para, al munltiplicarlo por 90, obtener un numero entero para pasarle al servo.
A su vez observamos algunos errores de medición que pueden tener que ver con la calibración del sensor.
Queda investigar [este link](https://naylampmechatronics.com/blog/45_tutorial-mpu6050-acelerometro-y-giroscopio.html) para ver si se puede calibrar mejor, de todas formas está funcionando considerablemente bien, como se puede ver [acá](https://photos.app.goo.gl/8CTHHcGTQqu7rZzK9)

## Semana 4 (7 - 13 de octubre)
### Ajustando el MPU6050
Hicimos pruebas con la calibración del MPU6050 para lograr que las mediciones fueran más precisas. Finalmente nos decantamos por tomar varias muestras mientras el módulo se encuentra en reposo y sacar el promedio de éstas, para así tener un valor de offset a tener en cuenta cada vez que se medía un ángulo.

## Semana 5 (20 - 27 de octubre)
### Métodos de medición de los ángulos
En esta etapa del proyecto, nos enfocamos en perfeccionar los métodos para medir los ángulos de rotación. Exploramos dos técnicas principales:

Medición Basada en el Giroscopio: Esta técnica utiliza directamente los datos del giroscopio del MPU6050 para calcular los ángulos de rotación. Aunque proporciona respuestas rápidas y directas, notamos que es susceptible a errores acumulativos, especialmente en sesiones prolongadas.

Medición Combinada con Acelerómetro: Para mejorar la precisión, integramos los datos del acelerómetro en nuestras mediciones. Esta combinación ayuda a corregir los errores acumulativos del giroscopio y proporciona una lectura más estable de los ángulos de rotación.

## Semana 6 (1 - 7 noviembre)
### Limitaciones en la Medición de Movimiento de Yaw con MPU6050
Durante nuestras pruebas con el MPU6050, descubrimos una limitación importante: el dispositivo no es capaz de medir de manera efectiva los movimientos de yaw. A diferencia de los movimientos de pitch y roll, el yaw se refiere a la rotación alrededor del eje vertical, y esta orientación no altera significativamente la influencia de la gravedad, que es un factor crucial para las mediciones del acelerómetro. Por lo tanto, el MPU6050, al depender principalmente de la gravedad para determinar la orientación, no puede detectar cambios en el yaw con la misma precisión que los otros dos ejes.

Por esto, terminamos decantándonos por medir las rotaciones de pitch con el método combinado con el acelerómetro y el de yaw con el de giroscopio.
En el código ```MQTT_pub_MPU``` se pueden ver dos funciones que corresponden a cada una:

Opción 1: ```MPU_get_rotation();```

Opción 2: ```MPU_get_yaw();```

## Semana 7 (21 - 28 noviembre)
###Comunicación entre el MCU del MPU y el Controlador de la Torreta
Para la comunicación entre el microcontrolador (ESP32s) del MPU6050 y el controlador de la torreta, establecimos un protocolo MQTT, que publica los datos en un tópico desterminado, al cual la esp que controla los servos se suscribe para replicar estos datos en el movmimento.

En la versión final, agregamos una sentencia para que los datos solo se manden si la medición cambió bastante con respecto a la anterior, así nos evitamos sobrecargar la red con mensajes innecesarios.

### Recepción de los datos del MPU para mover el servo
Se programó una de las dos ESP32CAM que capturan la imagen para que también se suscriba al tópico por el cual se mandan los datos del MPU, de manera tal que cada vez que se recibe un dato se mande a los servos de la torreta directamente (GPIO 13 y 15).