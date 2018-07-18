El borrado confiable de datos en algun medio de almacenamiento es un componente crítico de la gestión segura de informacion electronica. Si bien la desinfección de discos completos y archivos individuales es bien conocida para los discos duros, los discos de estado sólido basados ​​en flash NAND tienen una arquitectura interna muy diferente, por lo que no está claro si las técnicas de disco duro también funcionarán para los discos SSD.

Evaluando empíricamente la efectividad de las técnicas orientadas a discos duros y de los comandos de sanitización incorporados de los SSD al extraer datos brutos de los chips flash del SSD después de aplicar estas técnicas y comandos es posible llegar a tres conclusiones:

Primero, los comandos incorporados son efectivos, pero los fabricantes a veces los implementan incorrectamente. 

En segundo lugar, sobrescribir el espacio de direcciones visible completo de un SSD dos veces suele ser suficiente, aunque no siempre, para sanitizar el disco. 

En tercer lugar, ninguna de las técnicas existentes de disco duro para la desinfección de archivos individuales es efectiva en las unidades SSD.

Esta tercera conclusión nos lleva a desarrollar extensiones de capa de traducción flash que explotan los detalles del comportamiento de la memoria flash para admitir de manera eficiente el borrado de archivos.

En general, es posble encontrar que la sanitización SSD confiable requiere operaciones de desinfección incorporadas y verificables.


A medida que los usuarios, las empresas y las reparticiones publicas y de gobierno almacenan más datos en medios digitales, la gestión y el acceso a ellos se vuelve cada vez más importante. La eliminación confiable de datos del almacenamiento persistente es un aspecto esencial de este proceso de administración y varias técnicas que borran de manera confiable los datos de los discos duros están disponibles como comandos incorporados ATA o SCSI.

Estas técnicas proporcionan medios efectivos para sanitizar las unidades de discos duros (HDDs), ya sea archivos individuales que almacenan o la unidad en su totalidad. Los métodos de software generalmente implican sobreescribir todo o parte de la unidad varias veces con patrones diseñados específicamente para ocultar los datos remanentes. Los conjuntos de comandos ATA y SCSI incluyen comandos de "borrado seguro" (secure erase) que deben sanitizar un disco completo. La destrucción física y la desmagnetización también son efectivas.(degaussing)

Las unidades de estado sólido (SSD) basadas en flash difieren de las unidades de disco duro tanto en la tecnología que utilizan para almacenar datos (chips flash frente a discos magnéticos) como en los algoritmos que utilizan para administrar y acceder a esos datos. 

Los SSD mantienen una capa de direccionamiento indirecto entre las direcciones de bloque lógico que utilizan los sistemas informáticos para acceder a los datos y las direcciones flash sin formato que identifican el almacenamiento físico. 

La capa de direccionamiento indirecto mejora el rendimiento y la confiabilidad de SSD al ocultar la interfaz que caracteriza este tipo de medios - de la memoria flash y administra su vida útil limitada, pero también puede producir copias de los datos que son invisibles para el usuario pero que un atacante sofisticado puede recuperar.

Las diferencias entre los SSD y los discos duros hacen que sea incierto si las técnicas y los comandos desarrollados para los discos duros serán efectivos en los SSD.

La capacidad de borrar datos de manera confiable de un dispositivo de almacenamiento es fundamental para mantener la seguridad de esos datos. Este documento identifica y desarrolla métodos efectivos para borrar datos de unidades de estado sólido (SSD). 

Sin embargo, antes de poder abordar estos objetivos, debemos comprender lo que significa sanitizar el almacenamiento. Esta sección establece esa definición al describir brevemente las técnicas utilizadas para borrar discos duros. Luego, explica por qué esas técnicas pueden no aplicarse a las SSD.

En este documento, usaremos el término "sanitizar" para describir el proceso de borrar todo o parte de un dispositivo de almacenamiento de modo que los datos que contiene sean difíciles o imposibles de recuperar.

Los datos en el almacenamiento lógicamente "sanitizados" no se pueden recuperar a través de interfaces de hardware estándar, como los comandos estándar ATA o SCSI. Los usuarios pueden sanitizar lógicamente todo un disco duro o un archivo individual al sobrescribir todo o parte de la unidad, respectivamente.

El siguiente nivel es la sanitizacion digital. No es posible recuperar datos del almacenamiento sanitizado digitalmente a través de medios digitales, incluidos los comandos de los propios discos o unidades no documentados o mediante comandos del controlador o firmware del dispositivo. 

En los discos, sobrescribir y luego eliminar un archivo es suficiente para la sanitizacion lógica y digital, con la advertencia de que la sobreescritura no puede sanitizar digitalmente los bloques defectuosos que la unidad ha retirado del uso. Como veremos, la complejidad de las SSD hace que sanitizarlas digitalmente sea más complicado.

Las partes internas de una SSD difieren en casi todos los aspectos de un disco duro, por lo que es peligroso asumir que las técnicas de borrado que funcionan con discos duros también funcionarán para las SSD.

## Desafios de las unidades SSD

Los SSD usan memoria flash para almacenar datos. La memoria flash está dividida en páginas y bloques. Las operaciones a nivel de programa se aplican a las páginas y solo pueden cambiar de 1s a 0s. Las operaciones de borrado se aplican a los bloques y configuran todos los bits de un bloque en 1. 

Como resultado, la actualización in situ no es posible. Normalmente hay 64-256 páginas en un bloque.

Una capa de traducción flash (FTL) gestiona la asignación entre las direcciones de bloque lógico (LBA) que son visibles a través de la interfaz ATA o SCSI y las páginas físicas de la memoria flash. Debido a la falta de coincidencia en la granularidad entre las operaciones de borrado y el programa en flash, no es posible la actualización in situ del sector en el LBA.

En cambio, para modificar un sector, el FTL escribirá los nuevos contenidos para el sector en otra ubicación y actualizará el mapa para que los nuevos datos aparezcan en el LBA objetivo. Como resultado, la versión anterior de los datos permanece en forma digital en la memoria flash. Nos referimos a estos datos "sobrantes" como restos digitales.

Como las actualizaciones in situ no son posibles en las SSD, las técnicas de borrado basadas en sobreescritura que funcionan bien para las unidades de disco duro pueden no funcionar correctamente en las SSD. 

Esas técnicas asumen que sobrescribir una porción del espacio LBA resulta en sobrescribir los mismos medios físicos que almacenaron los datos originales. La sobrescritura de datos en un disco SSD da como resultado la sanitizacion lógica (es decir, los datos no se pueden recuperar a través de la interfaz SATA o SCSI), pero no la sanitizacion digital.

La cantidad de datos remanentes digitales en una SSD puede ser bastante grande. Los SSD contienen entre un 6 y un 25% más de almacenamiento flash físico de lo que anuncian como su capacidad lógica. La siguiente figura demuestra la existencia de los restos en una SSD. Por ejemplo al crear 1000 pequeños archivos en una SSD este puede contener hasta 16 copias obsoletas de algunos de los archivos. El FTL creó las copias durante la recolección de basura.