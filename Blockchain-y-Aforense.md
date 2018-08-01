Hay varias definiciones de blockchain; Depende de como ud lo vea. Si lo mira desde una perspectiva comercial, se puede definir en ese contexto, si lo toma desde una perspectiva técnica, puede definirlo en vista de eso.

Blockchain en su núcleo es un ledger distribuido punto a punto que es criptográficamente seguro, de solo conexión, inmutable (extremadamente difícil de cambiar), y actualizable solo por consenso o acuerdo entre pares.

Desde el punto de vista empresarial, una cadena de bloques se puede definir como una plataforma mediante la cual los pares pueden intercambiar valores usando transacciones sin la necesidad de un árbitro central de confianza. Este es un concepto poderoso y una vez que los lectores lo entiendan se darán cuenta del potencial tsunámico de la tecnología blockchain. Esto permite que blockchain sea un mecanismo de consenso descentralizado donde ninguna autoridad única está a cargo de la base de datos.

Un bloque es simplemente una selección de transacciones agrupadas para organizarlas lógicamente. Se compone de transacciones y su tamaño es variable según el tipo y el diseño de la cadena de bloques en uso. También se incluye una referencia a un bloque anterior en el bloque a menos que sea un bloque de genesis. Un bloque de génesis es el primer bloque en la cadena de bloques que estaba codificado en el momento en que se inició la cadena de bloques. La estructura de un bloque también depende del tipo y el diseño de una cadena de bloques, pero generalmente hay algunos atributos que son esenciales para la funcionalidad de un bloque, como el encabezado del bloque, los punteros a los bloques anteriores, la marca de tiempo, nonce , contador de transacciones, transacciones y otros atributos.

## Varias definiciones técnicas de blockchains

Blockchain es un mecanismo de consenso descentralizado. En una cadena de bloques, todos los pares finalmente llegan a un acuerdo sobre el estado de una transacción.

Blockchain es un libro mayor compartido distribuido. Blockchain se puede considerar un libro de contabilidad compartido de transacciones. La transacción se ordena y agrupa en bloques.

Actualmente, el modelo del mundo real se basa en bases de datos privadas que cada organización mantiene, mientras que el libro mayor distribuido puede servir como una fuente única de verdad para todas las organizaciones miembro que están utilizando la cadena de bloques.

Blockchain es una estructura de datos; es básicamente una lista vinculada que utiliza punteros hash en lugar de punteros normales. Los punteros Hash se utilizan para señalar el bloque anterior.

## Elementos genéricos de una cadena de bloques

En esta sección, se presentan los elementos genéricos de blockchain. Elementos más precisos serán discutidos en el contexto de sus respectivas cadenas de bloques en capítulos posteriores, por ejemplo, la cadena de bloques de Ethereum.

## Direcciones

Las direcciones son identificadores únicos que se usan en una transacción en la cadena de bloques para designar remitentes y destinatarios. Una dirección generalmente es una clave pública o derivada de una clave pública.
Si bien las direcciones pueden ser reutilizadas por el mismo usuario, las direcciones mismas son únicas. En la práctica, sin embargo, un solo usuario no puede usar la misma dirección nuevamente y generar una nueva para cada transacción. Esta nueva dirección generada será única. Bitcoin es, de hecho, un sistema pseudónimo. Por lo general, los usuarios finales no son directamente identificables, pero algunas investigaciones sobre desanonimización de usuarios de bitcoin han demostrado que los usuarios pueden ser identificados con éxito. Como buena práctica, se sugiere que los usuarios generen una nueva dirección para cada transacción con el fin de evitar vincular las transacciones con el propietario común, evitando así la identificación.

## Transacción

Una transacción es la unidad fundamental de una cadena de bloques. Una transacción representa una transferencia de valor de una dirección a otra.