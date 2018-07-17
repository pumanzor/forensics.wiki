En este capitulo se analizara desde el punto de vista forense las diferencias entre trabajar y operar sobre la recuperacion de informacion entre un disco duro rigido HDD y un disco de estado solido SDD, para ello nos debemos plantear las siguiente hipotesis.


1.- Los datos no son persistentes o solo permanecen parcialmente después de la eliminación de ellos en la memoria flash en comparación con las unidades de disco duro tradicionales.(HDD)

2.- Aún no existe un método aceptable para la adquisición y recuperación de datos forenses en la memoria flash.

3.- Se espera que la funcionalidad TRIM en unidades SSD sea responsable de la pérdida de datos.

4.- Se espera que el tiempo de inactividad entre borrado y adquisición influya en el resultado de un proceso de recuperación.

5.- Se espera que el formateo de un medio influya en el resultado de un proceso de recuperación.


## Un poco de historia..

Primer disco duro magnético IBM Model 350: 1956 - 1200 RPM mismo principio de funcionamiento que los actuales, es decir un "platter" o disco con un film mangnetico y un brazo con un cabezal de lectura/escritura.

Los tamaños se estandarizaron en los años 80s, con el drive de 3.5 y el de 2.5 Pulgadas.

Actualmente los discos duros internos corren a 7,2K rpm y los discos para laptop se mueven a 5400 rpm conectados mediante un bus SATA (serial ATA).

Los discos duros actuales como por ejemplo los del tipo SSD no tienen partes móviles. Los chips de memoria flash almacenan los datos en lugar de los discos magnéticos, lo que brinda ventajas en la velocidad de datos, el consumo de energía y la resistencia a los golpes. 

Si bien las unidades de disco duro eran sensibles a los golpes debido a las partes mecánicas, los discos de estado sólido son más resistentes a los golpes y por lo tanto, son más adecuados para dispositivos portátiles. Debido a la falta de partes móviles, también se necesita menos energía para operar las SSD. Esta es una de las principales razones por las que las computadoras portátiles de hoy en día tienen SSD incorporadas en lugar de HDD. La duración de la batería es mucho más larga y los dispositivos más rápidos y resistentes a los golpes.

Los altos costos de producción ralentizaron la adopción de SSD, pero se prevé que los envíos mundiales de SSD aumentarán al menos un 600% entre 2012 y 2017, según lo manifestado por los investigadores de mercado. La Figura siguiente muestra que, para el año 2015, se prevé que el envío de discos SSD constituirá más de un tercio de los envíos mundiales de dispositivos de almacenamiento informático.


![ventas](https://github.com/pumanzor/forensics/blob/master/images/enviosssd.png)


## Arquitectura de unidades de disco duro y flash

Hay una gran diferencia en la arquitectura entre las dos tecnologías de memoria flash y discos duros. Mientras que los discos duros guardan datos en discos giratorios en forma de áreas magnetizadas, una memoria flash no consta de partes móviles, lo que implica múltiples ventajas en el consumo de energía, velocidad de lectura/escritura y robustez.

## Arquitectura de las unidades de disco duro o HDD

Las unidades de disco duro convencionales HDD almacenan datos en discos giratorios de aluminio o vidrio, cubiertos con un material magnético delgado. Estos discos giran mediante un motor que está montado en un eje a través de un orificio en el centro del disco y dependiendo de la aplicación, la velocidad varía entre 6.000 y 15.000 revoluciones por minuto. 

En las computadoras de escritorio, las velocidades de 7.200 rpm son estándar, mientras que en las aplicaciones de alto rendimiento, 10k o 15k rpm es más común. Diferentes proveedores utilizan diferentes cantidades de estos discos uno encima del otro para multiplicar el espacio de almacenamiento.

![hdd](https://github.com/pumanzor/forensics/blob/master/images/hdd.png)

Entre estos discos se mueve un brazo actuador o slider y en el slider va montado un cabezal de lectura/escritura, el brazo del slider acerca las cabezas a los bits magnetizados para que sobrevuelen la superficie giratoria. 

La superficie es muy lisa para proporcionar una lectura uniforme a las cabezas. El aire entre la cabeza y la superficie hará que la cabeza flote unos pocos nanómetros por encima de la superficie.

Este efecto solo existe cuando los discos están en movimiento; de lo contrario, la cabeza estará en contacto con el disco. Por lo tanto, para evitar que las cabezas toquen la superficie de los discos mientras están quietos, se han usado dos enfoques diferentes. Los discos anteriores usaban una llamada zona de aterrizaje, un pequeño anillo en el disco cerca del centro con una textura apropiada. El brazo arrastraría la cabeza hacia este anillo antes de que la unidad se apague y los discos dejen de moverse.

Las unidades actuales usan rampas para descargar los cabezales; el brazo se mueve sobre una rampa que levanta las cabezas y las lleva a una posición de estacionamiento. Solo después de que los discos comiencen a girar con cierta velocidad, las cabezas se moverán a los discos. A esta velocidad, como se dijo, la cabeza flota sobre el disco debido a sus propiedades aerodinámicas. El cabezal de escritura, comúnmente conocido como cabezal inductivo de película fina (cabezal TFI), consiste en una fina bobina de película que produce un campo magnético cuando la corriente pasa a través de la bobina. El elemento sobre el que se apoya la bobina, conocido como núcleo, tiene un pequeño espacio en la parte inferior.

![head](https://github.com/pumanzor/forensics/blob/master/images/headhdd.png)

![pmr](https://github.com/pumanzor/forensics/blob/master/images/pmr.png)


El cabezal de lectura funciona siguiendo el mismo principio pero invertido y también consiste en una bobina de película delgada enrollada alrededor de un núcleo que es más estrecho que el cabezal de escritura. La bobina utiliza el efecto magneto-resistivo que capta la polarización y envía una corriente, que luego puede traducirse en un 0 o en 1.

La unidad más pequeña de información registrada en medios magnéticos es de un bit. Estos bits están dispuestos en formas circulares en las pistas alrededor del disco. Un disco duro típico contiene de 70,000 a 100,000 pistas en cada superficie

Para escribir en una nueva pista, la cabeza de escritura se mueve por el brazo a la siguiente posición en el radio. 

Todos los datos están escritos en bloques de datos de 512 bytes que se graban secuencialmente a lo largo de la pista. Dado que un disco duro consta de múltiples discos grabables en ambas superficies y solo un brazo actuador, que consta de múltiples controles deslizantes y cabezales, se usa un cabezal por separado para cada superficie. Todas las cabezas tienen la misma posición en su superficie correspondiente; la pista más externa en cualquier superficie es la pista 0 y todas las pistas juntas se llaman cilindros 0 (cyl 0). 

El uso de direcciones de cilindro puede aumentar la velocidad de acceso de los fabricantes, ya que varios cabezales pueden leer simultáneamente. Cada pista se divide en sectores, también llamados servo sectores. Cada sector tiene típicamente 512 bytes de ancho y se dirige desde 1 para cada pista. Para identificar sectores y pistas, se escriben patrones magnéticos especiales en el disco durante la producción 

Sector

Cada sector consiste en un encabezado, datos y tráiler. Ahora, lo que sucede en realidad es que en el encabezado tiene información sobre el sector en sí, de modo que cuando lo lea el cabezal magnético, se puede realizar un control. Algo así como el firmware dice "Dame el sector 423", el cabezal magnético recibe las coordenadas CHS, las lee y comprueba si el encabezado del sector dice "Soy el sector 423". Si todo es correcto, entonces se ha logrado ir a buscar este sector. De lo contrario, esto desencadena un procedimiento de error.

![sector](https://github.com/pumanzor/forensics/blob/master/images/sektor-hdd2.jpg)

Ahora el trailer es algo muy importante. Realiza una autoverificación del sector. Se ejecuta cada vez que el sector ha sido leído o escrito. Si el chequeo no está bien, entonces responde que este sector está dañado o es ilegible, lo que significa que algo malo ha sucedido y los datos en este sector no se pueden verificar si son correctos o simplemente son elementos aleatorios de impulsos magnéticos.

Distancia entre sectores y cilindros

Como se puede deducir, debe haber espacio libre entre cilindros y espacio libre entre sectores. Es esencial, porque el cabezal magnético no es absolutamente perfecto en el posicionamiento y también el plato no es absolutamente perfecto en la retención de datos. 

O simplemente dicho, para evitar sobrescribir el siguiente sector, el disco duro debe dejar algo de espacio entre ellos para asegurarse de que todo esté bien.

Los espacios entre cilindros se denominan espacios intercelulares y el espacio entre sectores se denomina espacio intersectorial. 

Entonces, el espacio entre cilindros es algo muy esencial de entender. Si bien una cabeza no se posiciona tan bien sobre un cilindro, existe una pequeña posibilidad de que no escriba exactamente en el mismo lugar donde estaba el cilindro. Lo mismo ocurre con el borrado de datos, la re-escritura de datos y la restauración de datos. 

Digamos que se ha escrito algo en el cilindro 1, cabeza 1, formando la pista 1. Entonces luego se elimina. Una vez eliminado, se asegura de escribir algo sobre la Pista 1, por lo que no se puede restaurar. Sin embargo, hay una buena oportunidad para que alguien restaure sus datos (por supuesto, no por un usuario casual) teniendo en cuenta los siguientes escenarios:

## Escenario 1: 

Al sobreescribir, la cabeza magnética no ha escrito exactamente sobre la Pista 1 (Cil 1, Cabeza 1), sino ligeramente hacia un lado, más cerca de la separación entre cilindros. Lo que significa que existe la posibilidad de leer la Pista 1 original, en unos pocos intentos (reposicionando la cabeza, mientras toca el lugar deseado de nuevo) con herramientas y software apropiados.

## Escenario 2: 

Al sobreescribir, la cabeza magnética ha escrito exactamente sobre la Pista 1 (Cil 1, Cabeza 1), sin embargo, todavía hay pequeñas huellas magnéticas de los datos originales anteriores en la brecha interciclar, que no se tocaron y se pueden leer forzando la cabeza para reposicionar sobre la brecha intercylinder con las herramientas y el software adecuado.

Entonces, estos escenarios comunes muestran cuán imperfecta es la posición de la cabeza y por qué hay espacios entre sectores y cilindros. Es aceptado por un estándar común que un cabezal magnético puede tener hasta 30 posiciones diferentes sobre un cilindro, lo que básicamente significa que puede recuperar hasta 30 pistas diferentes de un solo cilindro / cabezal: 37 eliminaciones y sobrescrituras. Sin embargo, no es factible en el ambiente hogareño sin el equipo adecuado.

Entonces hay numerosos algoritmos, desarrollados de manera de eliminar los datos en el camino, estos metodos no dejarán huellas en los interpaquetes, y no serán recuperables. El método más común es el método de Gutmann, que básicamente incluye 35 pasadas de sobreescritura de las áreas con cadenas de impulsos altos y bajos, por lo que no deja lugar para detectar incluso firmas magnéticas pequeñas.



Otro punto a tener en cuenta es que los medios magnéticos se componen de pequeños dominios débiles en los que todos los momentos magnéticos están alineados en una dirección. Un dominio actúa como un imán débil alineado en alguna dirección aleatoria. Los datos sobrescritos se pueden representar en la siguiente figura:

![over](https://github.com/pumanzor/forensics/blob/master/images/overwrite_hdd.png)


Considere la superficie de una unidad de disco sobre la cual la información aún no se ha registrado. A medida que la cabeza magnética pasa por el medio, los dominios se alinean debajo de su superficie. El área ubicada a una corta distancia de la generación de la cabeza al campo se conoce como el área de la franja. Aunque el campo magnético es más débil en el área de la franja, es lo suficientemente fuerte como para convertir un dominio más pequeño y débil en uno fuerte.

Cuando la cabeza pasa el sector una segunda vez, el campo magnético producido debajo de la cabeza es lo suficientemente fuerte como para cambiar la orientación de los dominios. Sin embargo, el campo generado en las áreas marginales no posee la fuerza para alterar los dominios marginales. Por lo tanto, en un caso ideal, la información original permanece en el área marginal. Los dominios de las áreas marginales se convierten a bits, que a su vez se ensamblan para formar elementos de datos.

No es necesario observar los dominios magnéticos directamente. El método más directo es alinear un cabezal y un circuito modificados para rastrear un área marginal y leer la información de la manera normal. La condición del dominio se puede determinar por la fuerza y ​​la forma de la señal

## Arquitectura de discos flash

Lo que hace que la memoria flash sea más rápida, más eficiente en energía y más resistente a los golpes es la falta de partes móviles. No hay discos giratorios ni cabezas móviles que leen y escriben en un disco. 

Los dispositivos de memoria flash son sistemas pequeños completos donde cada componente está soldado a una placa de circuito impreso (PCB). Las memorias semiconductoras (memorias flash) se pueden dividir en dos categorías principales: RAM (memoria de acceso aleatorio) y ROM (memoria de solo lectura). 

Los datos en la memoria ROM solo se pueden escribir y la información se almacenará virtualmente para siempre, mientras que la memoria RAM es regrabable y pierde su información tan pronto como el dispositivo pierda potencia. En la década de 1970, se inventaron las primeras memorias no volátiles (NVM). La información almacenada en NVM se puede alterar, pero también se conserva después del apagado. 

A principios de la década de 1990, las primeras NVM encontraron aplicación en memorias flash utilizadas para memorias USB y tarjetas de memoria flash. Existen dos tipos diferentes de memorias flash: NAND y NOR.

## Memorias NAND Flash

Las memorias flash como las tarjetas SD, unidades USB y SSD se basan en la memoria NAND; sus celdas se basan en la tecnología Floating Gate (FG), como la memoria NOR, aunque los chips NAND son más pequeños y más rápidos, cuestan aproximadamente el 60% del precio de un chip NOR equivalente para producir. El aspecto negativo es que no todas las celdas se pueden escribir y eliminar de forma independiente, sino que deben gestionarse en matrices de bytes, sectores y bloques, mientras que los chips NOR manejan cada celda de forma independiente.

## TRIM

Una función importante de las SSD que no existe en las HDD es el comando TRIM. Trim es un atributo del comando ATA Set management y permite que el sistema operativo informe al SSD de los bloques eliminados. Le indicará al dispositivo qué bloques son seguros para eliminar

## Wear Leveling

Cada celda NAND dentro de un chip Flash tiene una vida útil limitada. Tiene un número limitado de ciclos de escritura, por lo general garantizados para resistir más de 100 000 ciclos. Por lo general, no toda la información almacenada en un dispositivo cambia con la misma frecuencia. 

Algunos datos se actualizan a menudo, mientras que otros datos pueden no cambiar durante un tiempo más largo. Para superar el desgaste de algunas celdas y básicamente dejar intactas otras, es importante mantener el envejecimiento de todas las celdas uniforme y al mínimo. 

Se conocen dos enfoques diferentes, nivelación de desgaste dinámico y estático. La nivelación dinámica reasigna las direcciones LBA del sistema host a la siguiente página libre cuando el host escribe en la unidad o actualiza datos en una página. 

Los datos siempre se escribirán en la siguiente celda libre con el nivel de envejecimiento mínimo. Al usar la nivelación dinámica, las células sin modificar permanecerán intactas; por lo tanto, no se garantiza el mismo desgaste. 

![wear](https://github.com/pumanzor/forensics/blob/master/images/wearlevl.png)

La nivelación estática hace la nivelación dinámica, pero además mueve las páginas estáticas periódicamente a otras páginas. Los datos en una de las páginas con la antigüedad mínima podrían trasladarse a una página media con antigüedad para liberar la celda y hacer que se pueda utilizar para nuevos datos. La nivelación del desgaste se realiza en segundo plano y para minimizar el impacto en el rendimiento, principalmente mientras la memoria está en modo de espera

## Garbage Collection

Cuando una dirección LBA ha sido asignada a una nueva página o el sistema de archivos ha ordenado a la memoria que elimine una dirección, la página no se borrará de inmediato, sino que se marcará para ser eliminada con el comando TRIM. Esto se debe a la limitación de hardware previamente mencionada de los chips NAND; un bloque contiene varias páginas y, por lo tanto, podría contener más datos que los datos que se eliminarán, pero solo se pueden eliminar bloques enteros. 

La rutina de recolección de basura realiza un seguimiento de las páginas borradas y borra bloques enteros cuando todo un bloque está listo para ser eliminado. Si un bloque contiene demasiados archivos para eliminar o se deben crear más bloques vacíos, la recolección de elementos no utilizados moverá las páginas restantes a páginas diferentes antes de eliminar el bloque. Durante esta rutina, los bloques de datos que se van a eliminar se combinarán en bloques vacíos para poder eliminar otros. Esta operación se realiza en segundo plano y es como la nivelación del desgaste no visible para el sistema host

Aplicaciones de la memorias flash

Hay tres tipos principales de memorias flash; cada uno tiene su propia aplicación de destino y, por lo tanto, tiene una implementación, características y arquitectura ligeramente diferentes. Las funciones y rutinas mencionadas anteriormente son en general las mismas para todas las memorias flash, aunque todas las memorias flash deben contener una nivelación básica de desgaste y recolección de basura. Sus implementaciones varían de un proveedor a otro. Cada proveedor mantiene los algoritmos exactos en secreto y, por lo tanto, no está o está escasamente documentado [15]. Las tarjetas Secure Digital, conocidas como tarjetas SD (Figura 2.13) son tarjetas de memoria introducidas a finales de 2001 que contienen memoria flash optimizada para un factor de forma pequeño y procesos de escritura rápida de archivos relativamente pequeños. 

La SD Card Association establece las especificaciones para las tarjetas Secure Digital y garantiza la compatibilidad para diferentes estándares como Secure Digital High Capacity (SDHC), comenzando en 4 GB y Secure Digital Extended Capacity (SDXC), comenzando en 64 GB o clasificaciones de clase de velocidad (Clase 2, 4, 6, 10) que entregan una tasa de transferencia de datos mínima (2, 4, 6, 10 Mbit / s). Los dispositivos host son principalmente cámaras y videocámaras o teléfonos móviles para la micro SD más pequeña (Figura 2.13), que son solo una fracción del tamaño de la tarjeta SD estándar. Todas las tarjetas SD están diseñadas para su uso con formatos de archivo FAT / FAT32 / exFAT / NTFS y vienen con un controlador de memoria integrado, como se ilustra en la Figura 2.14, que realiza operaciones básicas de nivelación de desgaste y recolección de basura básica.

![sdcards](https://github.com/pumanzor/forensics/blob/master/images/sdcards.png)

