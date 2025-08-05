El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/**event**

- Body:
  
  ```json
  {
    "actionId": "TEST",
    "timestamp": "{{$timestamp}}",
    "lon": -3.45643,
    "lat": 40.23421,
    "eventTypeId": "2",
    "vehicleTypeId": 1,
    "speed": 56.4,
    "vehicleStateId": 1,
    "hdop": "0",
    "roadName": "N-451”",
    "pk": 27.08
  }
  ```

 **\* = Campo requerido**
  
  - actionId * (texto): identificador del evento, será único por cada vehículo/servicio que se esté prestando en situación de emergencia
  
  - timestamp * (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 15 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC

  - lon * (número decimal): longitud de las coordenadas de tipo WGS 84 en las que se encuentre el vehículo en ese momento
  
  - lat * (número decimal): latitud de las coordenadas de tipo WGS 84 en las que se encuentre el vehículo en ese momento

  - eventTypeId * (número entero): estado en que se encuentra el servicio en el envío de la señal. Valores admitidos: 2 = Evento activo (el vehículo se encuentra en servicio de emergencia, con luces y/o sirenas activadas), 3 = Evento finalizado (el vehículo finaliza el servicio de emergencia)

  - vehicleTypeId * (número entero): tipo de vehículo. Posibles valores: 1 = Vehículos en emergencia (luz azul: ambulancias y bomberos), 2 = Quitanieves

  - speed * (número decimal): velocidad del vehículo en ese momento

  - vehicleStateId * (número entero): Estado del vehículo, solo para quitanieves. Valores admitidos: 1 = Esparciendo sal, 2 = Pala bajada quitando nieve

  - hdop * (número entero): calidad del número de satélites a los que se encuentra conectado. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))

  - nameRoad * (texto): nombre de la carretera en la que se encuenta el vehículo en ese momento

  - pk * (número decimal): punto kilométrico en que se encuentra el vehículo en ese momento

#### Requisitos

Con objeto de mantener la calidad de los mensajes se aplicarán los siguientes requisitos al contenido de los mensajes:

* Se establece a continuación el orden, cantidad y frecuencia de los mensajes:
  1. Eventos de tipo **Activo**, se enviarán mensajes durante el servicio, un mensaje cada 15 segundos .
  1. Eventos de tipo **Finalizado**, un único mensaje.
* Se aceptaran eventos con una antigüedad máxima de 15 segundos con respecto a la hora UTC, y que no sea un dato a futuro. En caso de no cumplirse, se recibirá un: HTTP Status: **400 Bad Request** Error code: 13