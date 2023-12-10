# Semana del 28/8
* Elección del proyecto A5-OTTO-CoAP a cargo del docente Alan Castelli.
1) Construcción del robot OTTO, 1 nodeMCU, ultrasonido y 4 servos.
2) Armar una interfaz (web y celular) que pueda controlarlo como un control remoto.
3) Analizar el protocolo COAP y cuales son las diferencias con MQTT. (se entregara análisis
de informes pasados)
4) Realizar los test con la interfaz de PlatformIO y que genere un reporte tal que podamos
visualizarlo dentro de la interfaz.

# Semana del 7/9
* Se realizo la entrega del Plan de Proyecto, junto con su documentacion correspondiente.
# Semana del 18/9
* Obtuvimos los materiales necesarios para la realizacion del proyecto, es decir, la entrega de los componentes de Otto

![image](https://github.com/tpII/2023-A5-OTTO-COAP/assets/103940284/fa74618b-61d5-45fd-9a88-0c55a50378d5)


![image](https://github.com/tpII/2023-A5-OTTO-COAP/assets/103940284/21488619-69ce-4019-ba0b-5ecf284d1461)
# Semana del 25/9
* Desarmado del OTTO para realizar prubas del funcionamiento de los materiales a traves de test de movimiento utilizando PlattformIO
* Detección de posibles fallas en sensor de ultrasonido HC-SR04, se pacto una reunion con la catedra para verificar la integridad de dicho dispositivo.
# Semana del 2/10
* Investigación respecto a la implementación de MQTT y CoAP en el NodeMCU
* Se realizó la entrega del primer informe de avance. 
* En conjunto con la catedra se determino que el sensor de ultrasonido HC-SR04 se quemo y se resolvio cambiarlo por otro
# Semana del 9/10
* Comienzo de desarrollo de la interfaz web en AngularJS
# Semana del 16/10
* Recepcion del sensor HC-SR04 y prueba del mismo
* Se comenzo la implentación para la comunicación mqtt 
# Semana 30/10
* Finalazación de la logica para la comunicacion CoAP en NodeMCU utilizando la libreria CoAP-Simple del autor hirotakaster
* Finalización de la logica para MQTT en NodeMCU
* Se finaliza el desarrollo final de la aplicacion web escrita en angular
# Semana 6/11
* Se realiza la configuracion del broker de MQTT y el servidor CoAP. La configuracion de MQTT se realiza a traves del server Mosquitto y para el caso de CoAP se lo configura en Node.Js
* Se prueba el funcionamiento de ambos protocolos presentado dificultades a la hora de ejecutarlos. Se analiza los errores presentados.
Para el caso de MQTT, el error por consola es el siguiente mqtt.js:4736 WebSocket connection to 'ws://192.168.0.160:1883/mqtt' failed: Error during WebSocket handshake: net::ERR_CONNECTION_RESET
![image](https://github.com/tpII/2023-A5-OTTO-COAP/assets/103940284/4178eb70-5538-4135-a6f7-f4f92e73b152)

Para el caso de CoAP presenta el siguiente error: coap.service.ts:25  POST http://192.168.0.160:5683/message net::ERR_CONNECTION_REFUSED

![image](https://github.com/tpII/2023-A5-OTTO-COAP/assets/103940284/ca572b06-4a81-4230-809d-7df1913eef98)
 
Se llega a la conclución de que ambos servicios no se encuentran configurados correctamente, se procede a la busqueda de una solucion para dichos incovenientes. 
* Entraga del segundo informe de avance del proyecto
* Se replanteo el servidor CoAP a que se levante mediante Python.
# Semana 13/11
* Se relizo la prueba de la comunicación entre el broker MQTT en Mosquitto con el Robot Otto y recibe lo que se publican en el broker y ejecuta el movimiento. Queda solucionar la comunicación entre la app web y el broker, ya que no logra conectarse y enviar los movimientos
* Se realizo prueba de la comunicación entre el servidor CoAP con el robot Otto y el servidor no recibe la petición Get que genera el Otto. Se pudo determinar que la libreria CoAP Simple que se estaba utilizando para configurar el cliente CoAP en el NodeMCU no estaba realizando correctamente la conexión al servidor.
# Semana 20/11
* Se Soluciono el problema de comunicación del robot Otto con el servidor CoAP, esto se logro al usar la librería Thing.CoAP y se a realizado una pruebas de comunicación que resulto exitosa.
* Se soluciona el problema de comunicación entre la app web y el broker MQTT mosquitto: Se procedió a la creación de un servidor en JavaScript usando las librerías WebServices y http para que actué de intermediario entre la app web y el broker MQTT, ya que cuando se ejecuta la aplicación en un navegador, existen restricciones de seguridad del propio navegador, que pueden limitan las conexiones directas a servidores externos. A partir de lo anteriormente dicho, se verifico el correcto funcionamiento del mismo.
* Se investiga el funcionamiento de docker para implementarlo en el proyecto, facilitando el funcionamiento de los servidores.
# Semana del 26/11
* Como se implemento que el NodeMCU este realizando polling del recurso movimiento, lo que realizara continuamente peticiones GET al servidor y recibiendo recurso. Para que no continúe haciendo GET continuos se utilizo otra de las herramientas que brinda CoAP que es la utilización de la observación del recurso que permite que el cliente reciba el valor del recurso cada ves que se actualice en el servidor. Se tuvo un problema con el observe que se soluciono actualizando la librería CoAP a su versión más actual.
* Se realizo la prueba del proxy desarrollado en websocket para administrar la comunicación, tanto de MQTT como la de CoAP, entre el interfaz web y el nodeMCU, el resultado fue que se pudo establecer la comunicación correctamente entre interfaz y el nodeMCU.
* Se implemento correctamente la utilizacion de Docker. Se crean los archivos de Dockerfile, tanto en WebSocket y en el CoAP-server. Utilizando la herramienta de docker-compose, nos permite evitar tener que ejecutar por separado cada uno de los server y unificando en un solo comando. Para el caso de mosquitto mqtt, se descarga una imagen que se encuentra disponible en el repositorio de docker, en este caso, eclipse-mosquitto.
* Se realizaron los test unitarios en angular, con su correcto funcionamiento
* Se implemento el calculo del RTT entre la interfaz web y el NodeMCU, cuyo resultado se destaca en el informe.
* Se realizo el test unitario en PlatformIO, presentando fallas detalladas en el informe final
# Semana 4/12
* Se realiza la entrega del informe final
* Muestra final del proyecto.
 