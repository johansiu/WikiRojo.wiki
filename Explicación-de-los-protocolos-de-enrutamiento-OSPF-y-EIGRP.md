## OSPF (Open Shortest Path First):

Es un protocolo de enrutamiento creado en 1988 como sucesor del protocolo RIP, debido a que este no trabajaba de manera correcta en sistemas grandes, tenia como límite 15 saltos además de no poder gestionar máscaras de subred de longitud variable, por estos y otros motivos el OSPF (abrir primero la trayectoria más corta) se convirtió en el protocolo estandar a inicios de los años 90. 

El OSPF funciona mediante una  abstracción  del  conjunto  de  redes,  enrutadores  y líneas  en  un  grafo  dirigido  en  el  que  a  cada  arco  se  le  asigna  un  costo  (distancia, retardo, etc.) el cual es configurado por el operador de la red y es una indicación del gasto necesario para enviar un paquete a través de una determinada interfaz o enlace, de manera que se calcula la trayectoria más corta con base a los pesos de los arcos.

Debido a lo anteriomente mencionado el OSPF mejora algunas de las deficiencias presentadas por el protocolo RIP, de las cuales se destacan las siguientes:

* No hay limitación para el conteo de saltos
* La utilización inteligente de VLSM es muy útil para la asignación de una dirección de IP
* Utiliza IP Multicast para enviar actualizaciones de estado de link. Esto garantiza menos procesamiento en los routers que no están escuchando los paquetes OSPF
* Permite la autenticación de ruteo a través de distintos métodos de autenticación decontraseñas

OSPF es un protocolo de estado de link. Podemos pensar en un link como una interfaz en el router. El estado del link ofrece una descripción de esa interfaz y de su relación con los routers vecinos. Una descripción de la interfaz incluiría, por ejemplo, la dirección IP de la interfaz, la máscara, el tipo de red a la que se conecta, los routers conectados a esa red y así sucesivamente. La recolección de todos estos estados de link formaría una base de datos deestados de link.

Romero, G. (2012). Enrutamiento óptimo en Redes IP. Caso Intradominio. Recuperado de: http://www.mriuc.bc.uc.edu.ve/bitstream/123456789/686/1/gromero.pdf

Goitia, M. J. (2004). Protocolos de enrutamiento para la capa de red en arquitecturas de redes de datos. Recuperado de: http://exa.unne.edu.ar/informatica/SO/ProtocolosRed.PDF
***
## EIGRP (Open Shortest Path First):

El EIGRP es una versión mejorada de IGRP. La tecnología de vector de igual distancia que se usa en IGRP también se emplea en EIGRP. Además, la información de la distancia subyacente no presenta cambios. Las propiedades de convergencia y la eficacia de operación de este protocolo han mejorado significativamente. Esto permite una arquitectura mejorada y, a la vez, retiene la inversión existente en IGRP.

Desarrollado en 1985 para solucionar el conteo de saltos limitado de RIPv1. Asimismo es un protocolo de enrutamiento de vector de distancia. 

¿Como funciona EIGRP? 

EIGRP tiene cuatro componentes básicos:

* Recuperación/Detección de vecino
* Protocolo de transporte confiable
* Máquina de estados finitos DUAL
* Módulos dependientes del protocolo

La detección o recuperación de vecinos es el proceso que utilizan los routers para aprender dinámicamente de otros routers conectados directamente a sus redes. Los routers también deben detectar cuando sus vecinos se vuelven inalcanzables o dejan de funcionar. Este proceso se logra con carga general baja al enviar pequeños paquetes de saludo. Mientras se reciben paquetes de saludo, un router puede determinar que un vecino está activo y en funcionamiento. Una vez que esto se determina, los routers de la vecindad pueden intercambiar información del ruteo.

Las entregas ordenadas de paquete EIGRP a todos los vecinos. Soporta la transmisión de multicast o los paquetes de unidifusión entremezclados. Algunos paquetes EIGRP deben transmitirse de manera confiable, mientras que para otros esto no es necesario. Para mayor eficacia, la confiabilidad sólo se brinda cuando es necesaria. Otros tipos de paquetes, como las actualizaciones, requieren reconocimiento y eso se indica en el paquete. 

La máquina de estados finitos DUAL contiene el proceso de decisión de todos los cálculos de rutas. Rastrea todas las rutas anunciadas por todos los vecinos. La información de distancia, conocida como métrica, se usa mediante DUAL para seleccionar trayectos eficientes sin loops. DUAL selecciona las rutas que se insertarán en una tabla de ruteo, según los sucesores factibles. Cuando ocurre un cambio de topología, DUAL prueba sucesores factibles. Si hay sucesores factibles, utilizará los que encuentre para evitar cualquier recálculo innecesario. 

Los módulos dependientes de protocolo son responsables de la capa de red, los requisitos del protocolo específico. Por ejemplo, el módulo IP-EIGRP es responsable del envío y de la recepción de paquetes EIGRP que son encapsulados en IP. El IP-EIGRP es responsable de analizar los paquetes EIGRP y la información DUALES de la nueva información recibida. IP-EIGRP solicita a DUAL efectuar decisiones de ruteo, cuyos resultados se almacenan en la tabla de IP Routing. IPEIGRP es responsable de redistribuir las rutas aprendidas en otros protocolos de IP Routing.

Introducción a EIGRP - Cisco. (2005). Recuperado de: https://www.cisco.com/c/es_mx/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13669-1.pdf