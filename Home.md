## Problemas con los microservicios

principales problemas a los que nos enfrentamos en arquitecturas orientadas a microservicios son:

El número de instancias de servicios y su localización varia dinámicamente
La granularidad de las APIs ofrecidas por los microservicios suele ser diferente a la que los clientes realmente requieren
Cada cliente necesita datos diferentes
El rendimiento de la red varia en función de los tipos de clientes
La granularidad de los servicios puede variar en el tiempo, aspecto que debería ser totalmente trasparente para los clientes.


La implementación de un servicio en el lado servidor (API Gateway) responsable de la agregación de datos y enrutamiento de peticiones a los servicios que correspondan, podría ser una buena solución para intentar mitigar los problemas anteriormente descritos

![esquema API GATEWAY](http://www.robertocrespo.net/wp-content/uploads/2016/09/API-Gateway2.png)

## Funcionamiento ZUUL

### La infraestructura de solución técnica consta de:

![Funcionamiento de zuul en 5 pasos](http://www.robertocrespo.net/wp-content/uploads/2016/09/Arq-tecnica.png)

* Service Discovery (Netflix Eureka): Permite a los servicios registrarse en tiempo de ejecución, facilitando su localización a los consumidores
* Dynamic Routing y Load Balancer (Netflix Ribbon): Se comunicará con Eureka para obtener información de localización de los servicios. Como balanceador de carga, si Ribbon encontrará más de una instancia disponible, distribuirá las peticiones de la manera más óptima.
* Edge Service (Netflix Zuul): Actúa como un proxy inverso, proporcionando un punto de entrada a los servicios del sistema. Zuul utiliza Ribbon para localizar dichos servicios y conseguir enrutar una llamada externa a una instancia concreta de un microservicio el ejercicio. ¡Manos a la obra!

Tomado de: http://www.robertocrespo.net/kaizen/zuul-implementacion-de-un-api-gateway/