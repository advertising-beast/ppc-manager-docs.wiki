Para poder presentar múltiples solicitudes a la vez y poder cumplir con los límites que establece la API, todas las solicitudes y ajustes hechos a través de la app son procesados por bloques y cargados en una cola en el sistema de registros. Los siguientes puntos explican en detalle cómo se solicitan esos cambios:

## Al exportar

* Los cambios hechos a través de la interface de usuario son inmediatamente creados como al menos un bloque de carga. Se crearan múltiples lotes si algún ajuste afecta diferentes modelos—por ejemplo, un cambio que afecte campañas de Sponsored Products y Sponsored Brands al mismo tiempo, o una carga de "keywords" and "product targets".
* Cada minuto se verifica la siguiente carga manual (upload). Si hay una en la cola, esta se traduce a un bloque de carga, es decir, se procesa.
* Cada minuto se verifica el próximo bloque de actualización. Si hay uno en la cola, el sistema enviará hasta 500 "records" en un solo bloque para ser procesado por Amazon, cumpliendo con las siguientes restricciones:
  * Sólo se envían 100 "records" a la vez si el bloque incluye ajustes específicos para Sponsored Brands o Sponsored Display.
  * Sólo se envían 10 "records" a la vez si el bloque incluye ajustes directamente a campañas Sponsored Brands.
* Si el próximo bloque tiene menos "records" sin procesar que los límites (500, 100 o 10 respectivamente) los récords se enviaran en el mismo bloque.

## Al importar
Diversos trabajos requieren constantes capturas/reportes, los cuales requieren data de parte de Amazon para seguidamente retirar y reflejar en la app:
Capturas (Snapshots)
Las capturas manejan parametros conocidos como “dimensiones”: Campaign name, state, budget, etc.
Capturas relacionadas con la marca son procesadas en cola para ser importadas a medianoche (cuentas que están ajustadas como advertising= true en la sección “account”)
Capturas relacionadas con ajustes de portafolios, SP, SB y SD son procesadas en cola a la 1 am, para todas las cuentas activas (advertising = true)
Las cuentas que tienen la opción “advertising= false” tendrán sus procesos actualizados semanalmente, para priorizar cuentas activas sobre las que estén posiblemente suspendidas.
Reportes (metricas)
Se le conoce como Reportes a los campos considerados “metricas” como:  impresiones, clicks, gasto, orders, etc) estos son importados regularmente para asegurar precision.
Reportes de SP, SB y SD son procesados en cola diariamente a las 7am, 1pm y 7pm. Nosotros solicitamos data para los ultimos 14 dias, asi como para los utlimos 30 y 60 dias. Amazon actualiza la data de las metricas constantemente, asi que nos aseguramos de obtener la data completa de los ultimos 60 dias antes de que deje de estar disponible por Amazon.
Las cuentas que tienen la opcion “advertising = false” son procesadas en la cola semanalmente, para priorizar cuentas activas (advertising =true)