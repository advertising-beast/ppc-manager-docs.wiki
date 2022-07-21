Para poder presentar múltiples solicitudes a la vez y poder cumplir con los límites que establece la API, todas las solicitudes y ajustes hechos a través de la app son procesados por bloques y cargados en una cola en el sistema de registros. Los siguientes puntos explican en detalle cómo se solicitan esos cambios:

## Al exportar

* Los cambios hechos a través de la interface de usuario son inmediatamente creados como al menos un bloque de carga. Se crearan múltiples lotes si algún ajuste afecta diferentes modelos—por ejemplo, un cambio que afecte campañas de Sponsored Products y Sponsored Brands al mismo tiempo, o una carga de "keywords" and "product targets".
* Cada minuto se verifica la siguiente carga manual (upload). Si hay una en la cola, esta se traduce a un bloque de carga, es decir, se procesa.
* Cada minuto se verifica el próximo bloque de actualización. Si hay uno en la cola, el sistema enviará hasta 500 "records" en un solo bloque para ser procesado por Amazon, cumpliendo con las siguientes restricciones:
  * Sólo se envían 100 "records" a la vez si el bloque incluye ajustes específicos para Sponsored Brands o Sponsored Display.
  * Sólo se envían 10 "records" a la vez si el bloque incluye ajustes directamente a campañas Sponsored Brands.
* Si el próximo bloque tiene menos "records" sin procesar que los límites (500, 100 o 10 respectivamente) los récords se enviaran en el mismo bloque.

## Al importar

Diversos trabajos toman capturas/reportes regularmente, solicitando data de Amazon para luego importarla:

* Capturas/snapshots (dimensiones)
  * Las capturas manejan los parametros conocidos como "dimensiones": _Campaign name_, _state_, _budget_, etc.
  * Las capturas relacionadas con la marca (_brand_) son agregadas a la cola para ser importadas a medianoche* para las cuentas activas (advertising= true).
  * Las capturas relacionadas con ajustes de portafolios, SP, SB y SD son agregadas a la cola a la 1 am*, para las cuentas activas (advertising=true).
  * Las cuentas marcadas como "advertising=false" se agregan a la cola semanalmente, para prioritizar las cuentas activas sobre las inactivas.
* Reportes (métricas)
 * Los reportes se refieren a los campos considerados "metricas": _Impressions_, _clicks_, _spend_, etc.), importados regularmente para asegurar la mayor precisión posible.
 * Los reportes de SP, SB y SD son procesados en cola diariamente a la 1 am*, 7 am*, 1 pm* y 7 pm*. La app solicita data para los últimos 14 días, asi como para el día 30 y 60 más recientes. Amazon actualiza la data de las métricas constantemente, por tanto el día 60 es solicitado para reportar la data más actualizada antes de que deje de estar disponible en Amazon.
  * Las cuentas marcadas como "advertising=false" son agregadas a la cola semanalmente, para priorizar cuentas activas sobre las inactivas.

*Tiempos expresados en PST.

------

[← (es) 1.1. Consideraciones de la data](https://github.com/amzing-ppc/ppc-manager-docs/wiki/(es)-1.1.-Consideraciones-de-la-data)