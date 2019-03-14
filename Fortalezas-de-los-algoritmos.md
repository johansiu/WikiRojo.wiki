<div align="justify">

### Fortalezas del protocolo EIGRP

***

EIGRP incrementa el crecimiento potencial de la red.  Esto gracias a las siguientes características:

* DUAL
* Redes libres de bucles.
* Actualizaciones incrementales
* Direccionamiento de multicast para actualizaciones.
* Protocolo vector distancia avanzado.
* Tabla de routing libres de bucles.
* Soporte para diferentes tecnologías.
* Convergencia rápida.
* Utilización de ancho de banda reducido.
* Configuración sencilla.
* Utilización de métrica compuesta.
* Balanceo de carga entre enlaces de coste diferente.

**DUAL:** DUAL es una de las características principales de EIGRP. DUAL distribuye la computación de routing entre varios routers.

**Redes Libres de Bucles:** El algoritmo DUAL se utiliza para asegurar una red libre de bucles. El FS es escogido sólo porque tiene una métrica menor. Esto proporciona una red libre de bucles.

**Actualizaciones Incrementales:** EIGRP envía actualizaciones parciales no periódicas. Esto significa que cuando hay un cambio se envía la actualización con únicamente la información que ha sido modificada.

**Direcciones Multicast para Actualizaciones:** EIGRP utiliza RTP para garantizar la entrega, esencialmente cuando las actualizaciones de routing no son periódicas. Si el receptor no espera una actualización no puede saber si ha perdido alguna actualización. Las actualizaciones se realizan mediante multicast fiable a la 224.0.0.10. Cuando el receptor recibe una actualización devuelve un ACK.

**Protocolo Avanzado de Vector Distancia:** EIGRP ha solucionado muchos de los problemas de los protocolos vector distancia. EIGRP es un protocolo classless. Sin el uso de áreas EIGRP permite sumarización en cualquier punto de la red, lo cual implica un menor gasto de recursos. Por supuesto también soporta discontinuidad de redes y VLSM.

**Tablas de Routing Libres de Bucles:** El criterio para seleccionar las rutas primarias y de backup en la tabla topológica y en la tabla de routing aseguran que las rutas están libre de bucles. Las rutas están libres de bucles porque al escoger el Successor cogeremos el de menor métrica y el Feassible Successor será el de menor métrica del vecino.

**Soporte para Diferentes Topologías:** EIGRP es un protocolo moderno que permite la utilización de las más recientes topologías como por ejemplo NBMA.

**Convergencia Rápida:** El uso del algoritmo DUAL almacena la mejor ruta y las siguientes mejores, así en caso de fallo de la ruta se puede empezar a utilizar la ruta alternativa de forma automática.

**Uso Reducido de Ancho de Banda:** Utilizando direcciones de multicast y de unicast para enviar y aceptar las actualizaciones reduce el ancho de banda y la CPU. EIGRP utiliza únicamente actualizaciones incrementales, NO periódicas.

**Independencia del Protocolo a Nivel 3:** EIGRP funciona como protocolo de routing para IP, AppleTalk e IPX. Se utiliza una tabla de routing diferente por protocolo. EIGRP redistribuye de forma automática IPX RIP, AppleTalk RTMP e IP IGRP dentro del mismo AS.

**Compatibilidad con IGRP:** Como EIGRP desciende del IGRP son totalmente compatibles, EIGRP redistribuye IGRP, esto permite que redes antiguas que no permitan EIGRP sigan utilizando IGRP sin problemas en una red EIGRP.

**Configuración Sencilla:** Ya que EIGRP fue diseñado para el hardware en el cual corre, la configuración del mismo es muy sencilla y requiere menos consideraciones de diseño que OSPF.

**Utilización de Métrica Compuesta:** EIGRP utiliza la misma métrica que IGRP, pero con un tamaño de 32 bits, permitiendo crecer a la red y permitiendo mayor granularidad.

**Balanceo de Carga entre Enlaces de Coste Diferente:** EIGRP permite el balanceo de carga entre enlaces de coste diferente, lo cual permite no saturar los enlaces más lentos.

Asimismo, si bien las rutas se propagan como un vector de distancia, la métrica se basa en el ancho de banda mínimo y en el retardo acumulado de la ruta en lugar del conteo de saltos.

Rápida convergencia debida al cálculo de ruta del Algoritmo de actualización por difusión (DUAL). El DUAL permite la inserción de rutas de respaldo en la tabla de topología de EIGRP. Éstas se utilizan en caso de falla de la ruta principal. Debido a que se trata de un procedimiento local, el cambio a la ruta de respaldo es inmediato y no implica ninguna acción en ningún otro Reuter.

Las actualizaciones limitadas significan que el EIGRP utiliza menos ancho de banda, especialmente en grandes redes con muchas rutas.

El EIGRP admite múltiples protocolos de capa de red a través de los Módulos dependientes de protocolos, que

Incluyen la admisión de IP, IPX y AppleTalk.

### Fortalezas del protocolo OSPF:


***

* En comparación con los protocolos de direccionamiento de distancia-vector como el protocolo de información de direccionamiento (RIP), OSPF es más adecuado para servir entre redes heterogéneas de gran tamaño. OSPF puede recalcular las rutas en muy poco tiempo cuando cambia la topología de la red.

* Con OSPF, puede dividir un sistema autónomo (AS) en áreas y mantenerlas separadas para disminuir el tráfico de direccionamiento de OSPF y el tamaño de la base de datos de enlace-estado de cada área.

* OSPF proporciona un direccionamiento multivía de coste equivalente. Se pueden añadir rutas duplicadas a la pila TCP utilizando saltos siguientes distintos.

**Protocolo OSPF Hello e intercambio de base de datos de enlace-estado:** Los direccionadores o sistemas de una red OSPF, después de haberse asegurado de que sus interfaces son funcionales, envían en primer lugar paquetes Hello, utilizando el protocolo Hello por sus interfaces OSPF, para descubrir vecinos. Vecinos son los direccionadores o sistemas que tienen interfaces con la red común. Después, los direccionadores o sistemas vecinos intercambian sus bases de datos de enlace-estado para establecer adyacencias.

Cuando ya se han establecido adyacencias entre todos los direccionadores o sistemas de un área, cada direccionador o sistema del área envía periódicamente un LSA para compartir sus adyacencias o para informar de su cambio de estado. Comparando las adyacencias establecidas con los LSA, los direccionadores o sistemas del área pueden descubrir los cambios de topología del área y actualizar debidamente sus bases de datos de enlace-estado.

**Direccionador designado y direccionador designado de reserva:** En una red OSPF multiacceso que tenga como mínimo dos direccionadores conectados, los direccionadores eligen un direccionador designado y un direccionador designado de reserva utilizando el protocolo Hello. (Red multiacceso es aquella en la que múltiples dispositivos se pueden conectar y comunicar simultáneamente).

El direccionador designado genera anuncios de enlace-estado (LSA) para toda la red multiacceso, envía los LSA a los otros direccionadores de la red y determina qué direccionadores deben ser los adyacentes. Los demás direccionadores de la red son adyacentes al direccionador designado. El direccionador designado disminuye el tráfico de la red y el tamaño de la base de datos de enlace-estado correspondiente a esta red.

El direccionador designado de reserva no presenta diferencias con los otros direccionadores, salvo que necesita establecer adyacencias con todos los direccionadores de la red (incluido el direccionador designado). El direccionador designado de reserva queda promocionado a ser el direccionador designado cuando falla el direccionador designado actual.

**Dividir un AS OSPF en áreas:** A diferencia de RIP, el protocolo OSPF puede funcionar dentro de una jerarquía. La entidad más grande de la jerarquía es el sistema autónomo (AS). El AS es un grupo de redes bajo una administración común que comparten una estrategia de direccionamiento común. El AS se puede dividir en áreas, conectadas entre sí por direccionadores. El área consta de grupos de redes contiguas y de hosts conectados. La topología de un área es invisible para las entidades situadas fuera del área. Los direccionadores de una misma área tienen una base de datos de enlace-estado idéntica. Las topologías de áreas separadas permiten disminuir el tráfico de direccionamiento y reducir el tamaño de la base de datos de enlace-estado para cada área.

Un direccionador que esté situado en la frontera de las áreas OSPF y conecte esas áreas con la red troncal se llama direccionador de áreas fronterizo. El direccionador de áreas fronterizo tiene múltiples interfaces con múltiples áreas y mantiene bases de datos de enlace-estado separadas para cada área.

