## Precisión de la data

Toda la data que se reporta en la aplicación es obtenida directamente de la API de Amazon, con una precisión superior al 99% con respecto a la data reportada en la plataforma de anuncios de Amazon.  Solamente las métricas que no están disponibles en la API (como la Tasa de conversión (CR) o los costos de adquisición (CPA = Cost Per Acquisition) se calculan en la app.

La data se muestra únicamente a partir del momento en el que la app gana acceso a la cuenta. El máximo rango permitido para importar es de 60 días antes de establecer una conexión. Cualquier data previa a este periodo debe considerarse parcial.

## Rango de fechas

Las métricas en tiempo real no pueden ser reportadas, por lo tanto, la app no tiene disponible la visualización del mismo dia ("today"). Los rangos de fechas varían como consecuencia.

Por ejemplo, las visualizaciones de "last 7 days" (últimos 7 dias) y "last 30 days" (últimos 30 dias) son diferentes entre el app y la plataforma nativa de Amazon, debido a que Amazon cuenta el día de hoy, pero el app empieza a contar desde el día anterior. Esto aplica igualmente para la visualización de "this month" (este mes), que en la app siempre va a reflejar únicamente hasta el día anterior. Para comparar rangos de fechas, es recomendable hacer una selección manual.

## Periodo de conversión

Comprender la diferencia entre los modelos de atribución es esencial para tener claridad sobre las posibles discrepancias entre ordenes ("orders") y ventas ("sales") de la plataforma de anuncios de Amazon comparada con la app, debido al uso de períodos de conversion distintos.

La app usa el modelo de atribución de Vendor Central, que es de 14 días, mientras que Amazon divide los modelos de atribución para las cuentas de Seller Central en 7 días para las campañas de Sponsored Products y 14 días para Sponsored Brands y Sponsored Display. Esto significa que para Sponsored Products, se atribuye una venta por click con hasta 7 días de diferencia, y 14 días por cada venta por click para los otros dos tipos de campañas.

Hasta hace poco, la API solamente atribuía ventas a través de clicks (click-through), lo que significa que las ventas por visualizaciones (view-through sales) no serán reportadas en la app temporalmente. Esto se puede evidenciar en la diferencia entre las conversiones que reporta Amazon en las campañas SD (Sponsored Display) que tienen atribución por vista y por clicks ("views & clicks").

Toda la data de las campañas que usen el modelo de atribución de 14 días serán idénticas en ambas plataformas para el mismo rango de fechas (Sponsored Brands, por ejemplo). Aún puede que existan diferencias en otras métricas que reflejan tráfico (clicks, gasto, etc.) debido a potenciales invalidaciones de clicks, pero usualmente la diferencia es menor a 0.10%.

La siguiente tabla ilustra las diferencias entre múltiples plataformas y modelos de atribución para los distintos tipos de campañas:

  | Cónsola nativa para Seller Central | Cónsola nativa para Vendor central | Advertising Beast
-- | -- | -- | --
Sponsored products | 7 días | 14 días | 14 días
Sponsored brands | 14 días | 14 días | 14 días
Sponsored display | 14 días | 14 días | 14 días

Estos modelos de atribución no se pueden cambiar en ninguna plataforma por el momento.

## Data atribuida a ASINs

Las métricas para ASINs pueden atribuirse unicamente a anuncios de productos; no hay atribución (o anuncios de SKUs/ASINs) para Sponsored Brands, ya que este tipo de campaña esta asociado a una página de destino en lugar de ASINs/SKUs específicos. Por tanto, la data para campañas de Sponsored Brands no estará presente en ningúna de las vistas para ASIN o ads. Los totales, sin embargo, toman en cuenta todas las campañas (y data orgánica).

Es posible reportar ventas mayores en ads al comparar con ventas totales en un ASIN específico ("ad sales ratio" mayor a 100%); las ventas originadas en un ASIN pueden ser atribuídas inclusive si otro ASIN en la cuenta (NO CUENTAS COMPETIDORAS) fue objeto de conversión en lugar de el "ASIN original". Estas estadísticas pueden visualizarse en las métricas para mismo SKU y otro SKU ("same SKU"/"other SKU").

## Versiones de API

### Amazon Ads API

* Profiles/Portfolios v2.
* Sponsored products v3.
* Sponsored products reporting v3.
* Sponsored brands campaigns/adgroups/ads v4.
* Sponsored brands reporting v2.
* Sponsored brands targeting/negative v3.2.
* Sponsored display v3.
* Sponsored display reporting v2.
* Amazon attribution v3.

***

[← (es) 1.0. Introducción ](https://github.com/amzing-ppc/ppc-manager-docs/wiki/(es)-1.0.-Introducci%C3%B3n)

[(es) 1.2. Cola de procesamiento de datos →](https://github.com/amzing-ppc/ppc-manager-docs/wiki/(es)-1.2.-Cola-de-procesamiento-de-datos)