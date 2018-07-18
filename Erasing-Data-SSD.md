El borrado confiable de datos en algun medio de almacenamiento es un componente crítico de la gestión segura de informacion electronica. Si bien la desinfección de discos completos y archivos individuales es bien conocida para los discos duros, los discos de estado sólido basados ​​en flash NAND tienen una arquitectura interna muy diferente, por lo que no está claro si las técnicas de disco duro también funcionarán para los discos SSD.

Evaluando empíricamente la efectividad de las técnicas orientadas a discos duros y de los comandos de sanitización incorporados de los SSD al extraer datos brutos de los chips flash del SSD después de aplicar estas técnicas y comandos es posible llegar a tres conclusiones:

Primero, los comandos incorporados son efectivos, pero los fabricantes a veces los implementan incorrectamente. 

En segundo lugar, sobrescribir el espacio de direcciones visible completo de un SSD dos veces suele ser suficiente, aunque no siempre, para sanitizar el disco. 

En tercer lugar, ninguna de las técnicas existentes de disco duro para la desinfección de archivos individuales es efectiva en las unidades SSD.

Esta tercera conclusión nos lleva a desarrollar extensiones de capa de traducción flash que explotan los detalles del comportamiento de la memoria flash para admitir de manera eficiente el borrado de archivos.

En general, es posble encontrar que la sanitización SSD confiable requiere operaciones de desinfección incorporadas y verificables