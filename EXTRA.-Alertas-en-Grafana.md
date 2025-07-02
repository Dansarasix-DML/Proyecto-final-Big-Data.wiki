Aquí hablaremos un poco sobre las alertas de Grafana. Las alertas de Grafana nos sirven para notificar cuando un valor a superado un cierto límite y queremos que nos llegue un mensaje indicando que ha pasado, dónde está el error y que se refleje en el panel de nuestro dashboard. Eso se puede lograr con las alertas en Grafana.

### ¿Cómo creamos una alerta en Grafana?

Las alertas vienen funcionan con dos elementos:

* **Las reglas**: Sentencias que indican en una consulta con condiciones que en caso de cumplirse harán saltar la alerta.
* **Los puntos de contacto**: Son los medios por donde podemos enviar la alerta.

Los medios disponibles para enviar alertas de Grafana son los que vienen en esta imagen:

![extra4](https://github.com/iesgrancapitan-CEIABD-BDA/proyecto-final-bda-2024-25-Dansarasix-DML/blob/main/img/alertas.png)

En nuestro caso, hemos usado **Discord** para probar las alertas. Para ello, debemos crear un punto de contacto y seleccionar "Discord". Debemos introducir una URL de un Webhook creado en un servidor de Discord (solamente los administradores pueden hacerlo accediendo a "Integraciones" y la sección de los Webhooks).

![extra1](https://github.com/iesgrancapitan-CEIABD-BDA/proyecto-final-bda-2024-25-Dansarasix-DML/blob/main/img/Captura%20de%20pantalla%202025-06-13%20111649.png)

Con nuestro Webhook seleccionado, escogemos por defecto el título y el mensaje de Discord y ya estaría listo.

Lo siguiente sería definir una regla para que salte cuando en una consulta se cumpla una serie de condiciones.

Aquí he definido una de temperatura y otra de glucosa.

![extra2](https://github.com/iesgrancapitan-CEIABD-BDA/proyecto-final-bda-2024-25-Dansarasix-DML/blob/main/img/Captura%20de%20pantalla%202025-06-15%20184307.png)

Tras haber emparejado las alertas al punto de contacto, las alertas empiezan a llegar en el momento que las condiciones se cumplen.

![extra3](https://github.com/iesgrancapitan-CEIABD-BDA/proyecto-final-bda-2024-25-Dansarasix-DML/blob/main/img/Captura%20de%20pantalla%202025-06-15%20184248.png)

### Problemas encontrados

Durante la corta investigación realizada, se han encontrado los siguientes problemas:

* Mensajes customizados: Los mensajes personalizados no se mandan correctamente, solamente mandando el enlace a las listas de alertas. Lo cual es bastante raro incluso copiando el por defecto y cambiándolo a español.
* Falta de conocimiento con las reglas: A pesar de que se mandan las reglas, no entendemos del todo como funcionan las consultas de las reglas ya que no son las mismas que las de los dashboards. Por lo que, habría que mirar más en profundidad esta parte.
* Labels y anotaciones: El uso de los labes y las anotaciones no se entiende muy bien, ya que establecíamos un valor en un label pero pensabamos que era un valor de ejemplo para que Grafana supiera como es pero el resultado era que lo ponía en todos lados. Las anotaciones no se entienden demasiado más allá de lo simple, si quieres que se muestre el valor concreto ya se deben usar los labels de alguna forma pero no conseguimos entederlo muy bien.

En resumen, las alertas son muy útiles para mandar cuando ciertos valores se salen de la norma. Pero requiere un poco de investigación más profunda para llegar a sacar todo su potencial.

---

Para más información de las alertas dejamos aquí documentación oficial de Grafana:

* [Get started with Grafana Alerting](https://grafana.com/tutorials/alerting-get-started/)
* [Configure Discord for Alerting](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/configure-discord/?utm_source=chatgpt.com)