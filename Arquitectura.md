## Arquitectura

MQL es un componente más de la Plataforma Mumuki.

Cuando un alumno está realizando un ejercicio, eventualmente lo envía para verificar la solución.
Ese código es recibido por Mumuki Laboratory mediante un Request HTTP. El Laboratory lo procesa y
lo reenvía al Runner correspondiente, agregando código o datos extras según hayan sido configurados para
ese ejercicio.

Mumuki cuanta con varios módulos de aprendizaje. Como en cada módulo se enseñan diferentes conceptos,
cada concepto está ligado a una o varias tecnologías. De esta forma Mumuki Laboratory sabe a qué Runner
enviar la información, según cual sea el ejercicio que se está intentando resolver.

El Runner recibe los datos y procesa la solución haciendo uso de Docker. Los Runners son implementaciones
concretas del conmponente Mumukit, el cual establece la lógica común sobre como los Runners deberían comportarse.

Cada Runner entonces procesa el código recibido y se lo envía a su Docker a la espera de un código de salida
o un set de resultados, según el ejercicio. El Runner procesa el resultado recibido de Docker y retorna
al Laboratory en el formato correspondiente para que el Laboratory pueda mostrarle al alumno la verificación
de su solución en un formato común.

En la imagen se puede visualizar el comportamiento descripto.

![Arquitectura MQL](https://raw.githubusercontent.com/leandrojdl/mumuki-sqlite-runner/master/doc/imgs/MQL-Arquitectura.png)
