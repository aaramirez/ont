# ONT: el equipo en casa del cliente

> La cajita de la casa donde termina la fibra: tipos de ONT, cómo se activa y se autentica (número de serie y LOID), cómo la configura la OLT por OMCI, los servicios que entrega, el Wi-Fi y la red de la casa, y cómo se diagnostica una falla desde la casa del cliente.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/ont/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/temario.html.

## Parte 1 · El equipo

Qué es una ONT, qué formas tiene y qué hay detrás de sus puertos y sus luces.

### 01. Qué es una ONT: donde termina la fibra

El equipo que convierte la luz en Internet, voz y TV, por qué a veces se llama ONU y en qué se diferencia del router.

- El mapa en un minuto: la ONT al final de la PON (resumen de «Cómo funciona un telco», capítulo 19)
- La analogía del traductor en la puerta: habla luz hacia la calle y cable o Wi-Fi hacia la casa
- ONT y ONU: dos nombres para casi lo mismo
- Solo puente o también router: la ONT simple y la que hace todo
- Otras formas: ONT con TV por cable, ONT para edificios y la ONT en un módulo SFP
- Lo que hace la ONT y lo que no: la luz viene de la OLT, la sesión del BNG y la configuración remota del ACS

**Laboratorios**

- Elige la ONT: marca qué necesita la casa (Wi-Fi, teléfono, TV, varios pisos, un router propio) y mira qué tipo de ONT conviene

**Lo que te llevas:** La ONT es la frontera entre la red del operador y la casa del cliente: de la puerta para afuera habla luz, para adentro habla Ethernet y Wi-Fi.

### 02. La ONT por dentro: puertos, luces y piezas

El puerto de fibra, los puertos de red y de teléfono, la fuente y las luces que cuentan qué está pasando.

- El puerto óptico y su conector verde (APC)
- Puertos LAN, puerto de teléfono, USB y salida de TV
- La fuente de energía y por qué sin luz en casa no hay servicio
- Las luces: encendido, PON, LOS, Internet, Wi-Fi y teléfono
- El chip óptico, el procesador y la radio Wi-Fi
- Lo que nunca hay que hacer: doblar la acometida o desconectar la fibra

**Laboratorios**

- Las luces de la ONT: enciende y apaga cada luz y mira qué significa cada combinación y qué tramo apunta

**Lo que te llevas:** Las luces de la ONT son el primer diagnóstico: dicen si el problema está en la fibra, en la sesión o en la casa.

### 03. Una ONT para cada red: variantes, marcas e interoperabilidad

Por qué una ONT GPON no sirve en un puerto XGS-PON, y por qué dos equipos del mismo estándar y distinta marca no siempre se entienden.

- La variante tiene que coincidir: GPON, XGS-PON y combo (el estándar a fondo está en «GPON»)
- Mismo estándar, distinta marca: dónde aparecen las diferencias
- Interoperabilidad: la ONT de una marca en la OLT de otra
- Homologar un modelo antes de comprar miles
- Comprar una marca o varias: precio, riesgo y soporte

**Laboratorios**

- ¿Se entienden?: combina ONT y OLT de distintas variantes y marcas y mira cuáles se activan, cuáles se activan a medias y cuáles no

**Lo que te llevas:** Que dos equipos digan el mismo estándar no basta: se prueba la pareja antes de instalar miles.

## Parte 2 · Activación y autenticación

Cómo una ONT nueva se presenta ante la red, demuestra quién es y recibe su configuración desde la OLT.

### 04. La activación: de la caja cerrada al equipo en línea

Los estados por los que pasa una ONT desde que se enciende hasta que queda lista, y en cuál se queda cuando algo falla.

- La analogía del primer día de trabajo: llegar, presentarse, recibir el carné y el escritorio
- Los estados de la ONT, de O1 a O5, en palabras simples
- Escuchar la luz y sincronizarse
- Presentarse con el número de serie
- Recibir su identificador; la medición de la distancia (ranging) está en «GPON»
- Dónde se queda atascada: sin luz, sin respuesta o sin autorización

**Laboratorios**

- Activa la ONT paso a paso: enciende una ONT nueva y avanza estado por estado, mirando los mensajes con la OLT; luego quítale la luz o la autorización y mira dónde se detiene

**Lo que te llevas:** Una ONT pasa por estados fijos antes de dar servicio; saber en cuál se quedó dice qué está fallando.

### 05. La autenticación: número de serie, contraseña y LOID

Cómo demuestra la ONT que es la que se vendió para esa casa, y qué método conviene según cómo trabaja el operador.

- Por qué autenticar: que nadie conecte un equipo ajeno a la red
- Por número de serie: simple, pero atado al equipo
- Por contraseña de la ONT
- Por LOID: una identidad de la línea que el técnico escribe en el equipo
- Métodos combinados y cuál elegir
- El número de serie que no coincide: la falla de instalación más común
- Clonación y robo de equipos: qué protege cada método

**Laboratorios**

- Elige el método: autentica con número de serie, contraseña o LOID, y luego reemplaza la ONT por una dañada y mira qué hay que cambiar en cada caso
- El serial equivocado: carga mal un número de serie en la orden y mira qué ven el técnico, la OLT y el cliente

**Lo que te llevas:** Autenticar por equipo es simple; autenticar por línea hace que cambiar el equipo no obligue a cambiar el sistema.

### 06. OMCI: cómo la OLT configura la ONT por dentro de la fibra

El canal de gestión que viaja por la misma fibra, sin IP, y el catálogo de piezas con el que la OLT arma los servicios dentro de la ONT.

- La analogía del manual de armado: la OLT le dice a la ONT qué piezas crear y cómo unirlas
- Un canal de gestión dentro de la PON, sin dirección IP
- Las entidades gestionadas (G.988): el catálogo de piezas de la ONT
- Armar un servicio: puerto, canal, VLAN y perfil unidos por OMCI
- Lo que pasa cuando la ONT no entiende una pieza: el origen de los problemas entre marcas
- OMCI frente a TR-069: la parte óptica y la VLAN aquí, el Wi-Fi y el firmware en «Gestión remota de equipos»

**Laboratorios**

- Árbol OMCI: recorre las entidades de una ONT de ejemplo y mira cómo se unen el puerto LAN, el canal y la VLAN del servicio de Internet
- La pieza que falta: borra una entidad del servicio y mira qué deja de funcionar

**Lo que te llevas:** La OLT no le manda a la ONT una configuración de texto: le manda piezas y conexiones de un catálogo que los dos conocen.

## Parte 3 · Los servicios en la casa

Internet, voz, TV, Wi-Fi y la red local: lo que la ONT entrega dentro de la casa.

### 07. Internet, voz y TV: los servicios que entrega la ONT

Cómo la ONT separa en canales cada servicio y qué conexión abre para cada uno.

- Una conexión por servicio dentro de la ONT: Internet, voz, TV y gestión
- Internet: la ONT abre la sesión PPPoE o pide dirección por IPoE (lo que pasa del otro lado está en «BNG»)
- Voz: el puerto de teléfono y el cliente SIP de la ONT
- TV: el decodificador, la VLAN de TV y la salida de RF
- Puente o router: qué cambia para cada servicio
- Cuando un servicio anda y otro no

**Laboratorios**

- Dentro de la ONT: sigue el tráfico de Internet, voz y TV desde la fibra hasta cada puerto y apaga un canal para ver qué servicio cae

**Lo que te llevas:** Cada servicio tiene su propia conexión dentro de la ONT; por eso puede fallar el teléfono y seguir andando Internet.

### 08. El Wi-Fi de la ONT: bandas, canales y por qué no llegan los megas

La radio de la ONT, lo que limita su velocidad real y cómo ubicarla y configurarla para que el plan se note.

- Wi-Fi 5, 6, 6E y 7: qué cambia en la práctica
- 2,4 GHz, 5 GHz y 6 GHz: alcance frente a velocidad
- Canales, ancho de canal e interferencia de los vecinos
- Paredes, pisos y dónde se instala la ONT
- El plan de 500 Mbps y el celular de hace cinco años
- Repetidores y mallas
- Gestionar el Wi-Fi a distancia es tema de «Gestión remota de equipos»

**Laboratorios**

- Plano de la casa: ubica la ONT, agrega paredes y un repetidor, y mira la señal y la velocidad real en cada habitación
- ¿Por qué no llegan los 500?: combina banda, ancho de canal, distancia y equipo del cliente, y mira la velocidad que obtiene

**Lo que te llevas:** El plan llega a la ONT; lo que se pierde después casi siempre se pierde en el aire de la casa.

### 09. La red de la casa: direcciones, NAT, puertos e IPv6

Lo que la ONT hace como router: reparte direcciones, traduce hacia afuera y decide qué puede entrar desde Internet.

- DHCP de la casa: la ONT reparte direcciones a cada equipo
- NAT en la ONT (lo básico está en «Cómo funciona un telco», capítulo 5)
- Abrir puertos, DMZ y UPnP: cámaras, juegos y acceso remoto
- Doble NAT: la ONT y un router propio del cliente
- IPv6 en la casa
- El CGNAT del operador está en «BNG»

**Laboratorios**

- Abre la puerta: configura un reenvío de puertos para una cámara y mira si llega una conexión desde afuera con NAT simple, doble NAT y CGNAT

**Lo que te llevas:** La ONT router es la puerta de la casa: reparte direcciones adentro y decide qué entra desde afuera.

## Parte 4 · Diagnóstico desde la casa

Luces, potencias y preguntas bien hechas: resolver por teléfono lo que no necesita visita y mandar al técnico correcto cuando sí.

### 10. La luz que llega: potencia óptica y alarmas de la ONT

Leer la potencia que recibe la ONT, saber si está en rango y entender las alarmas que manda cuando se queda sin luz o sin energía.

- Potencia recibida y potencia enviada: los dos números que importan
- El rango de una ONT GPON clase B+: de −8 a −27 dBm (UIT-T G.984.2)
- Muy poca luz, demasiada luz y luz que sube y baja
- La luz LOS roja: sin señal en la fibra
- El último aviso: la ONT avisa que se queda sin energía antes de apagarse
- De la ONT hacia la calle: cuándo el problema es de planta (en «GPON»)

**Laboratorios**

- Semáforo de potencia: mueve la potencia recibida y mira cuándo la ONT anda bien, anda con errores o se cae
- ¿Luz o fibra?: mira las alarmas de varias ONT y decide si se cortó la fibra o se fue la electricidad en la zona

**Lo que te llevas:** Si la potencia está en rango, el problema no es la fibra; si no lo está, ningún reinicio lo arregla.

### 11. Diagnosticar desde la casa: el guion de la llamada

El orden en que se revisa una falla con el cliente al teléfono, de la fibra al Wi-Fi, y qué se resuelve sin visita.

- El orden: energía, luz, sesión, red de la casa y Wi-Fi
- Qué pedirle al cliente: las luces, un reinicio bien hecho y una prueba por cable
- La página de la ONT y la app del operador: lo que muestran
- Lo que se ve desde los sistemas del operador sin molestar al cliente
- Cuándo mandar al técnico y qué decirle
- El proceso completo de «no tengo Internet» está en «Cómo funciona un telco», capítulo 42

**Laboratorios**

- Árbol de diagnóstico: atiende a cinco clientes, haz las preguntas en el orden que elijas y mira cuántos resuelves sin visita y cuánto dura cada llamada
- Reinicio o visita: con las luces y la potencia de cada caso, decide qué hacer y mira el costo de cada decisión

**Lo que te llevas:** Revisar de la fibra hacia el Wi-Fi, en orden, y no mandar un técnico a lo que se resuelve con una pregunta.

### 12. La vida de una ONT: instalación, reemplazo, recuperación y reúso

Qué pasa con el equipo desde que sale del almacén hasta que vuelve: instalación, cambios, robos, bajas y reacondicionamiento.

- Del almacén a la casa: inventario y número de serie
- Una instalación bien hecha: potencia medida, equipo bien ubicado y cliente explicado
- Reemplazar una ONT dañada sin perder el servicio del cliente
- Volver a valores de fábrica: cuándo sí y cuándo no
- Bajas: recuperar el equipo, borrar los datos del cliente y reacondicionarlo
- Actualizar el firmware de miles de ONT es tema de «Gestión remota de equipos»

**Laboratorios**

- La vida de un equipo: recorre los eventos de una ONT durante cinco años y mira qué sistema y qué área actúa en cada uno
- Recuperar o dar por perdida: mueve la tasa de recuperación y el costo del equipo, y mira cuánto se ahorra en un año

**Lo que te llevas:** La ONT es un activo del operador: se sigue por su número de serie desde el almacén hasta que vuelve a él.

---

# Qué es una ONT: donde termina la fibra

*Es la única pieza de la red del operador que el cliente ve y toca. Este capítulo la ubica en el mapa, explica qué traduce, por qué a veces se llama ONU, cuándo es solo un puente y cuándo es también el router de la casa, y qué trabajos hacen otros equipos aunque el cliente se los atribuya a ella.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/01-que-es-una-ont.html.

Es viernes por la mañana en Las Acacias, un barrio nuevo a unos 3 km de la central Norte. Fibra Ejemplo, el operador de fibra ficticio que recorre este curso, acaba de tender su red por las 512 casas del barrio, y Carmen, la dueña de la casa 214, es una de sus primeras clientas. Contrató el plan de 500 Mbps con teléfono fijo. A las diez llega Jorge, el técnico, con una caja blanca del tamaño de un libro, una fuente de energía y un rollo de cable delgado.

Mientras Jorge fija la caja en la pared, Carmen pregunta lo que pregunta casi todo el mundo: «¿Ese es el módem?». No lo es, aunque mucha gente lo llame así. Es una **ONT** (*Optical Network Terminal*, terminal de red óptica), y en los próximos minutos va a presentarse ante la central, recibir su configuración, abrir la conexión a Internet y avisarle al operador que ya está en línea. Cuando Jorge se vaya, esa caja será la única pieza de la red de Fibra Ejemplo que Carmen puede ver, tocar y, en un mal día, desenchufar.

Este curso trata de esa caja. Este primer capítulo dibuja el mapa: dónde está la ONT en la red, qué hace, cómo se llama, qué formas tiene y, sobre todo, qué no hace, aunque el cliente crea que sí.

*Diagrama: **Dónde estamos.** Tres franjas: la casa del cliente a la izquierda, la red del operador en el medio e Internet a la derecha. La ONT, resaltada, es la frontera: de un lado, los dispositivos de la casa; del otro, la fibra que pasa por el splitter de la calle, llega a la OLT de la central y sigue hasta el BNG, la puerta a Internet. La línea rosada punteada es la gestión remota: el ACS habla con la ONT por la red. Debajo de cada pieza, el curso de esta biblioteca que la trata a fondo. Este curso se queda en la ONT.* ([ver el diagrama](https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-diagrama-1))

## El mapa en un minuto: la ONT al final de la PON

La fibra que llega a la casa de Carmen no es solo suya. Sale de la central Norte por un único hilo de vidrio que se divide dos veces, en un armario a la entrada del barrio y en una caja de cada manzana, hasta llegar a 64 casas. Ese reparto lo hace un **splitter** (divisor óptico), una pieza pasiva, sin electricidad, que copia la luz en todas sus salidas. A esa red de fibras y splitters, sin un solo equipo enchufado entre la central y la casa, se le llama **PON** (*Passive Optical Network*, red óptica pasiva).

En la central, la PON empieza en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo que habla con todas las ONT de la zona, les reparte los turnos para hablar y les lleva el tráfico hacia el resto de la red. Al otro extremo, en cada casa, la PON termina en una ONT. Más adentro de la red, un equipo llamado **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha) reconoce a cada cliente, le da su dirección y le aplica la velocidad que pagó.

El capítulo 19 de «Cómo funciona un telco», [De la casa al core](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html), recorre ese camino completo en una página. Para este curso basta con la foto: **la ONT es el último equipo de la red del operador y el primero de la casa.** Lo que pasa en la fibra y los splitters es tema del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html); lo que pasa en la central, de [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html), y la sesión de Internet, de [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html).

En la mayoría de las redes de fibra hasta la casa, **FTTH** (*Fiber To The Home*, fibra hasta el hogar), la variante de PON es **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), que la **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*, ITU) define en su familia de normas G.984. Un puerto GPON de la OLT lleva 2,488 Gbps (gigabits por segundo) de bajada y 1,244 Gbps de subida, compartidos entre todas las casas de ese puerto. En este curso, salvo que se diga otra cosa, la ONT es GPON; el capítulo 3 muestra qué cambia con las variantes más rápidas.

## La analogía del traductor en la puerta

> **Imagínalo así.** Imagina un edificio donde la calle habla un idioma y la casa otro. En la puerta vive un traductor. Hacia afuera, habla el idioma de la calle: escucha los anuncios que llegan para todo el barrio, se queda solo con los que traen el nombre de su casa y, cuando tiene algo que mandar, espera su turno en una fila ordenada por la central. Hacia adentro, habla el idioma de la familia: le pasa a cada uno lo suyo, por el medio que cada uno entienda. Nadie en la casa necesita aprender el idioma de la calle, y nadie en la calle necesita saber cuántas personas viven adentro.

La ONT es ese traductor. **Hacia la calle habla luz.** Por la misma fibra viajan dos colores de luz invisibles para el ojo, uno en cada sentido. En GPON, la **bajada** (*downstream*), de la central a las casas, viaja en luz de 1490 **nm** (nanómetros, la medida de la longitud de onda que distingue un color de luz de otro). Esa luz llega igual a todas las casas del splitter, y cada ONT se queda solo con lo que lleva su identificador; lo demás lo descarta. La **subida** (*upstream*), de la casa a la central, viaja en luz de 1310 nm, y aquí está la parte delicada: todas las ONT comparten la misma fibra hacia la central, así que solo pueden hablar **por turnos**, en los momentos exactos que la OLT le asigna a cada una. Si una ONT hablara fuera de su turno, taparía a sus vecinas.

**Hacia la casa habla cable, radio y teléfono.** Por sus puertos de red entrega **Ethernet**, la norma de las redes cableadas (IEEE 802.3), la misma que usa cualquier computadora con cable. Por su antena entrega **Wi-Fi**, el nombre comercial de las redes inalámbricas que siguen la norma IEEE 802.11. Y si tiene puerto de teléfono, entrega la señal de siempre, la que entiende un teléfono fijo común.

*Diagrama: **La ONT como traductor.** A la izquierda, el lado de la calle, separado en dos capas: en la **física** (*physical layer*), la luz de 1490 nm que baja para todas las casas y la de 1310 nm que sube solo en el turno de esta ONT; en la de **enlace** (*data link layer*), las tramas de GPON, donde cada servicio viaja en su propio canal. En el centro, la ONT convierte en los dos sentidos: luz en señal eléctrica y tramas de GPON en tramas de Ethernet. A la derecha, el lado de la casa: cable, radio y teléfono, cada uno con su norma. Los colores de las capas son los de toda la biblioteca: naranja para la física, verde para la de enlace.* ([ver el diagrama](https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-diagrama-2))

La traducción tiene una consecuencia práctica que conviene retener desde ya: **el idioma de la calle solo lo hablan la ONT y la OLT.** Si la luz no llega o la OLT no reconoce a la ONT, nada de lo que pasa adentro de la casa importa: los celulares pueden estar conectados al Wi-Fi con todas las rayitas, pero el Wi-Fi no tiene adónde mandar nada. Al revés, si la luz llega bien y la ONT está en regla con la OLT, el problema hay que buscarlo de la puerta para adentro, o más allá de la OLT. Esa frontera ordena todo el diagnóstico de la parte 4 del curso.

¿Y por qué no es un módem? Un **módem** (de modulador-demodulador) convierte datos en una señal eléctrica que viaja por un cable de cobre, como el del teléfono o el de la televisión por cable, y viceversa. La ONT hace un trabajo parecido, pero con luz y con las reglas de una red compartida por turnos. El nombre «módem» quedó de la época del cobre y el cliente lo seguirá usando; el operador, en cambio, conviene que hable de ONT, porque las fallas, los repuestos y los sistemas son otros.

### Práctica (en la terminal): ¿Tu primer salto es una ONT router?

Vas a ver los primeros equipos por los que pasa tu tráfico hacia Internet. Solo se observa: no cambia nada. Sirve con cualquier conexión, pero se lee mejor si tu casa tiene fibra.

```
# Windows
ipconfig
tracert -d -h 3 example.com

# macOS y Linux
traceroute -n -m 3 example.com
```

1. En Windows, en la salida de `ipconfig`, anota la **puerta de enlace predeterminada** (*default gateway*), el equipo al que tu computadora le manda todo lo que sale de la casa. En macOS y Linux, el primer salto del `traceroute` suele ser ese mismo equipo.
2. Mira los saltos del `tracert` o el `traceroute`. Cada línea es un equipo que reenvió tu paquete; las direcciones `192.168.x.x` y `10.x.x.x` son privadas, de la casa o de la red interna del operador.
3. Compara la dirección del primer salto con la puerta de enlace.

**Qué observar:** si el primer salto es tu puerta de enlace con una dirección como `192.168.1.1` y el segundo ya es una dirección del operador, lo más probable es que tu ONT sea también tu router: es la caja que abre la sesión y comparte la conexión. Si hay dos saltos privados seguidos (por ejemplo `192.168.0.1` y después `192.168.1.1`), tienes dos routers en fila: un router propio detrás de la ONT, un caso que el capítulo 9 llama doble NAT. Algunos equipos no responden a esta prueba y aparecen como `*`; es normal. Fíjate en que la ONT nunca aparece «del lado de la fibra»: para tu computadora, la luz es invisible.

## ONT y ONU: dos nombres para casi lo mismo

En los manuales, en las pantallas de la OLT y en las conversaciones del área técnica vas a encontrar dos siglas para la caja de Carmen: ONT y **ONU** (*Optical Network Unit*, unidad de red óptica). La diferencia viene de las normas de la UIT. **ONU es el nombre general**: cualquier equipo que termina una rama de la PON, habla el protocolo de la PON y entrega servicios hacia el lado del usuario. **ONT es el caso particular de un solo cliente**: una ONU que se instala dentro de la casa y atiende a una sola familia. En esas normas, la «T» de ONT viene de *termination* (terminación), no de *terminal*; en el día a día casi todos dicen «terminal».

En la práctica se usan como sinónimos: hay OLT que dicen «ONU» en todas sus pantallas aunque del otro lado haya una casa, y documentos que dicen «ONT» de cualquier equipo de fibra. No vale la pena corregir a nadie.

Junto a esas dos siglas aparece una jerga de tipos que conviene reconocer. No son normas formales, sino nombres de la industria que usan los fabricantes y los foros técnicos:

| Nombre | En inglés | Qué es | Dónde se usa |
|---|---|---|---|
| **SFU** | *Single Family Unit*, unidad unifamiliar | ONT puente: traduce la luz y entrega uno o pocos puertos de red | Casas con router aparte, empresas pequeñas |
| **HGU** | *Home Gateway Unit*, unidad de pasarela del hogar | ONT con router, Wi-Fi y a veces teléfono en la misma caja | La mayoría de los hogares |
| **MDU** | *Multi-Dwelling Unit*, unidad para varias viviendas | ONU con muchos puertos, compartida por un edificio | Cuartos técnicos de edificios |
| **SBU** | *Single Business Unit*, unidad para un negocio | ONT para una empresa, con más puertos o funciones de empresa | Locales y oficinas |
| **CPE** | *Customer Premises Equipment*, equipo en las instalaciones del cliente | Todo lo que el operador deja en la casa: ONT, puntos de Wi-Fi, decodificador | Sistemas de inventario y de gestión |

Una aclaración más, porque sale en cada capacitación: **la ONT no es lo mismo que la roseta.** La **roseta óptica** es la cajita de la pared donde termina el cable de fibra que entra desde la calle, la **acometida** (*drop cable*). De la roseta a la ONT va un cable corto de fibra, el **latiguillo** (*patch cord*). La roseta es pasiva, como el splitter; la ONT es la primera pieza con electricidad del lado de la casa.

## Solo puente o también router: la ONT simple y la que hace todo

La ONT de Carmen tiene antenas, cuatro puertos de red y un puerto de teléfono. Es una ONT con **router** (enrutador): además de traducir la luz, hace todo lo que hace el router de una casa. Pero no todas las ONT son así, y la diferencia cambia quién responde por qué.

**La ONT puente** (*bridge*) solo traduce. Recibe las tramas de la PON, las convierte en tramas Ethernet y las entrega por un puerto, sin mirar qué llevan adentro. Detrás tiene que haber otro equipo, un router, que haga el resto: abrir la sesión de Internet con el BNG, repartir direcciones a los dispositivos de la casa, compartir la conexión entre todos y dar el Wi-Fi. Ese router puede ser del cliente o del operador.

**La ONT router** hace las dos cosas en una caja. Su parte óptica traduce la luz y, detrás, su parte de router hace el trabajo de la casa:

- **Abre la sesión** con el BNG: con usuario y clave por **PPPoE** (*PPP over Ethernet*, PPP sobre Ethernet) o pidiendo dirección por **IPoE** (*IP over Ethernet*, IP sobre Ethernet). El capítulo 7 lo muestra desde el lado de la ONT.
- **Reparte direcciones** a cada dispositivo de la casa con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos).
- **Comparte una dirección** entre todos con **NAT** (*Network Address Translation*, traducción de direcciones de red), y decide qué puede entrar desde Internet con su **cortafuegos** (*firewall*). Es el tema del capítulo 9.
- **Da el Wi-Fi** con su radio (capítulo 8) y, si tiene puerto de teléfono, **convierte la voz** en paquetes que viajan por la red (capítulo 7).

*Diagrama: **Puente o router.** Arriba, la ONT puente: la caja del operador solo tiene la parte óptica y un puerto; el router, con la sesión, el NAT, las direcciones y el Wi-Fi, es otra caja, con borde punteado porque puede ser del cliente. Abajo, la ONT router: todo en una sola caja, con la parte óptica en naranja, el router en azul, el Wi-Fi y los puertos en verde azulado y el teléfono en rosa. A la derecha, lo que cambia entre las dos: cuántas cajas hay, quién abre la sesión, quién puede gestionar el Wi-Fi a distancia y quién prefiere cada una. La última fila es la que más pesa: en los dos casos, cuando el Wi-Fi falla, el cliente llama al operador.* ([ver el diagrama](https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-diagrama-3))

¿Por qué la mayoría de los operadores entrega ONT router? Por tres razones que cualquier área entiende. **Una caja es más barata que dos**: menos equipos que comprar, almacenar, instalar y recuperar. **Una caja es más fácil de atender**: si el operador gestiona también el router, puede ver y cambiar el Wi-Fi a distancia, sin pedirle al cliente que entre a la configuración de su propio equipo; eso es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Y **el cliente no distingue**: para él, el Wi-Fi es «el Internet», y si anda mal, llama al operador aunque el router sea suyo.

La ONT puente la prefieren las **empresas**, que tienen su propio router con sus reglas de seguridad, y los clientes que ya compraron un router potente o un sistema de malla. Además, muchas ONT router se pueden pasar **a modo puente** desde el sistema del operador: la misma caja deja de hacer de router y entrega la conexión tal cual a un router de atrás.

> **Un caso real.** Un operador FTTH de la región entregaba ONT router, pero aceptaba que el cliente conectara su propio router detrás. Con los años, muchas llamadas por «Internet lento» venían de casas con dos routers en fila y dos redes Wi-Fi en el mismo canal, peleándose entre sí, y el agente no tenía cómo ver el segundo router. La solución fue un procedimiento simple: si el cliente quiere su router, la ONT se pasa a modo puente desde el sistema y su Wi-Fi se apaga; si no, el router propio se desconecta. La lección: decidir quién hace de router en cada casa es una decisión del operador, no un detalle de la instalación.

## Otras formas: ONT con TV por cable, ONT para edificios y la ONT en un módulo SFP

La cajita blanca con antenas es la forma más común, pero no la única. Tres variantes aparecen con frecuencia en los catálogos de los fabricantes y en las redes de la región.

**La ONT con salida de TV por cable.** Algunos operadores, sobre todo los que vienen de la televisión por cable coaxial, mandan los canales de TV como una tercera luz por la misma fibra, en 1550 nm, mezclada con las dos de datos. A esa técnica se le llama **superposición de RF** (*RF overlay*), donde **RF** (*radio frequency*, radiofrecuencia) es el tipo de señal que viaja por un cable coaxial. La ONT tiene un receptor extra para esa luz y una salida coaxial con el conector de rosca de siempre, el que va directo al televisor, sin decodificador. Es una forma de seguir dando TV a los televisores viejos de la casa mientras la red se pasa a fibra. Solo funciona si la central inyecta esa luz en la red de la zona.

**La ONT para edificios.** En un edificio de muchos departamentos, llevar una fibra a cada uno puede ser caro o imposible. Una salida es instalar una **MDU** en el cuarto técnico: una ONU con 8, 16 o 24 puertos, de la que baja un cable de cobre a cada departamento, por el cableado de red o telefónico que ya tiene el edificio. Cada departamento recibe su servicio por separado, pero la parte óptica es una sola y la comparte todo el edificio. Si esa caja falla, falla el edificio entero.

**La ONT en un módulo SFP.** Un **SFP** (*Small Form-factor Pluggable*, transceptor enchufable de formato pequeño) es un módulo del tamaño de un dedo que se enchufa en un puerto de un router o de un switch para conectarlo a una fibra o a un cable. Algunos fabricantes meten una ONT completa dentro de un SFP, al que en el mercado le dicen ***stick***. La fibra entra directo al equipo de la empresa y desaparece una caja. A cambio, no hay Wi-Fi, ni puertos de teléfono, ni nada más que la parte óptica.

*Diagrama: **Tres formas menos comunes.** Tres paneles, cada uno con la fibra entrando por la izquierda. En el primero, la ONT con salida de TV recibe además la luz de 1550 nm con los canales y los entrega por un cable coaxial al televisor, mientras Internet y voz salen por los puertos de siempre. En el segundo, una MDU en el cuarto técnico de un edificio reparte el servicio por cobre a cada departamento. En el tercero, la ONT es un módulo SFP que se enchufa en el router de una empresa. Debajo de cada panel, para qué cliente conviene. En los tres, la parte óptica es la misma: lo que cambia es lo que hay detrás.* ([ver el diagrama](https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-diagrama-4))

Con estas formas a la vista, la pregunta del vendedor y del área de compras es siempre la misma: **¿qué ONT le toca a esta casa?** Pruébalo con la casa de Carmen y con otras.

> **Laboratorio interactivo: Elige la ONT**
>
> Marca lo que necesita la casa y mira qué tipo de ONT conviene, qué módulos se encienden adentro, qué otros equipos hacen falta y qué puede gestionar el operador a distancia. Empieza con la casa de Carmen (Wi-Fi y teléfono). Después agrega «Casa grande o de varios pisos», luego «El cliente quiere usar su propio router», y al final prueba con un edificio y con una empresa con puerto SFP.
>
> Se usa en la página: https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-lab-1

## Lo que hace la ONT y lo que no

Buena parte de lo que pasa en los dos minutos después de que Jorge conecta la fibra **no lo decide la ONT**: lo deciden tres equipos que Carmen nunca va a ver. Separar esos trabajos es la idea más útil de este capítulo, porque cuando algo falla, el cliente culpa a la caja que tiene enfrente.

**La luz y la autorización vienen de la OLT.** La ONT no tiene luz propia hacia la casa ni decide cuándo hablar: escucha la luz que manda la OLT, espera que la OLT le pregunte quién es, responde con su **número de serie** (*serial number*), el código único que le grabó el fabricante, y espera que la OLT la autorice. Si la OLT no la tiene en su lista, la ONT queda encendida y muda. Ese proceso, la **activación**, tiene estados fijos que el capítulo 4 recorre uno por uno, y el capítulo 5 explica las formas de demostrar quién es, como el número de serie o la **LOID** (*Logical ONU Identifier*, identificador lógico de la ONU).

**La configuración de la parte óptica también viene de la OLT.** Una vez autorizada, la OLT le dice a la ONT qué canales crear para cada servicio y con qué etiquetas separarlos, por un canal de gestión que viaja dentro de la misma fibra: **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), definido en la norma G.988 de la UIT. La ONT no inventa su configuración: la recibe. El capítulo 6 muestra cómo.

**La sesión de Internet la decide el BNG.** La ONT router pide entrar a Internet, pero quien dice sí o no, qué dirección le toca y a qué velocidad navega es el BNG, consultando a sus servidores. Si Carmen no pagó la factura, la ONT puede estar perfecta y la sesión igual no se abre, o se abre hacia una página de pago. Eso es tema del curso [BNG](https://aaramirez.github.io/bng/temario.html).

**La configuración del router y el Wi-Fi la carga el ACS.** El nombre y la clave del Wi-Fi, la versión del **firmware** (el software interno del equipo) y muchos ajustes de la parte de router llegan desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), con el que la ONT conversa por la norma **TR-069** del **Broadband Forum**, el consorcio de la industria de banda ancha. Eso es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

*Diagrama: **El primer encendido, de la fibra al Wi-Fi.** Cuatro participantes: la ONT en la casa, la OLT en la central, el BNG y el ACS; el tiempo corre hacia abajo. En la **activación** (① a ③), la OLT pregunta por equipos nuevos, la ONT responde con su número de serie y la OLT le da un identificador, mide su distancia y la autoriza. En la **configuración** (④), la OLT le crea por OMCI sus puertos, canales y VLAN. En la **sesión** (⑤ y ⑥), la ONT pide entrar a Internet y el BNG le da su dirección y le aplica el plan de 500 Mbps. En la **gestión** (⑦ y ⑧), la ONT llama al ACS y recibe el nombre y la clave del Wi-Fi. Las flechas verdes viajan dentro de la fibra, en la capa de enlace y sin dirección IP; las azules son de la capa de red y las rosadas, de la de aplicación. A la derecha, el capítulo o el curso que trata cada fase. En la práctica hay más mensajes en cada fase, pero el orden es este.* ([ver el diagrama](https://aaramirez.github.io/ont/01-que-es-una-ont.html#01-diagrama-5))

Puesto en una tabla, el reparto queda así:

| Lo que el cliente ve | Quién lo decide | Dónde se mira cuando falla |
|---|---|---|
| La luz LOS en rojo o la PON apagada | La fibra y la OLT | Potencia en la OLT; planta en el curso «GPON» |
| La ONT encendida, pero «no registra» | La OLT, con su lista de autorizadas | Número de serie o LOID (capítulo 5) |
| Navega, pero sin teléfono o sin TV | La configuración que mandó la OLT y el ACS | Servicios de la ONT (capítulo 7) |
| Luz verde, pero sin Internet | El BNG y la cuenta del cliente | Sesión y estado de pago (curso «BNG») |
| El Wi-Fi lento o el nombre equivocado | La ONT, el aire de la casa y el ACS | Capítulo 8 y «Gestión remota de equipos» |

> **En la práctica.** Cuando un cliente dice «el módem no anda», la primera pregunta útil no es «¿ya lo reinició?», sino «¿qué luces ve?». Con eso se sabe de qué lado de la frontera está el problema: si la luz no llega a la ONT, ningún reinicio lo arregla y hace falta mirar la fibra; si la luz llega y la ONT está registrada, el problema está en la sesión, en el Wi-Fi o en la configuración, y casi siempre se resuelve sin visita. El capítulo 2 enseña a leer esas luces y la parte 4 arma el guion completo de la llamada.

A las diez y veinte, Jorge le muestra a Carmen el celular conectado al Wi-Fi, prueba el teléfono fijo con una llamada y se va. En la central, la OLT ya tiene a la ONT de la casa 214 en su lista; en el BNG, la sesión de Carmen está abierta con su plan de 500 Mbps, y en el ACS, su ONT acaba de hacer su primera llamada. Cuatro equipos trabajaron para que una caja blanca encendiera sus luces verdes.

La idea con la que cierra este capítulo es la que ordena todo el curso: **la ONT es la frontera entre la red del operador y la casa del cliente: de la puerta para afuera habla luz, para adentro habla Ethernet y Wi-Fi.**

### Pruébate

- **¿Qué dos colores de luz usa una ONT GPON y en qué sentido viaja cada uno?**
  Respuesta: 1490 nm para la bajada, de la central a la casa, y 1310 nm para la subida, de la casa a la central. Los dos viajan por la misma fibra.
- **¿Por qué la ONT solo puede hablar hacia la central en ciertos momentos?**
  Respuesta: Porque todas las ONT del mismo splitter comparten la fibra hacia la OLT. Si hablaran a la vez, se taparían; por eso la OLT le asigna a cada una sus turnos.
- **¿Cuál es la diferencia entre ONU y ONT?**
  Respuesta: ONU es el nombre general del equipo que termina una rama de la PON; ONT es el caso de un solo cliente, la ONU que se instala dentro de una casa. En la práctica se usan como sinónimos.
- **¿Qué hace una ONT router que no hace una ONT puente?**
  Respuesta: Abre la sesión de Internet con el BNG, reparte direcciones con DHCP, comparte la conexión con NAT, filtra con su cortafuegos y da el Wi-Fi. La ONT puente solo traduce la luz y entrega la conexión a un router de atrás.
- **La ONT de un cliente tiene la luz PON fija y la LOS apagada, pero el cliente no navega. ¿Qué equipo conviene mirar primero?**
  Respuesta: El BNG y la cuenta del cliente: la parte óptica está bien, así que el problema está en la sesión (por ejemplo, la clave de PPPoE o una suspensión por falta de pago).
- **¿Para qué cliente conviene una ONT en un módulo SFP y qué le falta?**
  Respuesta: Para una empresa o un cliente avanzado con un router que tenga puerto SFP. No tiene Wi-Fi, ni puertos de teléfono, ni router: solo la parte óptica.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un nanómetro y por qué la fibra usa colores de luz cercanos a 1310 y 1550 nm y no luz visible?
   Pista: busca «ventanas de transmisión de la fibra óptica».
2. ¿Cómo hace la ONT para quedarse solo con lo suyo, si la luz de bajada llega igual a todas las casas, y qué impide que un vecino lea lo que no es suyo?
   Pista: busca «GPON downstream encryption AES».
3. ¿Qué es un puerto GEM y en qué se diferencia de una VLAN?
   Pista: busca «GPON GEM port VLAN mapping».
4. ¿Cómo funcionaba la televisión por cable coaxial (HFC) y por qué algunos operadores la llevan por la fibra en 1550 nm?
   Pista: busca «HFC CATV RF overlay 1550 nm».
5. ¿Qué son las direcciones IP privadas y quién decidió que `192.168.x.x` y `10.x.x.x` no se usan en Internet?
   Pista: busca «[RFC 1918](https://www.rfc-editor.org/rfc/rfc1918)».

### Para saber más

- [De la casa al core, capítulo 19 de Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Recomendación UIT-T G.984.1: características generales de GPON (inglés)](https://www.itu.int/rec/T-REC-G.984.1) · norma
- [TR-156: uso de GPON en el marco de acceso del Broadband Forum (inglés)](https://www.broadband-forum.org/pdfs/tr-156-4-0-0.pdf) · norma

---

# La ONT por dentro: puertos, luces y piezas

*Una caja blanca con un puerto verde atrás y una fila de luces adelante. Este capítulo recorre cada boca y cada luz, abre la caja para ver sus tres chips y explica las dos cosas que nunca hay que hacerle a la fibra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/02-por-dentro.html.

Tres meses después de la instalación, Carmen, la clienta de la casa 214 de Las Acacias, llama a Fibra Ejemplo. «Se me prendió una luz roja en el módem y no tengo Internet.» Del otro lado contesta Lucía, agente de atención. Lucía no ve la caja de Carmen, pero sabe qué preguntar: «¿Cómo se llama la luz roja? ¿Dice LOS? ¿Y la que dice PON, está prendida?».

En treinta segundos, con las respuestas de Carmen, Lucía sabe que la luz no está llegando a la casa, que reiniciar no va a servir y que hay que mandar a un técnico de planta, no a uno de Wi-Fi. Todo eso salió de una fila de luces del tamaño de una lenteja.

Este capítulo abre la caja que el capítulo 1 dejó cerrada. Primero las bocas de atrás, que dicen qué puede entregar la **ONT** (*Optical Network Terminal*, terminal de red óptica). Después la energía, las luces de adelante y los chips de adentro. Y al final, los dos errores que convierten una casa con servicio en una visita técnica.

*Diagrama: **Las dos caras de una ONT router.** Arriba, el frente con sus luces, de izquierda a derecha: encendido (POWER), PON, LOS, Internet, red cableada, Wi-Fi de 2,4 y de 5 GHz, teléfono y USB. Abajo, la parte de atrás con sus bocas: el puerto óptico verde de la fibra, cuatro puertos de red, dos de teléfono, un USB, la entrada de energía, el botón de encendido y el botón de reinicio a valores de fábrica, hundido para que no se apriete por error. Cada boca lleva el color de lo que atiende: la fibra, la casa, la voz o la energía. Los nombres cambian entre marcas; la idea, no.* ([ver el diagrama](https://aaramirez.github.io/ont/02-por-dentro.html#02-diagrama-1))

## El puerto óptico y su conector verde (APC)

Atrás, a un costado y casi siempre con una tapita de goma, está la boca más importante: el **puerto PON** (*PON port*), por donde entra la fibra. Es la única boca de la caja que habla luz. Todas las demás hablan electricidad o radio.

La fibra no llega directo desde la calle. El cable de la calle, la **acometida** (*drop cable*), termina en la **roseta óptica**, la cajita de pared que el técnico fija cerca de la ONT. De la roseta a la ONT va un cable corto de fibra, el **latiguillo** (*patch cord*), de uno o dos metros. Así, si el latiguillo se daña, se cambia en un minuto sin tocar la acometida.

En las puntas del latiguillo hay un conector **SC/APC**. **SC** (*Subscriber Connector*, conector de abonado) es el formato: una pieza cuadrada que entra con un clic y sale tirando del cuerpo, no del cable. **APC** (*Angled Physical Contact*, contacto físico en ángulo) es el pulido de la punta: está cortada en ángulo de 8 grados para que la luz que rebota en la unión no vuelva hacia el láser. Por convención, el cuerpo de un conector APC es **verde**. El de pulido recto, **UPC** (*Ultra Physical Contact*, contacto físico ultra), es azul, y se usa en redes de datos, no en una PON.

Por qué la PON prefiere el ángulo, cuánta luz se refleja con cada pulido y qué pasa cuando se mezclan los colores lo cuenta a fondo el capítulo [La luz en la fibra](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html) del curso «GPON». Para la ONT alcanza con tres reglas:

- **Verde con verde.** Un latiguillo azul en un puerto verde entra, pero no calza: queda una cuña de aire entre las puntas, se pierden varios decibeles y las puntas se pueden rayar.
- **La punta no se toca.** Una huella o una mota de polvo en la cara del conector, que mide menos que un grano de sal, tapa buena parte de la luz. Por eso los conectores viajan con su capuchón puesto y el técnico los limpia antes de conectar.
- **Algunas ONT traen la fibra soldada.** En ciertos modelos no hay puerto: sale de la caja un trozo de fibra con su conector, el **rabillo** (*pigtail*), que va directo a la roseta. Se gana un conector menos, a cambio de que cambiar la ONT obliga a tocar la roseta.

*Diagrama: **De la pared a la ONT.** De izquierda a derecha: la acometida (línea naranja gruesa) entra a la roseta, en la pared; de la roseta sale el latiguillo, con un conector SC/APC verde en cada punta, hasta el puerto PON de la ONT. Debajo, una lupa sobre la cara del conector: limpia, la luz pasa; con una mota de polvo o una huella, buena parte se pierde. A la derecha, tres prohibiciones con su consecuencia: curvar el latiguillo más cerrado de lo que admite la fibra, unos 7,5 mm de radio en la G.657.A2 (la luz se escapa en la curva), conectar un conector azul en un puerto verde (pérdida y puntas rayadas) y mirar de frente un conector con luz (la luz es invisible, pero el láser está encendido).* ([ver el diagrama](https://aaramirez.github.io/ont/02-por-dentro.html#02-diagrama-2))

## Puertos LAN, puerto de teléfono, USB y salida de TV

Del lado de la casa, la ONT tiene bocas de cuatro tipos. Cada una dice qué servicio puede entregar la caja, y por eso son lo primero que mira el área de compras al elegir un modelo.

**Los puertos de red** (*LAN ports*, de *Local Area Network*, red de área local) usan el conector **RJ45**, el de los cables de red de cualquier oficina, y hablan **Ethernet**, la norma de las redes cableadas IEEE 802.3. Una ONT router suele traer cuatro; una ONT puente, uno o dos. Lo que importa es su velocidad:

| Rótulo en la caja | En inglés | Velocidad máxima | ¿Alcanza para un plan de 500 Mbps? |
|---|---|---|---|
| FE | *Fast Ethernet* | 100 Mbps | No: el cable se vuelve el límite |
| GE | *Gigabit Ethernet* | 1 Gbps (1.000 Mbps) | Sí |
| 2.5GE | *2.5 Gigabit Ethernet* | 2,5 Gbps | Sí; pensado para planes de más de 1 Gbps |

Muchas ONT de hace unos años traían un solo puerto GE, rotulado «LAN 1», y los demás FE. Un cliente con el plan de 500 Mbps que conecta su computadora al puerto «LAN 3» nunca va a pasar de 100 Mbps, por más que la fibra traiga cinco veces eso. Lo mismo pasa con un cable viejo o dañado: un cable de **categoría 5e** (*Cat 5e*) o superior, en buen estado, soporta 1 Gbps; uno de categoría 5 con un par cortado negocia 100 Mbps sin avisar a nadie.

### Práctica (en la terminal): ¿A qué velocidad está conectado tu cable?

Vas a ver a qué velocidad negoció tu computadora el enlace por cable con la ONT o el router. Solo se lee. Si tu computadora no está conectada por cable, verás el adaptador como desconectado.

```
# Windows (PowerShell)
Get-NetAdapter | Select-Object Name, Status, LinkSpeed

# macOS
networksetup -getMedia Ethernet

# Linux
ip -br link
cat /sys/class/net/*/speed
```

1. Busca el adaptador de red por cable: en Windows suele llamarse «Ethernet»; en macOS, «Ethernet» o «USB 10/100/1000 LAN»; en Linux, `eth0`, `enp…` o `eno…`.
2. Anota la velocidad: `LinkSpeed` en Windows, la línea `Active` en macOS y el número en Mbps que muestra el archivo `speed` en Linux (`1000` es 1 Gbps; `-1` quiere decir sin cable).
3. Si puedes, cambia el cable a otro puerto de la ONT y vuelve a mirar.

**Qué observar:** con un puerto GE y un buen cable verás 1 Gbps (o `1000`). Si ves 100 Mbps, el límite está en el cable o en el puerto, no en la fibra: un plan de 500 Mbps se va a medir en menos de 100 por ese cable, y ningún cambio en la red del operador lo arregla. Los adaptadores virtuales (VPN, máquinas virtuales) pueden mostrar velocidades raras, como 100 Gbps: no son cables reales.

**El puerto de teléfono** usa el conector **RJ11**, el angosto del teléfono fijo de siempre, y la ONT lo rotula TEL, PHONE o **POTS** (*Plain Old Telephone Service*, el servicio telefónico tradicional). A ese puerto se conecta un teléfono común. Adentro, la ONT hace dos trabajos que antes hacía la central: le da al teléfono la corriente, el tono y el timbre, y convierte la voz en paquetes que viajan por la red, registrándose en la plataforma de voz del operador con **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión). El capítulo 7 cuenta cómo se arma esa línea.

**El puerto USB** sirve para enchufar un disco o una impresora y compartirlos en la red de la casa. En muchas redes queda sin uso; en otras, el operador lo apaga por seguridad.

**La salida de TV** solo aparece en las ONT que reciben la tercera luz, la de 1550 nm con los canales de televisión, que el capítulo 1 llamó superposición de RF. Es un conector coaxial de rosca, el **conector F**, que va al televisor con el mismo cable de la TV por cable de toda la vida.

Y dos botones que conviene conocer: el de **WPS** (*Wi-Fi Protected Setup*, configuración protegida de Wi-Fi), que deja conectar un equipo al Wi-Fi sin escribir la clave, y el de **reinicio a valores de fábrica** (*reset*), hundido para que haga falta un clip. Ese segundo botón tiene su advertencia al final del capítulo.

## La fuente de energía y por qué sin luz en casa no hay servicio

La ONT se alimenta con un adaptador de pared, como el de una laptop, que convierte la corriente de la casa en corriente continua de **12 V** (voltios), la que pide la mayoría de los modelos. Una ONT router con Wi-Fi gasta entre 10 y 20 **W** (vatios), algo menos que una lámpara de las antiguas, las 24 horas del día. Una ONT puente, menos de la mitad.

Aquí hay una diferencia con el teléfono de cobre que mucha gente no conoce. El teléfono fijo de antes recibía la energía **desde la central**, por el mismo par de cobre: si se cortaba la luz en la casa, el teléfono seguía funcionando, porque las baterías de la central lo mantenían vivo. **La fibra no lleva electricidad**: es vidrio. Toda la energía que necesita la ONT sale del enchufe de la casa. Por eso:

- **Un corte de luz en la casa corta todo**: Internet, el Wi-Fi y también el teléfono fijo, aunque la red del operador siga perfecta.
- **Cada casa necesita su respaldo, si lo quiere.** Algunos operadores ofrecen una **UPS** (*Uninterruptible Power Supply*, fuente de energía ininterrumpida) pequeña o una fuente con batería para la ONT, sobre todo a clientes que dependen del teléfono fijo, como personas mayores o alarmas.
- **El adaptador importa.** Uno de otro voltaje o con la polaridad cambiada puede dañar la ONT. El de repuesto tiene que ser el del modelo.

La ONT tiene una última defensa cuando se queda sin energía: alcanza a mandarle a la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, un mensaje corto que dice «me quedo sin energía», el **último aviso** (*dying gasp*). Con ese aviso la OLT puede distinguir una casa sin electricidad de una fibra cortada. Cómo funciona y cómo lo usa atención está en el capítulo 10.

## Las luces: encendido, PON, LOS, Internet, Wi-Fi y teléfono

> **Imagínalo así.** Piensa en el tablero de un auto. No te dice qué pieza del motor falló, pero sí en qué sistema mirar: la luz del aceite, la de la batería, la del freno. Un buen mecánico no empieza por desarmar el motor: empieza por preguntar qué luz se prendió. Las luces de la ONT son ese tablero, y cada una mira un tramo distinto del camino, desde el enchufe de la casa hasta el Wi-Fi.

Cada marca les pone nombres un poco distintos y algunas usan colores de más, pero casi todas las ONT tienen estas luces, y casi siempre en este orden, del enchufe hacia el Wi-Fi:

| Luz | Qué mira | Normal | Problema |
|---|---|---|---|
| **POWER** | La energía | Verde fija | Apagada: no llega energía (enchufe, adaptador, corte en la casa) |
| **PON** | La activación con la OLT | Fija | Parpadea por más de unos minutos: la OLT no la termina de aceptar. Apagada: no empezó |
| **LOS** (*Loss of Signal*, pérdida de señal) | La luz que llega por la fibra | **Apagada** | Roja, fija o parpadeando: no llega luz, o llega tan poca que no alcanza |
| **INTERNET** (o WAN) | La sesión de Internet | Encendida | Apagada con PON fija: la sesión no se abrió (clave, cuenta, pago) |
| **LAN** 1 a 4 | Cada puerto de red | Encendida si hay un cable con un equipo prendido; parpadea con tráfico | Apagada con un cable puesto: cable o equipo dañado |
| **WLAN** o **2.4G** y **5G** | Cada radio Wi-Fi | Encendida | Apagada: la radio está desactivada (botón, configuración) |
| **TEL** o **PHONE** | La línea de voz | Encendida | Apagada: la línea no se registró en la plataforma de voz |

La luz LOS es la única que funciona al revés: **apagada es buena noticia**. Es la que más confunde a los clientes y la que más información da por teléfono, porque separa de un solo golpe los problemas de la calle de todos los demás.

La luz PON también merece una nota. Mientras parpadea, la ONT está en medio de su **activación** (*activation*): escuchó la luz, se presentó con su número de serie y espera que la OLT la acepte. Ese proceso dura unos segundos. Si se queda parpadeando, la OLT no la está aceptando: el número de serie no está cargado, está mal escrito o la ONT es de otra variante. Los estados de la activación están en el capítulo 4, y las formas de identificarse, en el 5.

Las luces se encienden en un orden fijo cada vez que la ONT arranca, y ese orden es el mismo camino del capítulo 1 visto desde afuera de la caja.

*Diagrama: **El encendido, luz por luz.** Cinco participantes: la ONT de la casa, la OLT en la central, el **BNG** (*Broadband Network Gateway*, pasarela de banda ancha), que abre la sesión, la plataforma de voz y el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración); el tiempo corre hacia abajo, en unos dos minutos. A la izquierda de la ONT, la columna de luces que se van encendiendo. En el arranque (①), POWER se enciende y la ONT carga su software. En la activación (② a ④), la ONT oye la luz de la OLT, LOS se apaga, PON parpadea mientras se presenta y queda fija cuando la OLT la acepta y la configura. En la sesión (⑤ y ⑥), la ONT pide entrar a Internet y el BNG la acepta: se enciende INTERNET. En los servicios (⑦ a ⑩), la línea de voz se registra y se enciende TEL; la ONT llama al ACS, recibe el nombre y la clave del Wi-Fi y se encienden las luces de las radios. Las flechas verdes van por dentro de la fibra; las azules, por la red IP; las rosadas son de aplicación. A la derecha, la luz que delata cada fase si se queda a medio camino.* ([ver el diagrama](https://aaramirez.github.io/ont/02-por-dentro.html#02-diagrama-4))

Saber en qué paso se quedó el encendido es saber qué tramo falla. Esa es la lógica del árbol de la figura siguiente y del laboratorio: preguntar las luces en orden, del enchufe hacia el Wi-Fi, y detenerse en la primera que está mal.

*Diagrama: **Leer las luces en orden.** Un árbol de decisiones de izquierda a derecha. Primera pregunta: ¿POWER encendida? Si no, el problema es la energía de la casa. Segunda: ¿LOS en rojo? Si sí, no llega luz: el problema es la fibra, casi siempre con visita. Tercera: ¿PON fija? Si no, la luz llega pero la OLT no terminó la activación. Cuarta: ¿INTERNET encendida? Si no, el problema está en la sesión o en la cuenta, y se ve sin visita. Quinta: ¿Wi-Fi y teléfono encendidos? Si alguna no, es ese servicio; si todo está bien, el problema está dentro de la casa. De izquierda a derecha, el problema se acerca al cliente y la visita se vuelve menos necesaria.* ([ver el diagrama](https://aaramirez.github.io/ont/02-por-dentro.html#02-diagrama-5))

> **Laboratorio interactivo: Las luces de la ONT**
>
> Haz clic en cada luz para cambiar su estado (apagada, encendida o parpadeando) y mira qué significa la combinación, qué tramo del camino señala y qué conviene hacer. Empieza con «Todo normal». Después prueba el caso de Carmen: LOS en rojo. Luego deja LOS apagada y pon PON a parpadear. Fíjate en las combinaciones que el laboratorio marca como imposibles: también dicen algo.
>
> O haz clic en cada luz para cambiar su estado.
>
> Se usa en la página: https://aaramirez.github.io/ont/02-por-dentro.html#02-lab-1

> **En la práctica.** En atención, la pregunta por las luces se hace con nombres, no con colores: «¿La luz que dice LOS está prendida?» funciona mejor que «¿hay alguna luz roja?», porque en algunos modelos la luz de Internet también se pone roja cuando falla la sesión. Y conviene preguntar **antes** de pedir un reinicio: al reiniciar, todas las luces se apagan y vuelven a pasar por el arranque, y durante un par de minutos el cliente describe un estado que no es el de la falla.

## El chip óptico, el procesador y la radio Wi-Fi

Si se abre la caja (algo que nadie debería hacer con una ONT de un cliente), adentro hay una sola placa con tres piezas grandes y varias chicas.

**El módulo óptico.** Junto al puerto PON hay un cilindro metálico del tamaño de un dedal: el **BOSA** (*Bi-directional Optical Sub-Assembly*, subconjunto óptico bidireccional). Es la parte que habla luz, y tiene tres piezas en una:

- Un **filtro** que separa los colores: deja pasar la luz de bajada de 1490 nm hacia el receptor y manda la de subida, de 1310 nm, hacia la fibra. Las ONT GPON actuales traen además un filtro que bloquea los colores de otras variantes, para poder convivir en la misma fibra con XGS-PON.
- Un **fotodiodo** (*photodiode*), el receptor, que convierte la luz en corriente eléctrica.
- Un **láser** (*laser*), el transmisor de la subida. No es un láser cualquiera: tiene que encenderse y apagarse en microsegundos, porque solo puede emitir en su turno. Ese modo de trabajo se llama **ráfaga** (*burst mode*), y es la pieza más delicada de una ONT barata.

El módulo óptico también se mide a sí mismo: la luz que recibe, la que emite, su temperatura y su voltaje. La OLT le pide esos números por su canal de gestión y los guarda, y así atención puede ver la potencia de la casa de Carmen sin pedirle nada. El capítulo 10 enseña a leerlos.

**El chip principal.** Casi todo lo demás vive en un solo chip, un **SoC** (*System on a Chip*, sistema en un chip), que junta en una pieza lo que antes eran varias:

- **La parte PON**, que arma y desarma las tramas de la fibra, respeta los turnos de subida y descifra la bajada que le corresponde.
- **El procesador** (*CPU*, *Central Processing Unit*, unidad central de procesamiento), que corre el **firmware**, el software interno del equipo: el router, el cortafuegos, la página de configuración, la conversación con la OLT por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), que es el capítulo 6, y la conversación con el ACS por **TR-069**, la norma del **Broadband Forum** para gestionar equipos a distancia.
- **El conmutador** (*switch*), que reparte el tráfico entre los puertos de red.
- **La voz**: el circuito que convierte la señal del teléfono en paquetes y viceversa.

Los chips de las ONT los fabrican unas pocas empresas de semiconductores, y muchas marcas de ONT usan el mismo chip por dentro. Eso tiene una consecuencia que el capítulo 3 retoma: dos ONT de marcas distintas pueden comportarse igual porque comparten el chip, y dos del mismo fabricante pueden comportarse distinto porque cambió el firmware.

**La memoria.** Una memoria **flash** guarda el firmware y la configuración aunque se corte la energía. Casi todas las ONT guardan **dos copias del firmware**: la que está en uso y la anterior, o la nueva que se está descargando. Si una actualización sale mal, la ONT vuelve a arrancar con la copia buena. Cómo se actualizan miles de ONT a la vez es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html).

**La radio Wi-Fi.** Uno o dos chips más, con sus antenas, internas o externas, una radio por cada banda: 2,4 GHz y 5 GHz, y 6 GHz en los modelos más nuevos. La radio es la pieza que más define la experiencia del cliente y la que más cambia entre modelos: la misma fibra con dos radios distintas entrega velocidades muy diferentes en el living. El capítulo 8 la estudia a fondo.

*Diagrama: **La ONT por dentro.** De izquierda a derecha: la fibra entra al módulo óptico (BOSA), con su filtro que separa los colores, su fotodiodo que recibe la bajada de 1490 nm y su láser que emite la subida de 1310 nm. El módulo se conecta al chip principal (SoC), que reúne la parte PON con los turnos y el cifrado, el procesador con el router, OMCI y TR-069, el conmutador de los puertos de red y la voz. Debajo, la memoria flash con dos copias del firmware. A la derecha, lo que da hacia la casa: los puertos de red, las radios Wi-Fi con sus antenas, el circuito de línea que hace sonar el teléfono y el USB. Abajo, la fuente de 12 V, que alimenta todo, y un condensador que guarda la carga justa para el último aviso.* ([ver el diagrama](https://aaramirez.github.io/ont/02-por-dentro.html#02-diagrama-3))

### Práctica (en la terminal): Mira la radio que te conecta

Vas a ver qué norma de Wi-Fi, qué banda y qué canal está usando tu computadora para hablar con la radio de tu ONT o tu router. Solo se lee.

```
# Windows
netsh wlan show interfaces

# macOS
system_profiler SPAirPortDataType

# Linux
nmcli -f IN-USE,SSID,CHAN,RATE,SIGNAL dev wifi
```

1. Busca el **tipo de radio** (Windows: «Tipo de radio»; macOS: *PHY Mode*), que dice la norma: 802.11n es Wi-Fi 4; 802.11ac, Wi-Fi 5; 802.11ax, Wi-Fi 6.
2. Anota la **banda** y el **canal**: los canales del 1 al 13 son de 2,4 GHz; del 36 en adelante, de 5 GHz.
3. Anota la **velocidad de recepción** o la tasa (*Rate*), en Mbps.
4. Si puedes, aléjate dos habitaciones de la ONT y vuelve a correr el comando.

**Qué observar:** la velocidad que muestra el comando es la del enlace de radio, no la del plan, y casi siempre es menor cuando hay paredes de por medio. Si te conectas en 2,4 GHz o con una norma vieja, es probable que el aire, y no la fibra, sea el límite. En Windows, si el comando dice que el servicio de Wi-Fi no se está ejecutando, la computadora no tiene radio Wi-Fi activa. El capítulo 8 explica por qué pasa todo esto.

## Lo que nunca hay que hacer: doblar la acometida o desconectar la fibra

Casi todo lo que puede salir mal dentro de la caja se arregla por la red: un reinicio, un cambio de configuración, una actualización. Hay dos cosas que no, porque rompen el único tramo que no se ve desde la central.

**Doblar la fibra.** La luz viaja dentro del vidrio rebotando en sus paredes. Si la fibra se dobla demasiado cerrado, parte de la luz deja de rebotar y se escapa por la curva. La fibra de las acometidas modernas está hecha para tolerar curvas: la más común, la **G.657.A2** de la UIT-T, aguanta vueltas de 7,5 mm de radio perdiendo poco. Pero una puerta que aprieta el latiguillo, un mueble empujado contra la pared o una grapa clavada sobre el cable pasan ese límite fácil. Lo peor es que la falla no siempre es total: la luz baja un poco, la ONT queda en el borde de su rango (−27 dBm en una ONT GPON clase B+) y el servicio se corta cuando hace frío o cuando alguien mueve el mueble. Cuánto se pierde en cada curva lo calcula el capítulo [La luz en la fibra](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html) del curso «GPON».

**Desconectar la fibra «para probar».** Para el cliente, sacar y volver a poner un cable es el primer remedio. Con la fibra es al revés:

- **Cada desconexión ensucia.** La cara del conector queda al aire y junta polvo, y un conector sucio pierde luz o se raya al volver a entrar.
- **La ONT pierde la activación.** Sin luz, la OLT la marca como caída. Al reconectar vuelve a pasar por todos los estados del capítulo 4, y si en el medio alguien cambió algo en la OLT, puede no volver sola.
- **No hay nada que ganar.** Un reinicio se hace con el botón de encendido o desenchufando la energía, nunca desenchufando la fibra.

Y una tercera, de la misma familia: **no mirar el conector de frente.** La luz de la PON es infrarroja, invisible para el ojo, y la de una ONT es débil, pero la de la OLT y la de la TV en 1550 nm pueden no serlo. Que no se vea no quiere decir que esté apagada.

Hay un botón que también conviene no tocar sin que lo pida el operador: el de **valores de fábrica**. Borra la configuración que la ONT recibió del ACS, como el nombre y la clave del Wi-Fi, y en algunos modelos también la clave de la sesión de Internet. Casi siempre la red la vuelve a configurar sola, pero mientras tanto el cliente ve otro Wi-Fi y cree que algo se rompió. El capítulo 12 dice cuándo sí conviene.

> **Un caso real.** Un operador FTTH de la región revisó por qué tantas visitas por «Internet que se corta» terminaban con el técnico diciendo «no encontré nada». Al cruzar las potencias de la OLT con las órdenes de trabajo, encontró un patrón: casas que recibían bien durante el día y caían varios decibeles de noche o en invierno, siempre con la ONT detrás de un mueble o en un cajón. Eran latiguillos aplastados o enrollados en curvas cerradas. La solución no fue técnica sino de instalación: ONT en la pared, a la vista, con el latiguillo corto y sin rollos, y una pregunta nueva en el guion de atención: «¿Movieron algo cerca del cable blanco fino que llega al equipo?».

Volvamos a Carmen. La luz LOS en rojo con la PON apagada decía que la luz no llegaba a la casa. Lucía no pidió reiniciar: pidió que Carmen mirara el cable fino que sale del equipo hacia la pared. Estaba aplastado bajo la pata de un sillón que habían movido el fin de semana. Esa vez el técnico solo cambió un latiguillo; si la acometida hubiera estado dañada en la calle, la misma pregunta habría ahorrado una visita equivocada.

La idea con la que cierra este capítulo es la que usa todo el diagnóstico: **las luces de la ONT son el primer diagnóstico: dicen si el problema está en la fibra, en la sesión o en la casa.**

### Pruébate

- **¿Qué significa la luz LOS encendida en rojo y por qué no conviene pedir un reinicio?**
  Respuesta: Que no llega luz por la fibra, o llega tan poca que no alcanza. El problema está en el latiguillo, la roseta, la acometida o la calle, y reiniciar la ONT no cambia la luz que llega.
- **La PON parpadea desde hace diez minutos y LOS está apagada. ¿Qué tramo hay que revisar?**
  Respuesta: La activación con la OLT: la luz llega, pero la OLT no termina de aceptar la ONT. Suele ser un número de serie o un LOID que no está cargado o no coincide.
- **Un cliente con plan de 500 Mbps mide 94 Mbps por cable. ¿Qué dos cosas de la ONT o la casa conviene revisar?**
  Respuesta: Que el puerto sea GE (de 1 Gbps) y no FE (de 100 Mbps), y que el cable esté sano y sea de categoría 5e o superior.
- **¿Por qué un corte de luz en la casa deja sin teléfono fijo a un cliente de fibra, si con el cobre no pasaba?**
  Respuesta: Porque la fibra no lleva electricidad: la ONT se alimenta del enchufe de la casa. Con el cobre, la energía del teléfono venía de la central.
- **¿Para qué sirve que la ONT guarde dos copias del firmware?**
  Respuesta: Para que, si una actualización sale mal, pueda arrancar con la copia anterior en lugar de quedar inutilizada.
- **¿Por qué el láser de una ONT trabaja en «ráfaga»?**
  Respuesta: Porque comparte la fibra de subida con las demás ONT del puerto y solo puede emitir en los turnos que le asigna la OLT: tiene que encenderse y apagarse muy rápido.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un fotodiodo PIN y uno APD, y por qué los receptores más sensibles usan el segundo?
   Pista: busca «PIN vs APD photodiode sensitivity».
2. ¿Qué es la autonegociación de Ethernet y por qué un cable con un par dañado termina en 100 Mbps en lugar de no funcionar?
   Pista: busca «Ethernet autonegotiation 100BASE-TX two pairs».
3. ¿Qué es un láser DFB y por qué se usa en las ONT en lugar de uno Fabry-Perot?
   Pista: busca «DFB vs Fabry-Perot laser».
4. ¿Qué clases de seguridad láser existen y en cuál cae un equipo de fibra para el hogar?
   Pista: busca «IEC 60825-1 clases láser».
5. ¿Por qué el botón WPS se considera inseguro en muchos equipos y qué ataque lo aprovecha?
   Pista: busca «WPS PIN brute force».

### Para saber más

- [La luz en la fibra: conectores APC y curvas, del curso GPON](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Recomendación UIT-T G.984.2: la capa física de GPON (inglés)](https://www.itu.int/rec/T-REC-G.984.2) · norma
- [Conectores de fibra óptica, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Optical_fiber_connector) · referencia

---

# Una ONT para cada red: variantes, marcas e interoperabilidad

*Dos cajas que dicen «GPON» en la etiqueta no siempre se entienden con la misma OLT. Este capítulo explica por qué la variante tiene que coincidir, dónde se esconden las diferencias entre marcas y cómo un operador prueba una ONT antes de comprar miles.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html.

En Fibra Ejemplo hay una reunión de compras. Para la segunda etapa de Las Acacias hacen falta unas 300 ONT más, y llegaron tres ofertas. La de la marca que ya funciona en toda la red, la de siempre. La de una segunda marca conocida, un 15 % más barata. Y la de un fabricante nuevo, casi a mitad de precio, con una hoja de datos que dice, en letras grandes, «GPON, compatible con UIT-T G.984 y G.988».

El área de finanzas pregunta lo obvio: si las tres cumplen la misma norma, ¿por qué no comprar la más barata? Del otro lado de la mesa, el jefe de la red de acceso cuenta que el año pasado una ONT «compatible» se activaba bien, daba Internet y dejaba sin teléfono a todos los clientes que la tenían. Nadie había mentido: la ONT cumplía la norma. Pero cumplir la norma no alcanzó.

Este capítulo explica esa paradoja. Primero, la condición mínima: que la ONT sea de la misma variante que el puerto de la central. Después, dónde aparecen las diferencias entre marcas que cumplen el mismo estándar, qué pasa cuando una ONT de una marca se conecta a la OLT de otra, cómo se prueba un modelo antes de comprar miles y si conviene tener una marca o varias.

## La variante tiene que coincidir: GPON, XGS-PON y combo

La **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibras y divisores que reparte una fibra de la central entre muchas casas, no es una sola tecnología: es una familia. Las dos variantes que más se instalan en la región las escribe la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones):

- **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), la norma G.984: unos 2,5 Gbps (gigabits por segundo) de bajada y 1,25 de subida por puerto, compartidos. Baja con luz de 1490 nm (nanómetros) y sube con luz de 1310 nm.
- **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica con capacidad de 10 gigabits), la norma G.9807.1: 10 Gbps en cada sentido. Baja en 1577 nm y sube en 1270 nm.

Cada variante tiene su par de colores de luz, su velocidad y su forma de armar las tramas. Una **ONT** (*Optical Network Terminal*, terminal de red óptica) GPON tiene un receptor que escucha 1490 nm y un láser que emite en 1310: si se conecta a un puerto XGS-PON, no oye nada que entienda y nadie la oye a ella. Al revés pasa lo mismo. **La variante de la ONT tiene que coincidir con la del puerto de la OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central.

Hay tres casos que conviene conocer, porque son los que generan llamadas:

- **El puerto combo** (*combo PON*). Algunos puertos de OLT traen en el mismo módulo un láser GPON y uno XGS-PON, con un pequeño combinador que junta los cuatro colores en la misma fibra. A un puerto combo se le pueden conectar ONT de las dos variantes a la vez, y cada una habla con la mitad del puerto que le corresponde. Es la forma más común de pasar un barrio a XGS-PON sin cambiar todas las ONT de golpe. Cómo se configura es del curso [OLT](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html).
- **XG-PON en un puerto XGS-PON.** XG-PON, la G.987, es la versión asimétrica de 10 Gbps que la precedió. Usa los mismos colores que XGS-PON, y muchos puertos XGS-PON la atienden, cada una a su velocidad.
- **EPON en un puerto GPON.** **EPON** (*Ethernet PON*, PON Ethernet) es la familia del **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), muy usada en Asia. Usa los mismos colores que GPON, pero arma las tramas y reparte los turnos de otra manera. La ONT oye la luz, pero no entiende lo que dice: nunca se activa. Es el error típico del cliente que compra una ONT «de fibra» en una tienda en línea.

*Diagrama: **¿Qué ONT funciona en qué puerto?** Una tabla con las ONT en las filas (GPON, XG-PON, XGS-PON y EPON) y los puertos de la OLT en las columnas (GPON, XGS-PON y combo). Cada celda dice si se activa (verde), si funciona a menor velocidad (naranja) o si no se activa nunca (rojo), y por qué: otros colores de luz o el mismo color con otro idioma. A la derecha, la regla que resume todo: primero la variante, después la marca.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-1))

Qué fija cada norma, por qué tienen esos colores y cómo conviven en la misma fibra lo explica a fondo el curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/02-los-estandares.html), que además tiene un laboratorio para combinar variantes. Para este capítulo basta con la regla: **la variante es la primera condición, pero no la única.** Dos equipos de la misma variante pueden no entenderse, y eso ya no depende de la luz.

## Mismo estándar, distinta marca: dónde aparecen las diferencias

Una ONT GPON cumple, en realidad, tres capas de normas, y cada capa deja un margen distinto al fabricante.

**La capa física**, la G.984.2: los colores de luz, las potencias, la sensibilidad del receptor y las clases ópticas, como la **B+**, que pide que la ONT funcione con entre −8 y −27 dBm de luz recibida. Aquí casi no hay margen: los números son números, y una ONT que no los cumple no funciona con ninguna OLT. En la práctica, todas las marcas serias los cumplen.

**La capa de convergencia**, la G.984.3, define cómo se arman las tramas, cómo se reparten los turnos de subida, cómo se mide la distancia y cómo se presenta la ONT la primera vez, con su **número de serie** (*serial number*). Ese número tiene ocho bytes: los cuatro primeros son el **identificador del fabricante** (*Vendor ID*), cuatro letras, y los otros cuatro, el número del equipo. Esta capa también está muy cerrada, y por eso **casi cualquier ONT GPON llega a presentarse ante cualquier OLT GPON**: la OLT la ve aparecer en su lista de equipos nuevos, con su número de serie y su marca. Ese momento, que el capítulo 4 recorre paso a paso, rara vez falla entre marcas.

**La capa de gestión** es donde empiezan las diferencias. Una vez que la ONT está activada, la OLT tiene que configurarla por dentro: decirle qué canales crear para cada servicio, qué etiqueta de **VLAN** (*Virtual Local Area Network*, red de área local virtual) poner al tráfico de cada uno y qué hacer con la voz y la TV. Lo hace con **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), la norma G.988, que el capítulo 6 abre por dentro. Para entender el problema entre marcas basta con su idea central: OMCI es un **catálogo de piezas**. La norma define cientos de tipos de pieza, las **entidades gestionadas** (*managed entities*), y la OLT arma cada servicio pidiéndole a la ONT que cree ciertas piezas y las una entre sí.

El catálogo es enorme, y ahí se abre el margen:

- **Muchas piezas son opcionales.** Una ONT puede cumplir la norma sin tener todas, y una OLT puede armar el mismo servicio con distintas combinaciones de piezas. Si la OLT usa justo la combinación que la ONT no tiene, el servicio no se arma.
- **La norma deja lugar para piezas propias.** El catálogo reserva números para que cada fabricante defina piezas que solo entienden sus equipos. Una OLT que configura la voz con una pieza propia de su marca no puede hacer lo mismo con la ONT de otra marca.
- **Hay más de una forma de hacer algunas cosas.** La voz, por ejemplo, se puede configurar por OMCI o dejar que la ONT la reciba por otro camino, como el ACS. Si la OLT y la ONT eligen caminos distintos, ninguno de los dos la configura.
- **La norma cambia.** La G.988 se publicó en 2010 y desde entonces suma enmiendas que agregan piezas. Una ONT con firmware viejo puede no conocer piezas que una OLT nueva da por sentadas.

Y por encima de OMCI hay todavía más margen, porque hay partes que ninguna norma PON toca: la página de configuración de la ONT, el Wi-Fi, el modelo de datos que la ONT expone al **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) por **TR-069**, la norma del **Broadband Forum** para gestionar equipos a distancia, y la calidad del firmware en general. Cómo un ACS maneja modelos de varias marcas con un solo modelo de datos es tema del capítulo [Varias marcas, un modelo](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html) de «Gestión remota de equipos».

*Diagrama: **Lo que fija la norma y lo que elige el fabricante.** Cinco capas apiladas, de abajo hacia arriba: la física (G.984.2), la de convergencia (G.984.3), el núcleo de OMCI (G.988), las piezas opcionales y propias de OMCI, y los servicios de la casa (Wi-Fi, voz, página de configuración, TR-069). A la izquierda, una barra muestra cuánto margen deja cada capa al fabricante: casi nada abajo, mucho arriba. A la derecha, qué falla cuando las dos marcas no coinciden en esa capa: abajo, nada se activa; en el medio, el servicio queda a medias; arriba, el operador no puede gestionar la ONT a distancia.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-2))

Hay un detalle más que ayuda a entender por qué el precio no lo dice todo. Por dentro, la mayoría de las ONT usan chips de unos pocos fabricantes de semiconductores, como contó el capítulo 2, y cada chip viene con un firmware de referencia. Dos marcas distintas que usan el mismo chip y no tocaron mucho ese firmware se comportan casi igual. Una marca que reescribió su firmware puede ser mucho mejor o mucho peor. **La etiqueta de la caja no dice cuál es el caso: solo la prueba lo dice.**

## Interoperabilidad: la ONT de una marca en la OLT de otra

La **interoperabilidad** (*interoperability*) es la capacidad de dos equipos de distinto fabricante de trabajar juntos sin que nadie tenga que hacer nada especial. En PON se dice que una ONT «interopera» con una OLT cuando se activa, recibe toda su configuración y entrega todos los servicios del plan. Cuando una ONT de la marca C llega a una OLT de la marca A, pueden pasar tres cosas.

**No se activa.** La variante no coincide, o la OLT está configurada para aceptar solo ONT de su propia marca. Muchas OLT pueden filtrar por el identificador del fabricante del número de serie, y algunas traen ese filtro activado de fábrica o exigen un modo especial para equipos de terceros. La ONT aparece en la lista de equipos nuevos, pero la OLT se niega a autorizarla.

**Se activa a medias.** Es el caso más engañoso, porque desde la central todo parece bien: la ONT está en línea, con buena potencia y su número asignado. Pero algunos servicios no funcionan. La OLT le pidió por OMCI una pieza que la ONT no conoce, o una combinación que la ONT no admite, y la ONT contestó con un error. Según la marca de la OLT, ese error aparece como una alarma clara, como un aviso perdido entre cientos o no aparece. El cliente navega, pero no tiene teléfono, o no ve la TV, o el ACS nunca la encuentra porque nadie le configuró su canal de gestión.

**Se activa completa.** La ONT conoce todas las piezas que usa esa OLT, en la versión de firmware que tiene, para los servicios que ese operador vende. Fíjate en cuántas condiciones tiene esa frase: es una combinación concreta, no una propiedad de la ONT.

*Diagrama: **Una activación a medias.** Dos participantes: la OLT de la marca A en la central y una ONT de la marca C en la casa; el tiempo corre hacia abajo. En la activación (① a ③), todo sale bien porque lo fija la norma: la ONT se presenta con su número de serie, la OLT la autoriza y le asigna su número. En la configuración (④ a ⑨), la OLT le pide por OMCI la lista de piezas que tiene, la ONT la manda, y la OLT empieza a crear: el canal y la VLAN de Internet salen bien, pero cuando pide la pieza de voz propia de su marca, la ONT contesta «no conozco esa pieza». Al final (⑩), la ONT queda en línea con Internet y sin teléfono. A la derecha, las fases; abajo, lo que ve cada área: para la central, la ONT está activa; para el cliente, el teléfono no anda.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-3))

Pruébalo. Combina puertos, variantes y marcas, y mira hasta dónde llega cada pareja.

> **Laboratorio interactivo: ¿Se entienden?**
>
> Elige el puerto de la OLT y su marca, y una ONT con su variante y su marca. Mira hasta qué paso llega: la luz, la activación, la autorización, la configuración y cada servicio. Empieza con la pareja de siempre (marca A con marca A). Después cambia la ONT a la marca B y luego a la C, la del fabricante nuevo. Marca «Firmware homologado con esta OLT» y mira qué cambia. La tabla de abajo resume todas las combinaciones con la OLT que elegiste.
>
> Se usa en la página: https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-lab-1

Para no depender solo de la palabra de cada fabricante, la industria tiene pruebas comunes. El **Broadband Forum**, el consorcio de operadores y fabricantes de banda ancha, publica planes de prueba públicos: el **TR-255** describe cómo probar la interoperabilidad entre una OLT y una ONT GPON, y el **TR-247**, cómo comprobar que una ONT cumple lo que la norma le pide. Sobre ese último funciona el programa de certificación **BBF.247**: laboratorios independientes prueban cada modelo, con una versión de firmware dada, y el Broadband Forum publica la lista de los que pasaron. Una ONT certificada tiene mucho camino recorrido, pero la certificación prueba un conjunto común de funciones; las combinaciones exactas que usa cada operador se prueban en casa.

### Práctica (en el navegador): Mira cuánto ha crecido el catálogo de OMCI

Vas a ver en el sitio de la UIT cuántas versiones y enmiendas tiene la norma de OMCI. Abre la página de la [Recomendación G.988](https://www.itu.int/rec/T-REC-G.988), que se consulta gratis y sin registro.

1. Mira la lista de versiones: cuáles dicen «en vigor» (*In force*) y cuáles «reemplazada» (*Superseded*). La fecha va entre paréntesis como mes y año: (10/10) es octubre de 2010.
2. Cuenta cuántas enmiendas (*Amendment*) y correcciones (*Corrigendum*) aparecen, y anota la fecha de la primera versión y la de la última.
3. Abre el resumen (*Summary*) de la versión en vigor y busca las palabras *managed entity* y *vendor-specific*.

**Qué observar:** la norma se publicó hace más de quince años y sigue recibiendo enmiendas, cada una con piezas nuevas o cambios en las viejas. Una ONT fabricada hace cinco años conoce el catálogo de entonces; una OLT actualizada este año puede usar piezas que esa ONT nunca vio. Esa es una de las razones por las que la interoperabilidad se prueba por **versión de firmware**, no por modelo. Si la página de la UIT cambió de diseño, busca «G.988» en su buscador: el número no cambia.

## Homologar un modelo antes de comprar miles

> **Imagínalo así.** Piensa en un restaurante que quiere cambiar de proveedor de harina. La harina nueva dice «tipo 000», igual que la de siempre, y cuesta menos. Ningún cocinero sensato cambia los cien kilos de golpe: primero hace una tanda de pan, después prueba las pizzas, las tortas y las empanadas, porque cada receta exige algo distinto de la harina. Si las pizzas salen bien y las tortas no, la etiqueta «tipo 000» no le sirve de nada. Recién cuando todo el menú sale bien, compra la bolsa grande, y anota la marca y el lote.

**Homologar** (*to qualify* o *to certify*, en la jerga de compras) un modelo de ONT es comprobar, antes de comprarlo en cantidad, que funciona con la red, los sistemas y los servicios de ese operador. No reemplaza a la norma ni a la certificación BBF.247: las completa con las recetas propias. Un proceso típico tiene cinco pasos:

1. **Los requisitos.** El operador escribe qué necesita: la variante y la clase óptica, los puertos, la radio Wi-Fi, la voz, la TV, los métodos de autenticación que usa (capítulo 5), el modelo de datos para el ACS, la seguridad mínima del firmware y el soporte en el idioma y el país.
2. **Las muestras.** El fabricante entrega unas pocas unidades con una versión de firmware identificada.
3. **El laboratorio.** Las muestras se conectan a una OLT de cada marca y versión que tiene la red, con los mismos perfiles que usan los clientes, y se prueba todo: la activación con cada método de autenticación, cada servicio de cada plan, el cambio de plan de 200 a 500 Mbps, la llamada de voz, el cambio de canal de TV, el registro en el ACS, la actualización de firmware y su vuelta atrás, el reinicio a valores de fábrica, las alarmas (sin luz, sin energía) y la velocidad real del Wi-Fi. Cada falla vuelve al fabricante, que corrige y entrega otra versión de firmware, y la prueba se repite.
4. **El piloto.** Unas decenas o un par de cientos de ONT se instalan en casas reales, en una zona elegida, durante algunas semanas. Ahí aparece lo que el laboratorio no ve: temperaturas, cortes de luz, clientes reales, técnicos que la instalan por primera vez.
5. **La aprobación.** El modelo queda aprobado **con una versión de firmware concreta**, que se congela en el inventario y en el ACS. Desde ese momento, cada ONT nueva de ese modelo se actualiza a esa versión.

*Diagrama: **La homologación de un modelo.** Cuatro participantes: compras, el fabricante, el laboratorio del operador y la red real (el piloto); el tiempo corre hacia abajo, a lo largo de semanas o meses. En los requisitos (①), compras manda la lista de lo que el operador necesita. En las muestras (②), el fabricante entrega unidades con una versión de firmware identificada. En el laboratorio (③ a ⑤), las muestras se prueban contra cada OLT y cada servicio, las fallas vuelven al fabricante y llega una versión corregida; ese ciclo se repite hasta que todo pasa. En el piloto (⑥ y ⑦), unas pocas ONT van a casas reales y se miden. En la aprobación (⑧), el modelo queda aprobado con su versión de firmware congelada y compras puede pedir en cantidad. A la derecha, cuánto suele durar cada fase.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-4))

La homologación no termina nunca del todo. **Cada cambio en una de las dos puntas reabre la pregunta**: una versión de firmware nueva de la ONT, una actualización de software de la OLT, un perfil nuevo para un plan nuevo o un servicio nuevo, como la TV. Por eso los operadores medianos tienen una **matriz de compatibilidad**: una tabla con cada modelo de ONT, cada versión de firmware aprobada y cada OLT con su versión, y una marca en cada cruce probado. Antes de actualizar una OLT, se mira la matriz; antes de actualizar miles de ONT, también.

## Comprar una marca o varias: precio, riesgo y soporte

Con todo lo anterior, la pregunta de la reunión tiene una respuesta menos obvia que «la más barata». Conviene ponerla en una tabla:

|  | Una sola marca | Dos o tres marcas homologadas |
|---|---|---|
| **Precio por equipo** | El proveedor sabe que no hay alternativa: negocia desde arriba | La competencia baja el precio, a veces mucho |
| **Riesgo de abastecimiento** | Si el proveedor no entrega (falta de chips, problemas de importación), se detienen las altas | Si uno falla, se compra al otro |
| **Riesgo técnico** | Una falla de firmware o una vulnerabilidad afecta a toda la red a la vez | Una falla afecta a una parte de la red |
| **Interoperabilidad** | Casi nula como problema, si la OLT es de la misma marca | Hay que homologar cada modelo y mantener la matriz |
| **Soporte y operación** | Un solo manual, un solo menú, un solo repuesto | Más capacitación, más repuestos, más perfiles en el ACS |
| **Atención al cliente** | Un solo guion de luces y de pasos | Un guion por marca, porque las luces y las páginas cambian |

En la región, la mayoría de los operadores que superan cierto tamaño terminan con **dos o tres marcas de ONT**: la que viene con la OLT, que casi siempre funciona mejor con ella, y una o dos homologadas que bajan el precio y el riesgo. Las marcas que se ven en las licitaciones de la región van desde los grandes fabricantes que también hacen OLT, como Huawei, ZTE, Nokia o FiberHome, hasta fabricantes que solo hacen equipos para la casa, como TP-Link, Zyxel o Sagemcom, entre muchos otros; se nombran solo como ejemplos públicos del mercado, y ninguno es una recomendación.

El costo que más se olvida es el de **la operación**, no el del equipo. Una ONT 30 % más barata que genera, por un problema de firmware, una llamada más por cada diez clientes al año puede salir mucho más cara que la de siempre: cada llamada cuesta minutos de un agente, y cada visita, horas de un técnico y una camioneta. Por eso las áreas que deberían estar en la reunión de compras no son solo compras y finanzas: también atención, campo y la gente que administra el ACS.

> **Un caso real.** Un operador FTTH de la región compró un lote grande de ONT de una marca nueva, más barata, que había pasado las pruebas de laboratorio con Internet y Wi-Fi. La voz no se había probado a fondo, porque en ese momento pocos clientes la tenían. Meses después, una campaña comercial sumó teléfono fijo a miles de planes, y las ONT nuevas empezaron a perder el registro de la línea cada pocas horas. El fabricante corrigió el firmware, pero hubo que actualizar todas las ONT a distancia y atender miles de llamadas mientras tanto. Desde entonces, ese operador no aprueba un modelo sin probar **todos** los servicios que vende, aunque hoy los usen pocos clientes, y vuelve a homologar cada vez que lanza un servicio nuevo.

> **En la práctica.** Cuando un técnico o un agente ve una ONT «activa» que no entrega un servicio, la primera pregunta útil es **qué modelo y qué versión de firmware tiene**, y si esa combinación está en la matriz de compatibilidad con esa OLT. Si no está, el problema no se resuelve reiniciando: se resuelve cambiando la ONT por un modelo aprobado o actualizando el firmware a la versión aprobada. Y un consejo para ventas: si un cliente quiere usar su propia ONT, comprada por su cuenta, la respuesta honesta es que puede funcionar a medias o no funcionar, aunque diga GPON en la caja.

Volvamos a la reunión de Fibra Ejemplo. La decisión fue mandar a homologar la segunda marca, con todos los servicios del catálogo, y pedirle al fabricante nuevo una certificación BBF.247 y una versión de firmware probada contra la OLT de la central Norte antes de seguir hablando de precio. Las primeras 300 ONT de la segunda etapa serán de la marca de siempre; las siguientes, si la prueba sale bien, de las dos.

La idea con la que cierra este capítulo es la que debería estar en cada licitación: **que dos equipos digan el mismo estándar no basta: se prueba la pareja antes de instalar miles.**

### Pruébate

- **¿Por qué una ONT GPON no funciona en un puerto XGS-PON?**
  Respuesta: Porque usan colores de luz distintos (GPON baja en 1490 y sube en 1310 nm; XGS-PON, en 1577 y 1270 nm), otra velocidad y otra norma: la ONT no oye la luz del puerto ni el puerto la oye a ella.
- **¿Qué es un puerto combo y para qué lo usa un operador?**
  Respuesta: Un puerto de OLT con un láser GPON y uno XGS-PON en el mismo módulo, que atiende a las ONT de las dos variantes en la misma fibra. Sirve para pasar un barrio a XGS-PON sin cambiar todas las ONT a la vez.
- **Una ONT de otra marca aparece en la lista de equipos nuevos de la OLT. ¿Qué capas de la norma ya funcionaron y cuál falta probar?**
  Respuesta: Funcionaron la física y la de convergencia: la ONT oyó la luz y se presentó con su número de serie. Falta la de gestión: que la OLT pueda configurarla por OMCI con las piezas que usa para cada servicio.
- **¿Por qué una ONT puede quedar «activa» y sin teléfono?**
  Respuesta: Porque la activación la fija la norma, pero la configuración de la voz puede usar piezas opcionales o propias de la marca de la OLT que la ONT no conoce. La ONT rechaza esa parte y el resto funciona.
- **¿Por qué se homologa un modelo con una versión de firmware concreta y no solo el modelo?**
  Respuesta: Porque el comportamiento de la ONT, incluidas las piezas de OMCI que conoce, depende de su firmware. Otra versión del mismo modelo puede comportarse distinto.
- **Da una ventaja y un costo de tener dos marcas de ONT.**
  Respuesta: Ventaja: mejor precio por competencia y menos riesgo de abastecimiento o de una falla que afecte a toda la red. Costo: hay que homologar cada modelo, mantener la matriz de compatibilidad y capacitar a atención y campo en las dos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un MIB y por qué la OLT le pide a la ONT que se lo «suba» antes de configurarla?
   Pista: busca «OMCI MIB upload».
2. ¿Qué es OpenOMCI y qué intenta resolver el proyecto VOLTHA con las ONT de distintas marcas?
   Pista: busca «VOLTHA OpenOMCI».
3. ¿Qué es una «ONU de terceros» (*third-party ONU*) y cómo la tratan los modos de interoperabilidad de algunas OLT?
   Pista: busca «OLT interoperability mode third party ONU».
4. ¿Qué es un *plugfest* y quién los organiza en la industria de banda ancha?
   Pista: busca «Broadband Forum plugfest».
5. ¿Qué diferencia hay entre la conformidad (*conformance*) y la interoperabilidad (*interoperability*) en una prueba de equipos?
   Pista: busca «conformance testing vs interoperability testing».

### Para saber más

- [GPON, XGS-PON y la familia PON, capítulo 2 del curso GPON](https://aaramirez.github.io/gpon/02-los-estandares.html) · lectura
- [Recomendación UIT-T G.988: OMCI (inglés)](https://www.itu.int/rec/T-REC-G.988) · norma
- [Programa de certificación BBF.247 de ONT (Broadband Forum, inglés)](https://www.broadband-forum.org/testing-and-certification-programs/bbf-247-gpon-onu-certification) · referencia
- [TR-255: plan de pruebas de interoperabilidad GPON (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-255-1-0-0.pdf) · norma
- [Varias marcas, un modelo, capítulo 6 de Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html) · lectura

---

# La activación: de la caja cerrada al equipo en línea

*Entre que el técnico enchufa la ONT y que la luz PON queda fija pasan unos segundos con reglas muy precisas: la ONT escucha, se presenta, recibe un número, deja que le midan la distancia y recién entonces habla. Este capítulo recorre esos estados uno por uno y enseña a leer en cuál se quedó una ONT que no levanta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/04-activacion.html.

Es viernes, diez y cinco de la mañana, en la casa 214 del barrio Las Acacias. Jorge, el técnico de Fibra Ejemplo, ya fijó la ONT en la pared del pasillo, conectó el latiguillo verde a la roseta y enchufó la fuente. Carmen mira la caja: se prende la luz de encendido, la luz PON empieza a parpadear y, unos segundos después, queda fija. «¿Ya está?», pregunta. Jorge dice que sí, que eso que parpadeaba era la ONT «presentándose».

En esos segundos pasó mucho. La ONT, que salió de fábrica sin saber nada de esta red, escuchó la luz que baja de la central, aprendió su ritmo, esperó a que la OLT preguntara por equipos nuevos, respondió con su número de serie, recibió un número propio dentro del puerto, dejó que la OLT le midiera la distancia y, recién entonces, quedó autorizada a hablar cuando le toque. Cada uno de esos pasos es un **estado** de la ONT, con nombre y número en la norma.

El capítulo 1 lo resumió en una flecha: «activación». Este capítulo la abre. Al final vas a poder mirar una luz que parpadea, o una pantalla del gestor que dice «O3», y saber en qué paso se quedó la ONT y a quién llamar.

## El primer día de trabajo

> **Imagínalo así.** Piensa en tu primer día en una empresa grande. Llegas a la recepción y lo primero es **ubicarte**: entender cómo funciona el edificio, cuándo abren los ascensores, dónde se forma la fila. Después **esperas a que pregunten** «¿quién es nuevo hoy?» y, cuando lo hacen, **te presentas** con tu documento. Recepción busca tu nombre en la lista, te da un **carné con un número**, que desde ese momento es como te llaman, y te asigna un **escritorio**: alguien mide cuánto tardas en llegar desde la puerta para saber a qué hora tienes que salir de casa y llegar justo a tiempo a las reuniones. Con el carné y el escritorio, ya **trabajas**. Si un día se corta la luz del edificio, te quedas quieto hasta que vuelva; si alguien de seguridad te dice «usted no puede entrar», te quedas en la recepción sin moverte.

La traducción a la PON es casi literal:

| En la empresa | En la PON |
|---|---|
| Ubicarte en el edificio | Escuchar la luz de bajada y sincronizarse con su ritmo |
| «¿Quién es nuevo hoy?» | La OLT abre un turno para equipos que todavía no tienen número |
| Presentarte con tu documento | La ONT responde con su número de serie |
| El carné con tu número | El **ONU-ID**, el número de la ONT dentro del puerto |
| Medir cuánto tardas en llegar | El **ranging**, la medición de la distancia |
| Trabajar | Estar en operación: subir datos en los turnos que la OLT asigna |
| Quedarte quieto si se corta la luz | Callarse si se pierde la señal |
| «Usted no puede entrar» | La OLT le ordena a la ONT dejar de transmitir |

Lo importante de la analogía es el orden: **nadie trabaja sin carné, y nadie recibe carné sin presentarse.** Una ONT que no completó un paso no puede pasar al siguiente, y por eso el paso en que se quedó es un diagnóstico.

## Los estados de la ONT, de O1 a O5

La recomendación **UIT-T G.984.3** de la **UIT** (Unión Internacional de Telecomunicaciones; en inglés, *International Telecommunication Union*, ITU), la que define cómo se habla dentro de una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits), describe la activación como una **máquina de estados** (*state machine*): una lista de situaciones posibles, en cada una de las cuales el equipo hace ciertas cosas y espera ciertos mensajes para pasar a la siguiente. La norma les dice ONU a estos equipos (*Optical Network Unit*, unidad de red óptica); como explicó el capítulo 1, aquí es lo mismo que ONT.

Son siete estados. Los cinco primeros son el camino normal; los dos últimos, las salidas de emergencia.

| Estado | Nombre en la norma | En palabras simples | La luz PON, en la mayoría de las ONT |
|---|---|---|---|
| **O1** | *Initial* (inicial) | Encendida, pero sin ver la luz de la central o sin entenderla todavía | Apagada (y LOS roja si no llega luz) |
| **O2** | *Standby* (en espera) | Ya entiende la bajada; espera los datos generales para poder hablar | Parpadea |
| **O3** | *Serial Number* (número de serie) | Esperando que pregunten «¿quién es nuevo?» para presentarse | Parpadea |
| **O4** | *Ranging* (medición de distancia) | Ya tiene número; la OLT le está midiendo la distancia | Parpadea |
| **O5** | *Operation* (operación) | En servicio: sube datos en sus turnos | Fija |
| **O6** | *POPUP* (de vuelta) | Estaba en servicio, perdió la señal y espera que vuelva | Apagada o parpadeando |
| **O7** | *Emergency Stop* (parada de emergencia) | La OLT le ordenó callarse y no hablar más | Apagada o parpadeando |

Dos aclaraciones. La primera: el comportamiento de las luces **no lo fija la norma** sino cada fabricante; la columna de la derecha es lo más común, y el capítulo 2 enseña a leerlas en detalle. La segunda: las variantes más nuevas, como **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), usan una máquina de estados muy parecida, con algunos estados fusionados o agregados; la idea, y el orden, son los mismos.

*Diagrama: **La máquina de estados de la ONT.** Cinco cajas en fila, de izquierda a derecha, forman el camino normal: O1 inicial, O2 en espera, O3 número de serie, O4 medición de distancia y O5 operación, esta última resaltada en verde. Sobre cada flecha, lo que hace avanzar a la ONT: ver la bajada y sincronizarse, recibir los datos generales, recibir su número (ONU-ID) y recibir su retardo. Debajo, los dos estados de emergencia: O6, al que se cae desde O5 si se pierde la señal y del que se vuelve a O4 o a O5 cuando la luz regresa, o a O1 si tarda demasiado; y O7, al que la OLT puede mandar a la ONT desde cualquier estado con una orden de parada, y del que solo sale con otra orden de la OLT. La flecha gris punteada que vuelve hacia atrás desde O3 y O4 es el reloj de la activación: si la ONT no llega a operación a tiempo, empieza de nuevo.* ([ver el diagrama](https://aaramirez.github.io/ont/04-activacion.html#04-diagrama-1))

La regla que ordena todo es simple: **en O1 y O2 la ONT solo escucha; desde O3 habla, pero solo cuando la OLT se lo pide; en O5 habla en sus turnos.** Una ONT que transmitiera por su cuenta antes de tener número y distancia pisaría a las vecinas del puerto, y por eso la norma la tiene callada hasta el final.

## Escuchar la luz y sincronizarse

Cuando Jorge enchufa la fuente, la ONT arranca su procesador, carga su **firmware** (el software interno del equipo) y entra en **O1**. Lo primero que necesita es la luz de bajada, la de 1490 nm que la OLT manda a todas las casas del puerto.

Si la luz no llega, o llega tan débil que el receptor no la distingue del ruido, la ONT se queda en O1 con su alarma **LOS** (*Loss of Signal*, pérdida de señal) encendida. En la caja, eso suele ser la luz roja que dice LOS. Para una ONT GPON de clase B+, la luz que llega tiene que estar entre −8 y −27 **dBm** (decibeles referidos a un milivatio, la unidad en que se mide la potencia óptica), según la recomendación G.984.2; en Las Acacias, la casa más lejana recibe unos −21,6 dBm y la de Carmen, −21,4, con margen. El capítulo 10 trata esos números a fondo.

Si la luz llega bien, falta entenderla. La bajada de GPON es una sucesión continua de **tramas** (*frames*), paquetes de tamaño fijo que salen uno detrás de otro cada 125 microsegundos. Cada trama empieza con un patrón fijo de sincronización, siempre el mismo, que hace de campanada: la ONT lo busca en el chorro de bits y, cuando lo encuentra varias veces seguidas en el lugar esperado, sabe dónde empieza cada trama. Mientras no lo logre, tiene otra alarma, **LOF** (*Loss of Frame*, pérdida de trama): la luz llega, pero el ritmo no se entiende. Cómo es esa trama por dentro lo cuenta el capítulo 7 del curso de GPON, [La bajada](https://aaramirez.github.io/gpon/07-la-bajada.html).

Con la trama sincronizada, la ONT pasa a **O2**, en espera. Ya puede leer los mensajes que manda la OLT, pero todavía no sabe cómo hablar: le faltan los datos generales del puerto. Esos datos llegan por el canal de control básico de la PON, **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física): pequeños mensajes de 13 bytes que viajan dentro de cada trama, dirigidos a una ONT o a todas. El mensaje que la ONT espera en O2 se llama `Upstream_Overhead` y dice, para todo el puerto, cómo tiene que armar cada ráfaga de subida (cuántos bits de preámbulo poner antes de los datos, qué patrón de inicio usar) y con qué potencia transmitir. Lo manda la OLT de vez en cuando, para todas. Cuando la ONT lo recibe, pasa a **O3**.

### Práctica (en el navegador): Los estados en la norma

Vas a buscar en la norma pública la máquina de estados que cuenta este capítulo. Las recomendaciones de la UIT-T se descargan gratis, sin registro.

1. Abre [la página de la Recomendación UIT-T G.984.3](https://www.itu.int/rec/T-REC-G.984.3) y descarga la versión vigente en PDF (en inglés).
2. Busca (Ctrl+F) la palabra `Standby` y llega a la sección sobre la activación de la ONU (*ONU activation*). Busca la figura con el diagrama de estados y la tabla de transiciones.
3. Ubica los siete estados (O1 a O7) y, para cada flecha, el mensaje o el evento que la provoca. Busca también los temporizadores `TO1` y `TO2`.
4. Busca el mensaje `Upstream_Overhead` en la lista de mensajes PLOAM y mira qué campos trae.

**Qué observar:** el diagrama de la norma es el mismo de este capítulo, con más detalle: cada flecha tiene su mensaje PLOAM (`Upstream_Overhead`, `Assign_ONU-ID`, `Ranging_Time`, `Deactivate_ONU-ID`, `Disable_Serial_Number`) o un evento como la pérdida de señal. Verás que la norma dice «ONU» donde aquí decimos ONT y que describe qué hace cada estado, pero no qué luces encender: eso lo decide cada fabricante. Según la versión del documento, la numeración de las secciones cambia; si no encuentras la figura, busca `O5` u `Operation state`.

## Presentarse con el número de serie

En **O3** la ONT ya sabe hablar, pero no tiene permiso: no tiene número dentro del puerto ni turnos propios. Lo que hace es esperar una invitación.

Cada cierto tiempo, la OLT abre en la subida un turno especial, «para cualquier equipo que todavía no tenga número». Durante ese turno, que el curso de GPON llama **ventana de silencio** (*quiet window*), las ONT que ya están en servicio no transmiten, para que la respuesta de un equipo nuevo no choque con nada. La ONT en O3 aprovecha la ventana y manda su presentación: un mensaje PLOAM `Serial_Number_ONU` con su **número de serie** (*serial number*), el código de ocho bytes que le grabó el fabricante.

Ese número tiene dos partes: cuatro letras que identifican al fabricante (el *Vendor ID*) y ocho dígitos **hexadecimales** (que cuentan del 0 al 9 y de la A a la F) propios de cada equipo. La ONT de Carmen, de la marca A del capítulo 3, es la `EJMP0002D214`: `EJMP` es el identificador inventado de esa marca y `0002D214`, el equipo. Cómo se lee el número en las dos formas que muestran las OLT, con letras o todo en hexadecimal, lo explica el capítulo 9 del curso [OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html).

Un detalle ingenioso: si dos ONT nuevas del mismo puerto se encienden a la vez (Jorge y otro técnico trabajando en la misma manzana), sus presentaciones podrían caer juntas en la ventana y taparse. Para evitarlo, cada ONT espera **un tiempo al azar** antes de contestar. Si igual chocan, ninguna recibe respuesta y las dos vuelven a intentar en la ventana siguiente, con otro azar. En unos pocos intentos, cada una queda sola.

## Recibir su identificador y medir la distancia

La OLT recibe el número de serie y decide qué hacer con él. Aquí entra la autorización, que es tema del capítulo 5: la OLT compara ese número con su lista de equipos autorizados en el puerto. En el camino feliz, `EJMP0002D214` está en la lista, porque la orden de instalación de Carmen lo cargó, y la OLT le asigna un número dentro del puerto con el mensaje PLOAM `Assign_ONU-ID`.

El **ONU-ID** (*ONU Identifier*, identificador de la ONU) es un número entre 0 y 253 que, desde ese momento, reemplaza al número de serie en todas las conversaciones del puerto: los mensajes de control dirigidos a esta ONT llevan ese número, y la OLT lo usa para darle turnos. A la ONT de Carmen, en el puerto 0/5/3 de la OLT de la central Norte, le toca el **5**: su dirección completa es 0/5/3/5 (marco, ranura, puerto y ONT, como en el curso de OLT). Con el número asignado, la ONT pasa a **O4**.

En **O4** la OLT le mide la distancia. No puede acelerar la luz de las casas lejanas, así que hace lo contrario: frena a las cercanas. Abre otra ventana de silencio, le pide a la ONT 5, por su número, que conteste, y mide cuánto tardó la respuesta en ir y volver. La casa de Carmen está a unos 4,1 km de fibra de la central; la luz tarda unos 41 microsegundos en el viaje de ida y vuelta. La OLT calcula entonces cuánto tiene que esperar esta ONT antes de hablar para que, desde la central, parezca estar a la misma distancia que todas las demás, y se lo manda en el mensaje PLOAM `Ranging_Time`. A esa espera se le llama **retardo de ecualización** (*equalization delay*); con el objetivo de 200 µs que usa el curso de GPON, a la casa de Carmen le tocan unos 159.

Por qué hace falta medir, cómo se calcula el retardo con precisión de centímetros y por qué hay casas que quedan fuera de alcance es tema del capítulo 9 del curso de GPON, [Ranging](https://aaramirez.github.io/gpon/09-ranging.html). Para la activación basta con una idea: **sin medición no hay turnos, y sin turnos la ONT no puede hablar.** Cuando la ONT recibe su retardo, lo aplica y pasa a **O5**: operación. La luz PON queda fija.

*Diagrama: **La activación de la ONT de la casa 214, mensaje por mensaje.** Dos participantes, la OLT en la central y la ONT de Carmen; el tiempo corre hacia abajo y a la izquierda está el estado en que se encuentra la ONT en cada momento. En la **escucha** (O1 → O2), la ONT recibe las tramas de bajada y se sincroniza con su patrón de inicio. En la **preparación** (① `Upstream_Overhead`, O2 → O3), la OLT le dice a todo el puerto cómo armar las ráfagas de subida. En la **presentación** (② turno abierto para equipos nuevos, ③ `Serial_Number_ONU` con `EJMP0002D214` tras una demora al azar, ④ `Assign_ONU-ID` con el número 5; O3 → O4). En la **medición** (⑤ pedido directo a la ONT 5, ⑥ respuesta medida en 41 µs, ⑦ `Ranging_Time` con 159 µs; O4 → O5). Todas las flechas son mensajes PLOAM de la capa de enlace, en verde; las dos de la ONT viajan por la subida, las demás por la bajada. A la derecha, las fases y lo que sigue en O5: la autorización (capítulo 5) y la configuración por OMCI (capítulo 6).* ([ver el diagrama](https://aaramirez.github.io/ont/04-activacion.html#04-diagrama-2))

### Lo que pasa después de O5

Llegar a O5 no es lo mismo que tener servicio. En O5 la ONT tiene número y turnos, pero todavía no tiene ningún canal para Internet, voz o TV. Lo que sigue, en este orden:

1. **La comprobación de identidad**, si el operador usa algo más que el número de serie: una contraseña o un **LOID** (*Logical ONU Identifier*, identificador lógico de la ONU). Es el capítulo 5.
2. **La apertura del canal de gestión**: la OLT le indica por PLOAM qué canal usar para su conversación de configuración.
3. **La configuración por OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU): la OLT le arma por dentro los canales, las etiquetas y los puertos de cada servicio. Es el capítulo 6.
4. **El cifrado de la bajada**, con una clave que la ONT inventa y manda a la OLT, como cuenta el capítulo 7 del curso de GPON.

Recién con todo eso la OLT muestra a la ONT «en línea» con su configuración aplicada, y del lado de la casa empiezan la sesión de Internet (capítulo 7) y la llamada al servidor de gestión remota. El curso de OLT recorre ese alta desde la central en [Aprovisionamiento](https://aaramirez.github.io/olt/09-aprovisionamiento.html).

> **Laboratorio interactivo: Activa la ONT paso a paso**
>
> Enciende la ONT de la casa 214 y avanza mensaje por mensaje. Mira en la fila de estados dónde está, qué luces muestra y qué mensaje acaba de cruzar la fibra. Después elige una falla (sin luz, número de serie no autorizado, casa fuera de alcance o un corte de fibra con la ONT ya en servicio) y vuelve a empezar: mira en qué estado se detiene y qué ve el técnico en la caja.
>
> Se usa en la página: https://aaramirez.github.io/ont/04-activacion.html#04-lab-1

## Dónde se queda atascada

Ahora el capítulo se vuelve práctico. Una ONT que no levanta casi siempre se queda en uno de cuatro lugares, y cada uno apunta a un responsable distinto.

**Se queda en O1: sin luz.** La luz PON está apagada y la LOS, roja. La ONT no ve la bajada o la ve demasiado débil. El problema está en la fibra: el latiguillo mal conectado o sucio, la acometida doblada, un conector de la caja de la manzana, un corte en la calle. Ningún reinicio lo arregla y ningún cambio en los sistemas tampoco. Si además todas las casas del mismo splitter están igual, el corte está más arriba. El que tiene que actuar es planta; el diagnóstico de potencia está en el capítulo 10 y las fallas de planta, en el curso [GPON](https://aaramirez.github.io/gpon/temario.html).

**Se queda en O2 o en O3, presentándose una y otra vez: sin autorización.** La luz llega bien, la PON parpadea sin parar. La ONT se presenta en cada ventana, pero la OLT no le asigna número, o se lo asigna y después la desactiva, según la marca. En la OLT, esa ONT aparece en la lista de **equipos sin configurar** (*autofind*, *unconfigured* o *discovered*, según el fabricante). Las causas más comunes son administrativas: la orden no llegó a la OLT, el número de serie cargado no es el de la ONT instalada, o la ONT está autorizada en otro puerto. Es el tema del capítulo 5, y casi siempre se resuelve desde la oficina sin mover al técnico.

**Se queda entre O3 y O4: fuera de alcance.** La luz llega, la ONT se presenta, pero la medición no termina: su respuesta cae fuera de la ventana de silencio, porque la casa está más lejos, o más cerca, de lo que el puerto admite. La ONT recibe su número, no recibe su retardo y, cuando se le vence el reloj de la activación (el temporizador `TO1`, de unos 10 segundos), vuelve atrás y empieza otra vez. Es raro en un barrio como Las Acacias, donde todas las casas están entre 3,2 y 4,6 km, pero aparece cuando se conecta a un puerto una casa muy alejada del resto. Lo resuelve ingeniería, cambiando el rango de distancias del puerto o la casa de puerto.

**Cae de O5 a O6: perdió la señal en servicio.** La ONT estaba funcionando y de pronto deja de ver la bajada: alguien pisó la acometida, se cortó la fibra en la calle o se fue la luz en la central. La ONT deja de transmitir de inmediato, para no hablar a ciegas, y pasa a **O6**. Si la señal vuelve rápido, la OLT la recupera con un mensaje `POPUP`: si es uno dirigido a esa ONT, vuelve directo a O5 con su número y su retardo de siempre; si es uno para todas, vuelve a O4 y se mide de nuevo. Si la señal tarda más de lo que permite el temporizador `TO2`, que es de una fracción de segundo, la ONT olvida todo y vuelve a O1, a empezar desde cero. Por eso, después de reparar un corte troncal, las 64 casas del puerto vuelven en minutos y no al instante: se activan todas de nuevo.

Queda el séptimo estado, **O7, la parada de emergencia**. La OLT puede mandarle a una ONT, por su número de serie, el mensaje `Disable_Serial_Number`: «tú, cállate y no vuelvas a hablar». La ONT apaga su láser de subida y se queda en O7 hasta que la OLT le mande el mismo mensaje con la orden contraria. Reiniciarla no sirve de nada: la orden sale de la OLT, que la vuelve a bloquear apenas la reconoce. Se usa con ONT que hablan fuera de su turno y tapan a las vecinas, las que el curso de OLT llama **ONT rebeldes** (*rogue ONT*), o con equipos que el operador quiere sacar de la red a la fuerza. Desde la casa, una ONT en O7 parece una ONT sin autorización: la luz llega, la PON no queda fija. La diferencia solo se ve en la OLT.

*Diagrama: **Dónde se queda y qué se ve.** Una tabla de cinco filas, una por lugar donde puede detenerse la activación: O1 sin luz, O2 y O3 sin autorización, O3 y O4 fuera de alcance, O6 señal perdida en servicio y O7 parada de emergencia. En las columnas: qué luces muestra la caja (dibujadas como puntos: PON apagada, parpadeando o fija, y LOS roja o apagada), qué ve la OLT (nada, la ONT en la lista de sin configurar, la ONT con número pero sin medir, una alarma de pérdida de señal o la ONT bloqueada), la causa más común y quién actúa: planta, la oficina de altas, ingeniería o el centro de operaciones. Fíjate en la columna de la luz LOS: si está roja, el problema es de fibra y ningún sistema lo arregla; si está apagada, la luz llega y hay que preguntarle a la OLT.* ([ver el diagrama](https://aaramirez.github.io/ont/04-activacion.html#04-diagrama-3))

### Práctica (en el navegador): Mira el estado de tu ONT

Si en tu casa hay fibra, muchas ONT muestran su estado de activación en su página de administración. Solo vas a mirar: no cambies nada.

1. Con tu computadora o tu celular conectado a la red de tu casa, abre en el navegador la dirección de tu puerta de enlace (casi siempre `192.168.1.1` o `192.168.0.1`; la práctica del capítulo 1 enseña a encontrarla).
2. Si te pide usuario y clave, usa los de la etiqueta del equipo. Si no los tienes, detente aquí: no pruebes claves.
3. Busca una sección llamada *Estado*, *Status*, *PON*, *GPON* u *Optical*. Anota lo que diga en campos como *ONU State*, *Estado de registro*, *GPON State* o *Link State*, y la potencia recibida (*RX Power*).

**Qué observar:** si tu servicio funciona, el estado debería decir `O5`, *Operation*, *Registered* o algo equivalente: la ONT completó su activación. Algunas ONT muestran también su ONU-ID dentro del puerto, el número que le dio la OLT. No todas las marcas muestran estos campos, y muchas ONT que el operador gestiona ocultan la sección PON al usuario; si no lo encuentras, es normal. Nunca desconectes la fibra para «ver qué pasa»: harías caer tu servicio y, si tocas la punta del conector, podrías ensuciarlo.

> **Un caso real.** Un operador FTTH de la región tenía, cada lunes, varias llamadas de técnicos que decían «la ONT no levanta» desde la casa del cliente. El centro de operaciones respondía siempre lo mismo: reiniciarla, revisar el latiguillo, reiniciarla otra vez. Muchas visitas terminaban con una segunda cita. El cambio fue darle al técnico, en la aplicación de su celular, el estado de activación que veía la OLT para ese número de serie: «no aparece» (sin luz o sin presentarse), «aparece sin autorizar» o «en operación». Con esa sola línea, el técnico sabía si tenía que limpiar un conector o llamar a la oficina de altas. La lección: el estado de la ONT es un diagnóstico listo para usar, y conviene que llegue a quien está frente a la caja.

## La activación en la vida diaria de la ONT

La activación no ocurre solo el día de la instalación. Una ONT la repite completa **cada vez que vuelve a ver la luz desde cero**: cuando se enciende después de un corte de electricidad en la casa, cuando el cliente la reinicia, cuando vuelve la fibra después de un corte largo y cuando alguien la desconecta y la vuelve a conectar. En cada caso recorre O1, O2, O3, O4 y O5, aunque la OLT ya la conozca: la OLT no confía en la medición anterior, porque la fibra pudo cambiar.

Eso explica un fenómeno que confunde a muchos clientes: **después de reiniciar la ONT, Internet tarda uno o dos minutos en volver**, aunque la luz PON quede fija en unos segundos. La activación es lo rápido; lo lento viene después: la configuración por OMCI, el arranque del router interno, la sesión con el BNG y, a veces, la primera llamada al servidor de gestión remota.

> **En la práctica.** Cuando un cliente le dice a Lucía, en atención, que «la luz verde parpadea y no tengo Internet», ella ya tiene media respuesta: la ONT ve luz, pero no termina de presentarse. Antes de pedir otro reinicio, conviene mirar en los sistemas si esa ONT aparece en la OLT y en qué estado. Si aparece sin autorizar, el problema es de la orden o del número de serie, y se resuelve desde la oficina. Si no aparece, pero la luz LOS está apagada, puede ser una ONT dañada o una fibra con la potencia al límite. Si la luz LOS está roja, no hay nada que reiniciar: hay que mandar a planta.

A las diez y seis, la ONT de la casa 214 ya está en O5 con el número 5 del puerto 0/5/3. La OLT todavía tiene que comprobar que es la ONT que se vendió para esa casa y armarle sus servicios por dentro; los dos capítulos siguientes cuentan cómo. Pero el primer obstáculo, el de hablar sin pisar a nadie, ya está salvado.

La idea con la que cierra este capítulo: **una ONT pasa por estados fijos antes de dar servicio; saber en cuál se quedó dice qué está fallando.**

### Pruébate

- **¿Qué hace la ONT en O1 y qué necesita para pasar a O2?**
  Respuesta: En O1 está encendida, pero no ve la bajada o no la entiende. Pasa a O2 cuando recibe la luz con potencia suficiente y se sincroniza con el patrón de inicio de las tramas.
- **¿Por qué la ONT espera un tiempo al azar antes de mandar su número de serie?**
  Respuesta: Porque si dos ONT nuevas del mismo puerto contestaran en el mismo instante, sus mensajes chocarían; con una espera distinta para cada una, lo más probable es que lleguen separados.
- **¿Qué es el ONU-ID y para qué sirve?**
  Respuesta: Es el número de la ONT dentro del puerto, entre 0 y 253, que la OLT asigna en el estado O3. Desde ese momento reemplaza al número de serie en los mensajes de control y en la asignación de turnos.
- **Una ONT tiene la LOS apagada y la PON parpadeando sin parar. ¿En qué estado está, probablemente, y qué conviene revisar?**
  Respuesta: Está presentándose (O2 u O3) sin conseguir número o sin que la OLT la acepte. Conviene revisar si está autorizada en la OLT y si el número de serie de la orden coincide con el de la ONT.
- **¿Qué diferencia hay entre O6 y O7?**
  Respuesta: En O6 la ONT perdió la señal y espera que vuelva; si vuelve pronto, retoma su servicio. En O7 la OLT le ordenó callarse, y la ONT no transmite hasta que la OLT se lo vuelva a permitir; reiniciarla no sirve, porque la orden viene de la OLT.
- **¿Por qué después de reiniciar una ONT la luz PON queda fija en segundos, pero Internet tarda más en volver?**
  Respuesta: Porque la activación es rápida, pero después falta la configuración por OMCI, el arranque del router, la sesión con el BNG y la gestión remota.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una trama en una red digital y por qué la de GPON dura exactamente 125 microsegundos, el mismo tiempo que usaban las redes telefónicas?
   Pista: busca «8000 tramas por segundo telefonía digital».
2. ¿Qué son las máquinas de estados finitos y en qué otros protocolos se usan para describir un comportamiento?
   Pista: busca «máquina de estados TCP» como ejemplo.
3. ¿Qué es un preámbulo en una ráfaga de subida y por qué el receptor de la OLT lo necesita antes de leer los datos?
   Pista: busca «burst mode receiver GPON preamble».
4. ¿Qué es un decibel y por qué la potencia óptica se mide en dBm y no en milivatios?
   Pista: busca «dBm a milivatios conversión».
5. ¿Cómo se activa una ONT en XGS-PON y qué estados agregaron las variantes que pueden cambiar de longitud de onda, como NG-PON2?
   Pista: busca «ITU-T G.989.3 ONU activation states O8 O9».

### Para saber más

- [Ranging: medir la distancia para que los turnos encajen, capítulo 9 del curso GPON](https://aaramirez.github.io/gpon/09-ranging.html) · lectura
- [Aprovisionamiento: dar de alta a un cliente en la OLT, capítulo 9 del curso OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON, con la activación de la ONU (inglés)](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.984.2: la capa física de GPON, con las clases ópticas (inglés)](https://www.itu.int/rec/T-REC-G.984.2) · norma

---

# La autenticación: número de serie, contraseña y LOID

*Cualquier ONT del mismo estándar puede presentarse en un puerto de la OLT. La autenticación decide cuáles se quedan: por el número de serie que trae de fábrica, por una contraseña o por una identidad de la línea que escribe el técnico. Este capítulo compara los tres métodos, explica la falla de instalación más común y muestra qué protege cada uno frente a equipos robados o clonados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/05-autenticacion.html.

Dos semanas después de la instalación de Carmen, Jorge está en la casa 231 de Las Acacias, tres manzanas más allá. Conecta la ONT, mira la caja y la luz PON parpadea. Espera un minuto. Sigue parpadeando. Llama a la oficina de altas: «La ONT no levanta». La respuesta llega rápido: «En la orden dice `EJMP0002E351`. ¿Qué dice la etiqueta?». Jorge da vuelta la caja: `EJMP0002E531`. Dos dígitos cambiados de lugar, en una orden escrita a mano el viernes.

En la central, la OLT hizo exactamente lo que debía: vio una ONT que se presentaba con un número que no estaba en su lista y no la dejó pasar. Desde la casa, eso se ve igual que una ONT dañada. Desde la oficina, se arregla en un minuto, si alguien sabe dónde mirar.

El capítulo 4 mostró que, en algún momento de la activación, la OLT compara a la ONT con su lista. Este capítulo trata de esa comparación: con qué dato se hace, quién lo carga, qué pasa cuando no coincide y qué tan difícil es engañarla.

## Por qué autenticar: que nadie conecte un equipo ajeno a la red

La PON es una red compartida. La fibra que llega a la casa de Carmen sale del mismo splitter que la de otras 63 casas, y cualquier ONT que se enchufe en cualquiera de esas rosetas ve la misma luz de bajada y puede presentarse en la misma ventana. Si la OLT aceptara a todas, bastaría comprar una ONT del mismo estándar en una tienda en línea y enchufarla en una roseta para tener servicio gratis, ocupar un número del puerto o, peor, hacerse pasar por un cliente que sí paga.

La **autenticación** (*authentication*) es el paso en que la ONT demuestra que es la que el operador espera en ese lugar. Conviene no confundirla con dos cosas parecidas:

- **No es la sesión de Internet.** Esa la abre el router de la ONT con el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), con su propio usuario y clave, y es tema del capítulo 7 y del curso [BNG](https://aaramirez.github.io/bng/temario.html). Una ONT autenticada en la OLT puede no tener Internet si la cuenta está suspendida.
- **No es la configuración.** Autenticar dice «te conozco»; configurar dice «esto es lo que tienes». La configuración llega después, por OMCI, en el capítulo 6.

> **Imagínalo así.** Piensa en dos hoteles. En el primero, la recepción tiene una lista con el **nombre y el documento** de cada huésped: llegas, muestras el documento y, si estás en la lista, te dan la llave de tu habitación. Si mañana viene otra persona en tu lugar, aunque traiga tu reserva, no entra hasta que alguien cambie el nombre en la lista. En el segundo hotel, cada habitación tiene un **código en la puerta**. A la recepción no le importa quién eres: el que sabe el código de la habitación 214, entra a la 214. Si cambias de huésped, no tocas ninguna lista; le dices el código al nuevo. Lo cómodo del segundo hotel es también su riesgo: el código lo puede saber cualquiera a quien se lo digan.

El primer hotel es la autenticación **por equipo**: el número de serie. El segundo es la autenticación **por línea**: el LOID. La contraseña de la ONT queda en el medio, y en la práctica se combina con las otras dos.

## Por número de serie: simple, pero atado al equipo

Es el método más común en la región, y el que usa Fibra Ejemplo en Las Acacias. Cada ONT GPON sale de fábrica con un **número de serie** (*serial number*) de ocho bytes: cuatro letras que identifican al fabricante, el **identificador de fabricante** (*Vendor ID*), y ocho dígitos **hexadecimales** (que van del 0 al 9 y de la A a la F) propios del equipo. El de Carmen es `EJMP0002D214`: `EJMP` es el identificador inventado de la marca A, la de su ONT, y `0002D214`, su equipo.

### Cómo viaja y dónde se compara

La ONT manda ese número en la presentación del estado O3 del capítulo 4, dentro del mensaje **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física) `Serial_Number_ONU`. La OLT lo busca en su lista de ONT autorizadas **de ese puerto**. Si está, le asigna su número dentro del puerto y la activación sigue. Si no está, la ONT queda en la lista de equipos sin configurar y se sigue presentando en cada ventana.

Es la comprobación más temprana posible: se hace antes de que la ONT tenga número, con el primer mensaje que dice. Por eso es también la más barata para la OLT.

### Quién carga el número

El número tiene que llegar a la OLT antes que la ONT, o casi a la vez. En Fibra Ejemplo lo hace así: el técnico **escanea el código de barras** de la ONT con la aplicación de su celular al llegar a la casa, el número viaja con la orden de instalación y el sistema que coordina el alta lo escribe en la OLT. Otros operadores lo asocian en el almacén, cuando la ONT sale hacia la casa del cliente, y algunos lo escriben a mano en la oficina. Cómo lo hace la OLT por dentro, con perfiles y puertos de servicio, está en el capítulo 9 del curso [OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html).

### Lo bueno y lo malo

Lo bueno: **el técnico no escribe nada en la ONT.** La saca de la caja, la enchufa y listo; el número ya viene grabado y nadie puede equivocarse al teclearlo en la casa. Y como el número queda registrado en el inventario, el operador sabe en todo momento qué equipo está en qué casa.

Lo malo: **la identidad queda atada al equipo.** Si la ONT de Carmen se quema en una tormenta, la ONT nueva tiene otro número, aunque sea del mismo modelo de la marca A, y la OLT no la va a aceptar hasta que alguien reemplace el número de serie en la configuración de la casa 214. Lo mismo si el técnico se equivoca de caja en la camioneta, o si la orden trae un dígito cambiado, como en la casa 231. Cada cambio de equipo es un cambio en los sistemas.

Y una debilidad de fondo: **el número de serie no es un secreto.** Está impreso en la etiqueta de la ONT, en la caja y en el inventario, y viaja por la fibra sin cifrar. Sirve para identificar, no para demostrar. Más abajo se ve qué significa eso frente a la clonación.

### Práctica (en la terminal): ¿Cuántos números de serie posibles hay, y por qué no alcanza?

Vas a calcular cuántos números de serie distintos admite el formato GPON para un mismo fabricante y cuántas contraseñas y LOID posibles hay, para ver que el problema no es adivinar. Solo se hacen cuentas en tu computadora.

```
# Windows (PowerShell)
[math]::Pow(16,8)
[math]::Pow(10,10)
[math]::Pow(36,12)

# macOS y Linux
echo $((16**8))
echo $((10**10))
echo $((36**12))
```

1. La primera línea da cuántos equipos distintos puede numerar un fabricante con ocho dígitos hexadecimales.
2. La segunda, cuántas contraseñas de diez dígitos hay (diez caracteres es lo que admite la contraseña de una ONT GPON).
3. La tercera, cuántos LOID de doce caracteres hay si se usan letras y números.

**Qué observar:** el número de serie admite unos 4.300 millones de equipos por fabricante; una contraseña de diez dígitos, diez mil millones; un LOID de doce letras y números, más de 4 mil billones. Nadie va a adivinarlos probando uno por uno, y la OLT, además, solo deja presentarse en ventanas de silencio. El riesgo real no es adivinar, sino **copiar**: el número de serie está impreso en la etiqueta y viaja por la fibra a la vista, y una contraseña o un LOID que se arman con una regla fácil (el número de la casa, el teléfono del cliente) se copian igual de fácil. La seguridad de cada método depende más de cómo se elige y se guarda el dato que de su tamaño.

## Por contraseña de la ONT

GPON prevé desde su primera versión un segundo dato: una **contraseña** (*password*) de diez caracteres guardada en la ONT. La norma G.984.3 la mete en el mismo canal de control básico de la PON: una vez que la ONT llegó a operación, la OLT le manda el mensaje PLOAM `Request_Password` y la ONT contesta con un mensaje `Password`, repetido tres veces para que no se pierda. La OLT la compara con la que tiene cargada para esa casa y, si no coincide, desactiva la ONT.

¿De dónde sale la contraseña de la ONT? Hay dos formas. La más común es que el técnico la escriba en la ONT durante la instalación, en su página de administración o con una aplicación. La otra es que la ONT ya venga del almacén con una contraseña cargada, que el inventario conoce.

La contraseña se usa sola o junto con el número de serie:

- **Solo contraseña.** La OLT acepta cualquier ONT que diga la contraseña correcta, sin mirar su número de serie. Funciona como el código en la puerta del hotel: cambiar la ONT no obliga a cambiar nada en la OLT, siempre que la nueva tenga la misma contraseña.
- **Número de serie y contraseña.** La OLT exige las dos cosas. Agrega una barrera contra clones: quien copie el número de la etiqueta todavía no sabe la contraseña.

Un detalle que conviene conocer: en GPON, la contraseña viaja por la subida **sin cifrar**. Eso no es tan grave como suena, porque la luz de subida, al llegar al splitter, solo sigue hacia la central: las otras casas no la reciben, como explica el capítulo 7 del curso de GPON, [La bajada](https://aaramirez.github.io/gpon/07-la-bajada.html). Pero quien tenga acceso a la fibra entre el splitter y la central podría leerla. Las variantes nuevas, como **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), cerraron esa puerta, como se ve al final del capítulo.

## Por LOID: una identidad de la línea que el técnico escribe en el equipo

El **LOID** (*Logical ONU Identifier*, identificador lógico de la ONU) es una identidad que **elige el operador** y que pertenece a la línea, no al equipo. Es un texto de hasta 24 caracteres, acompañado de una contraseña lógica opcional de hasta 12. Lo popularizaron grandes operadores asiáticos, que instalaban millones de ONT de varias marcas y no querían depender del número de serie de cada una, y hoy lo admiten casi todas las ONT y OLT GPON del mercado.

Para Carmen, Fibra Ejemplo podría haber elegido el LOID `ACACIAS-0214` con la contraseña lógica `7731`. Esos dos datos se cargan en la OLT al preparar la orden, **antes de saber qué ONT va a llevar el técnico**, y el técnico los escribe en la ONT en la casa.

### Cómo viaja y dónde se compara

A diferencia del número de serie y de la contraseña, el LOID no viaja en los mensajes PLOAM de GPON. Vive en la ONT como dos atributos de una pieza de su configuración llamada **ONU-G**, que la norma **UIT-T G.988** describe: `Logical ONU ID` (24 bytes) y `Logical password` (12 bytes). La OLT los lee con **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), el canal de configuración que explica el capítulo 6.

La secuencia, simplificada, es esta: la ONT se presenta con su número de serie, que en este modo la OLT acepta sin compararlo; recibe su número y su medición y llega a operación (O5); entonces la OLT abre el canal de gestión, le pregunta su LOID y su contraseña lógica y los compara con su lista. Si coinciden, sigue con la configuración. Si no, la desactiva y la deja en la lista de equipos sin configurar, ahora con la indicación de que falló el LOID. Cada marca de OLT muestra ese resultado a su manera; en algunas, el gestor dice algo como «autenticación LOID fallida».

En las variantes de 10 gigabits, la misma idea tiene otro nombre y otro camino: un **identificador de registro** (*Registration ID*), que la ONT manda en sus mensajes de control y que, en XGS-PON, sirve además de base para la autenticación mutua.

*Diagrama: **Tres maneras de comprobar la identidad, mensaje por mensaje.** Dos participantes, la ONT de la casa 214 y la OLT; el tiempo corre hacia abajo y a la izquierda está el estado de la ONT. Arriba, la **presentación** que es igual para todos los métodos: ① la ONT manda su número de serie `EJMP0002D214` en O3; con autenticación por número de serie, la OLT lo compara aquí mismo con su lista (rombo de decisión) y, si coincide, sigue; ② la OLT le asigna el número 5 y la mide (O4 → O5). En el medio, la **contraseña**: ③ `Request_Password` de la OLT; ④ la ONT responde `Password` tres veces; la OLT la compara. Abajo, el **LOID**: ⑤ la OLT abre el canal de gestión y le pide por OMCI los atributos de la pieza ONU-G; ⑥ la ONT responde `ACACIAS-0214` y su contraseña lógica; la OLT los compara. Al final, ⑦ si todo coincide, empieza la configuración del capítulo 6; si algo falla, la OLT desactiva la ONT y la anota como sin configurar. Las flechas verdes son mensajes PLOAM; las rosadas, OMCI.* ([ver el diagrama](https://aaramirez.github.io/ont/05-autenticacion.html#05-diagrama-1))

### Lo bueno y lo malo

Lo bueno: **cambiar el equipo no cambia el sistema.** Si la ONT de Carmen se quema, el técnico lleva cualquier ONT compatible, le escribe `ACACIAS-0214` y `7731`, y la casa vuelve a tener servicio sin que nadie toque la OLT. La orden se puede preparar días antes, sin saber qué caja saldrá del almacén. Y como el LOID lo elige el operador, puede tener un formato que se lea solo (barrio y casa, o el número de cuenta) y que la gente de atención entienda.

Lo malo: **hay un paso manual en la casa.** El técnico tiene que entrar a la ONT y escribir dos datos, y cada tecleo es una oportunidad de error. Además, la OLT ya no sabe por su cuenta qué equipo físico hay en cada casa: si el operador quiere seguir sus ONT por número de serie, como pide el capítulo 12, tiene que leerlo y registrarlo aparte. Y si el LOID se arma con una regla fácil de adivinar, cualquiera que la conozca puede escribirlo en una ONT comprada en otro lado.

### Práctica (en el navegador): El LOID en la definición pública de OMCI

Vas a leer la definición de la pieza ONU-G tal como la publica un proyecto de código abierto que implementa OMCI, y a encontrar los campos del LOID. Solo se lee.

1. Abre el archivo [onu-g.go de la biblioteca omci-lib-go](https://github.com/opencord/omci-lib-go/blob/master/generated/onu-g.go), del proyecto de código abierto que usa VOLTHA, una plataforma abierta para controlar OLT.
2. Busca (Ctrl+F) `ClassID` y anota el número de la pieza ONU-G.
3. Busca `LogicalOnuId` y `LogicalPassword` y mira el número que aparece después del nombre del tipo de atributo: es su tamaño en bytes.
4. Busca `SerialNumber` y `VendorId` en el mismo archivo.

**Qué observar:** la pieza ONU-G tiene el número de clase 256 y guarda en un mismo lugar el número de serie (8 bytes), el identificador de fabricante (4 bytes) y los dos datos del LOID: 24 bytes para el identificador y 12 para la contraseña lógica. Es la definición de la norma G.988, pasada a código: cualquier OLT que quiera autenticar por LOID lee esos dos atributos por OMCI. No necesitas entender el lenguaje de programación: basta con reconocer los nombres y los números. El archivo es generado a partir de la norma, así que su estructura puede cambiar entre versiones del proyecto.

## Métodos combinados y cuál elegir

Casi todas las OLT del mercado permiten elegir el método por casa o por puerto, y combinarlos. Los modos más comunes son estos:

| Modo | Qué compara la OLT | Qué hace el técnico en la casa | Si se cambia la ONT |
|---|---|---|---|
| Número de serie | El número que la ONT trae de fábrica | Escanea el código de barras | Hay que cambiar el número en la OLT |
| Número de serie y contraseña | El número y una contraseña de diez caracteres | Escanea y escribe la contraseña | Hay que cambiar el número; la contraseña se vuelve a escribir |
| Contraseña | Solo la contraseña | Escribe la contraseña | Nada en la OLT; se escribe la contraseña en la nueva |
| LOID | El identificador de la línea, de hasta 24 caracteres | Escribe el LOID | Nada en la OLT; se escribe el LOID en la nueva |
| LOID y contraseña lógica | El identificador y su contraseña de hasta 12 caracteres | Escribe los dos | Nada en la OLT; se escriben los dos en la nueva |

Algunas OLT agregan un modo de respaldo: «por número de serie o, si no está, por LOID», útil cuando un operador está pasando de un método al otro.

*Diagrama: **Tres métodos, cuatro preguntas.** Tres columnas: número de serie, contraseña y LOID. En las filas, cuatro preguntas. ¿De quién es la identidad?: del equipo, del equipo o de la línea según se combine, y de la línea. ¿Quién la pone?: el fabricante, el técnico o el almacén, y el operador al preparar la orden. ¿Cuándo la mira la OLT?: en la presentación (O3), en operación por PLOAM (O5) y en operación por OMCI (O5). ¿Qué pasa si se cambia la ONT?: con número de serie hay que tocar la OLT (resaltado en naranja); con contraseña y LOID solo se escribe el dato en la ONT nueva (resaltado en verde). Abajo, una barra por método con lo que cuesta en la casa, de nada a dos datos tecleados, y lo que cuesta en la oficina por cada cambio de equipo.* ([ver el diagrama](https://aaramirez.github.io/ont/05-autenticacion.html#05-diagrama-2))

¿Cuál conviene? Depende menos de la tecnología que de **cómo trabaja el operador**:

- **Si el operador conoce cada equipo antes de que llegue a la casa**, porque escanea en el almacén o en la casa con una aplicación que alimenta los sistemas sin que nadie copie números, el número de serie es lo más simple, y además deja el inventario al día solo.
- **Si las ONT se reemplazan seguido** (zonas con tormentas, equipos que fallan, clientes que cambian de modelo), el LOID ahorra un cambio en la OLT por cada reemplazo.
- **Si el operador trabaja con contratistas que llevan equipos de un depósito común**, sin escanear, el LOID evita que la orden dependa de qué caja tomó el técnico.
- **Si el riesgo de clones es alto**, conviene sumar un segundo factor: número de serie con contraseña, o LOID con contraseña lógica, y nunca contraseñas armadas con una regla obvia.

Fibra Ejemplo eligió el número de serie en Las Acacias porque sus técnicos escanean cada ONT con la aplicación, y porque así cada equipo queda seguido en el inventario desde el almacén. Para su zona rural, con contratistas y tormentas frecuentes, evalúa pasar a LOID con contraseña lógica.

> **Laboratorio interactivo: Elige el método**
>
> Elige cómo autentica la OLT (número de serie, número de serie y contraseña, contraseña o LOID) e instala la ONT de la casa 214. Después aprieta «Se quemó la ONT: poner una nueva» y mira qué hay que cambiar en la OLT, qué escribe el técnico y cuánto tarda el cliente en volver a tener servicio. Al final prueba «Alguien conecta un clon» y mira qué método lo detiene.
>
> Se usa en la página: https://aaramirez.github.io/ont/05-autenticacion.html#05-lab-1

## El número de serie que no coincide: la falla de instalación más común

Volvamos a la casa 231. Lo que le pasó a Jorge es, con mucha diferencia, la falla de alta más frecuente en los operadores que autentican por número de serie. Tiene muchas variantes:

- **Un dígito mal copiado.** `E351` por `E531`, un `0` por una `O`, una `B` por un `8`. Pasa cuando alguien copia el número de una etiqueta a un formulario.
- **El número equivocado de la etiqueta.** La etiqueta de una ONT trae varios números: el de serie GPON, la dirección **MAC** (*Media Access Control*, control de acceso al medio, la dirección física de red), un número de serie de fábrica distinto del GPON y el código del modelo. Copiar la MAC en lugar del número GPON es un clásico.
- **Las dos formas del mismo número.** Algunas pantallas muestran `EJMP0002D214` y otras `454A4D500002D214`, con las letras del fabricante pasadas a hexadecimal. Quien copia de una a otra sin saberlo escribe un número que no existe.
- **La caja equivocada.** El técnico escaneó la caja de una ONT y se llevó otra, o cambió de equipo con un compañero en la camioneta.
- **El vecino.** El técnico, o la oficina, autoriza la ONT que aparece primero en la lista de sin configurar del puerto, que resulta ser la del vecino que se instaló la misma mañana.

Lo útil es saber **qué ve cada uno** cuando pasa:

- **El técnico** ve una ONT con luz y sin servicio: LOS apagada, PON parpadeando, como en el estado O3 del capítulo 4. Desde la caja no puede distinguirla de una ONT dañada.
- **La OLT** ve dos cosas que no se juntan: en la lista de autorizadas hay una casa configurada con un número que nunca aparece (`EJMP0002E351`, siempre fuera de línea), y en la lista de sin configurar del mismo puerto hay una ONT que se presenta con otro número (`EJMP0002E531`). Puestas lado a lado, el error salta a la vista.
- **El cliente** ve a un técnico que no se va, una caja que parpadea y, si el técnico se rinde, una segunda visita.

Y en el caso del vecino, el error es doble: la casa equivocada recibe el servicio y la configuración de otra, y la correcta sigue sin nada.

*Diagrama: **El serial que no coincide, visto desde tres lugares.** A la izquierda, la casa 231: la ONT con su etiqueta, que dice `EJMP0002E531`, la luz LOS apagada y la PON parpadeando. Al centro, la OLT con sus dos listas del puerto: arriba, las autorizadas, donde la casa 231 aparece con `EJMP0002E351` y en rojo «fuera de línea»; abajo, las sin configurar, donde aparece `EJMP0002E531` con su hora de llegada. Una flecha naranja une los dos números y marca los dos dígitos cambiados de lugar. A la derecha, la orden de instalación, de donde salió el número equivocado. Abajo, la corrección en una línea: reemplazar el número de serie de la casa 231 en la OLT; no hace falta borrar ni volver a crear nada, ni mover al técnico.* ([ver el diagrama](https://aaramirez.github.io/ont/05-autenticacion.html#05-diagrama-3))

La corrección es simple: **reemplazar el número de serie** de esa casa en la OLT por el de la ONT instalada. No hay que borrar la configuración ni crearla de nuevo; el puerto, el número de ONT, los perfiles y las etiquetas siguen iguales. En la próxima ventana de presentación, la ONT recibe su número y queda en servicio.

La prevención es mejor que la corrección, y es casi toda de procesos y sistemas:

- **Escanear, no copiar.** El código de barras o el código **QR** de la etiqueta trae el número GPON exacto.
- **Validar contra el inventario.** Si el número escaneado no es de una ONT que salió del almacén hacia esa cuadrilla, el sistema avisa antes de autorizar.
- **Confirmar que la ONT está en el puerto.** El sistema que da el alta pregunta primero a la OLT si ese número aparece en la lista de sin configurar del puerto de esa casa. Si no aparece, no autoriza, y le dice al técnico por qué.

Esos tres controles los hace un **orquestador** (*orchestrator*), el sistema que coordina los pasos del alta entre el inventario, la OLT y los demás equipos; el curso de OLT lo muestra en su capítulo de [aprovisionamiento](https://aaramirez.github.io/olt/09-aprovisionamiento.html).

> **Laboratorio interactivo: El serial equivocado**
>
> La ONT instalada en la casa 231 es la `EJMP0002E531`. Elige qué número llegó en la orden (el correcto, uno con dos dígitos cambiados, uno con letras O en lugar de ceros, la dirección MAC o el número de la ONT del vecino) o escríbelo tú, y aprieta «Dar el alta». Mira qué ven el técnico, la OLT y el cliente, y qué hay que hacer para arreglarlo. Prueba con el número del vecino: mira qué casa recibe el servicio.
>
> Se usa en la página: https://aaramirez.github.io/ont/05-autenticacion.html#05-lab-2

> **Un caso real.** Un operador FTTH de la región autenticaba por número de serie y tenía una tasa alta de «la ONT no levanta» en las instalaciones de los lunes. Al revisar una muestra, la mayoría eran números mal copiados o ONT intercambiadas entre técnicos, y una parte menor eran altas al vecino. No cambió de método: cambió el proceso. El técnico pasó a escanear la ONT con su celular, el sistema empezó a cruzar ese número con el inventario y con la lista de sin configurar del puerto antes de autorizar, y la oficina de altas pasó a ver, en una sola pantalla, las casas autorizadas que nunca aparecían junto a las ONT sin configurar del mismo puerto. Las segundas visitas por este motivo casi desaparecieron.

## Clonación y robo de equipos: qué protege cada método

Una ONT es un equipo valioso, fácil de llevar y que funciona en cualquier roseta de la misma red. Eso la hace blanco de tres abusos.

**El robo.** Alguien se lleva una ONT de una casa, de un almacén o de una camioneta, y la enchufa en otra roseta. Con autenticación por número de serie **atada al puerto**, que es lo que hace la mayoría de los operadores, la ONT robada aparece sin configurar en el puerto nuevo, con un número que la OLT ya conoce de otro lugar. Un buen gestor lo marca: «este equipo está autorizado en 0/5/3 y apareció en 0/7/1». Con LOID o contraseña, la ONT robada no sirve de nada a menos que el ladrón sepa también los datos de una línea.

**El clon del número de serie.** Alguien programa en una ONT genérica el número de serie de un cliente legítimo, que copió de la etiqueta. Hay ONT de mercado que permiten cambiar su número de serie desde su página de administración, justamente para facilitar reemplazos. Si el clon aparece en el mismo puerto que el original y los dos están encendidos, la OLT ve dos equipos con el mismo número y levanta una alarma de número duplicado. Si el original está apagado, o el clon está en otro puerto donde ese número está autorizado, el clon entra. Lo único que lo delata es que algo no coincide con lo de antes: la distancia medida, la potencia, el modelo, la versión de firmware. Las defensas desde la OLT están en el capítulo 10 del curso de OLT, [Seguridad del acceso](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html).

**El clon del LOID o de la contraseña.** Si el dato secreto se arma con una regla que se adivina (el número de la casa, el teléfono del cliente) o se filtra de una planilla, cualquiera puede escribirlo en una ONT propia. Por eso el LOID cómodo de leer, como `ACACIAS-0214`, conviene acompañarlo de una contraseña lógica al azar y guardada solo en los sistemas.

Puesto en una tabla, lo que protege cada método:

| Amenaza | Número de serie | Número de serie y contraseña | LOID y contraseña lógica |
|---|---|---|---|
| ONT comprada en una tienda y enchufada en una roseta | Protege: su número no está en la lista | Protege | Protege |
| ONT robada enchufada en otro puerto | Protege si está atada al puerto, y la OLT la delata | Protege | Protege: sin los datos de una línea no sirve |
| Clon que copió el número de la etiqueta | No protege si el original está apagado | Protege mientras la contraseña no se filtre | No aplica: el número no importa |
| Alguien que conoce los datos de una línea | No aplica | No protege | No protege |
| Escucha de la fibra entre el splitter y la central | No protege: el número viaja a la vista | No protege en GPON | Depende de si el canal de gestión va cifrado |

La última fila muestra el límite de GPON: sus datos de autenticación son secretos compartidos que viajan, en algún momento, sin protección. **XGS-PON** y las demás variantes de 10 gigabits agregaron una **autenticación mutua** (*mutual authentication*): la ONT y la OLT comparten un secreto que nunca viaja por la fibra, y cada una le demuestra a la otra que lo conoce respondiendo a un desafío al azar. De ese intercambio, que la norma G.988 maneja con una pieza llamada *Enhanced security control*, salen además las claves que protegen el resto de la conversación. Así, ni una ONT falsa engaña a la OLT ni una OLT falsa engaña a la ONT.

> **En la práctica.** Cuando una ONT «no levanta» con luz buena, la primera pregunta para la oficina es una sola: **¿aparece en la lista de sin configurar de ese puerto, y con qué número?** Si aparece con un número distinto del de la orden, se corrige el número y se termina. Si aparece con el mismo número que la orden, el problema está en el método: falta la contraseña o el LOID, o están mal escritos en la ONT. Si no aparece en absoluto, el problema no es de autenticación: vuelve al capítulo 4 y mira la luz.

A las once menos cuarto, la oficina de altas reemplaza `EJMP0002E351` por `EJMP0002E531` en la configuración de la casa 231. En la siguiente ventana, la ONT se presenta, la OLT la reconoce, le da su número y la mide. La luz PON queda fija. Jorge pasa al capítulo siguiente: la OLT tiene que armarle los servicios por dentro.

La idea con la que cierra este capítulo: **autenticar por equipo es simple; autenticar por línea hace que cambiar el equipo no obligue a cambiar el sistema.**

### Pruébate

- **¿Qué diferencia hay entre autenticar por número de serie y por LOID?**
  Respuesta: El número de serie identifica al equipo y lo pone el fabricante; el LOID identifica a la línea y lo elige el operador. Con número de serie, cambiar la ONT obliga a cambiar el número en la OLT; con LOID, basta escribir el mismo LOID en la ONT nueva.
- **¿En qué momento de la activación compara la OLT el número de serie, y en cuál el LOID?**
  Respuesta: El número de serie, en la presentación (estado O3), con el primer mensaje de la ONT. El LOID, después de que la ONT llega a operación (O5), leyéndolo por OMCI.
- **Una ONT tiene luz y la PON parpadea. En la OLT, la casa aparece autorizada con `EJMP0002E351` y fuera de línea, y en la lista de sin configurar del puerto hay una `EJMP0002E531`. ¿Qué pasó y cómo se arregla?**
  Respuesta: El número de la orden tiene dos dígitos cambiados. Se reemplaza el número de serie de esa casa en la OLT por el de la ONT instalada; no hace falta borrar nada ni mover al técnico.
- **¿Por qué el número de serie no es un secreto?**
  Respuesta: Porque está impreso en la etiqueta y en la caja, figura en el inventario y viaja por la fibra sin cifrar. Sirve para identificar al equipo, no para demostrar que es él.
- **¿Qué agrega una contraseña al número de serie frente a un clon?**
  Respuesta: Un dato que no está en la etiqueta: quien copió el número de serie todavía no conoce la contraseña, y la OLT desactiva la ONT si no la dice.
- **¿Qué tiene de distinto la autenticación de XGS-PON?**
  Respuesta: Es mutua: la ONT y la OLT comparten un secreto que no viaja por la fibra y cada una demuestra que lo conoce respondiendo a un desafío; de ahí salen además claves para proteger la conversación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código QR o Data Matrix y cuánta información puede guardar en la etiqueta de un equipo?
   Pista: busca «Data Matrix vs QR capacidad».
2. ¿Cómo se forma una dirección MAC y qué dicen sus primeros tres bytes?
   Pista: busca «OUI IEEE dirección MAC».
3. ¿Quién asigna las cuatro letras del fabricante del número de serie GPON y dónde se publica la lista?
   Pista: busca «ATIS-0300220 vendor ID».
4. ¿Qué diferencia hay entre identificar, autenticar y autorizar en seguridad informática?
   Pista: busca «AAA authentication authorization accounting».
5. ¿Cómo se genera una contraseña realmente al azar y por qué una regla como «barrio y número de casa» no lo es?
   Pista: busca «entropía de contraseñas».

### Para saber más

- [Aprovisionamiento: dar de alta a un cliente en la OLT, capítulo 9 del curso OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html) · lectura
- [Seguridad del acceso, capítulo 10 del curso OLT, con las ONT robadas o clonadas](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html) · lectura
- [Recomendación UIT-T G.984.3: GPON, con la contraseña de la ONU (inglés)](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.988: OMCI, con la pieza ONU-G y el LOID (inglés)](https://www.itu.int/rec/T-REC-G.988) · norma
- [Recomendación UIT-T G.9807.1: XGS-PON, con la autenticación mutua (inglés)](https://www.itu.int/rec/T-REC-G.9807.1) · norma

---

# OMCI: cómo la OLT configura la ONT por dentro de la fibra

*Cuando la ONT queda autorizada, todavía no tiene ningún servicio: ni Internet, ni teléfono, ni TV. La OLT se los arma por dentro, pieza por pieza, por un canal de gestión que viaja en la misma fibra y que no necesita dirección IP. Este capítulo abre ese canal, muestra el catálogo de piezas de la norma G.988 y explica por qué una ONT de una marca a veces no entiende a una OLT de otra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/06-omci.html.

Diez y siete de la mañana en la casa 214. La ONT de Carmen ya está en operación (capítulo 4) y la OLT ya comprobó que es la que corresponde a esa casa (capítulo 5). En el celular de Jorge, la aplicación de instalación muestra una barra que avanza: «configurando». Tarda unos segundos. Carmen pregunta qué está esperando, si la luz ya está fija. «Le están cargando el plan», responde Jorge.

En esos segundos, la OLT le manda a la ONT unas cuantas decenas de mensajes cortos. Ninguno dice «plan de 500 Mbps» ni «teléfono activado». Dicen cosas como «crea una pieza de la clase 268 con el número 1013», «une esa pieza a la 262 número 32769» o «en la pieza 171, pon la etiqueta 100 a lo que entre por el router». Al final, la ONT tiene por dentro un canal para Internet, otro para la voz y otro para la gestión, cada uno con su etiqueta y su puerto.

Ese idioma se llama **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU) y lo define la recomendación **UIT-T G.988** de la **UIT** (Unión Internacional de Telecomunicaciones; en inglés, *International Telecommunication Union*, ITU). Este capítulo lo abre.

## El manual de armado

> **Imagínalo así.** Piensa en un mueble para armar. En la caja vienen piezas con número: la 268 es una bisagra, la 262 es un cajón, la 45 es un estante. El manual no dice «arma un ropero bonito»; dice, paso por paso, «toma una pieza 268, ponle la etiqueta A, atornilla su lado izquierdo a la pieza 262 número 2». Funciona por dos razones. La primera: el que escribe el manual y el que arma **tienen el mismo catálogo de piezas**, con los mismos números. La segunda: el manual es una **lista de piezas y uniones**, no una descripción del resultado. Si en tu caja falta la pieza 268, o el fabricante de tu caja le dio ese número a otra cosa, el manual falla justo en ese paso, aunque todo lo demás esté bien.

La OLT escribe el manual y la ONT arma. El catálogo común es la norma G.988, que describe cientos de piezas posibles de una ONT, cada una con su número de clase, sus datos y las órdenes que acepta. La OLT no le manda a la ONT una configuración de texto como la que escribiría un técnico en una consola; le manda piezas y conexiones. Esa diferencia explica casi todo lo que sigue: por qué OMCI es tan preciso, por qué es tan difícil de leer para una persona y por qué falla entre marcas.

## Un canal de gestión dentro de la PON, sin dirección IP

El capítulo 4 mostró el primer canal de control de la PON: **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), con mensajes de 13 bytes para lo básico: número de la ONT, medición de la distancia, contraseña, claves. Es suficiente para que la ONT hable sin pisar a nadie, pero no para describir un servicio.

Para eso, la OLT abre un segundo canal, más ancho: el **OMCC** (*ONU Management and Control Channel*, canal de gestión y control de la ONU). Por dentro es un canal más de la PON, como los de Internet o voz: un **puerto GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON), es decir, uno de los canales lógicos con número propio en que viaja el tráfico dentro de la fibra, como explica el capítulo 4 del curso [OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html). La OLT le indica a la ONT por PLOAM cuál es el número de ese canal, y en la práctica suele ser el mismo número de la ONT dentro del puerto. Para subir, el canal usa el turno por defecto de la ONT, que también lleva su número. Nadie lo escribe en un perfil: aparece solo cuando la ONT se activa.

Lo importante de este canal es lo que **no** tiene: **no usa dirección IP.** Los mensajes de OMCI viajan directamente dentro de la trama de la PON, sin Ethernet, sin IP y sin pasar por el router de la ONT. Eso tiene tres consecuencias prácticas:

- **Funciona antes que todo lo demás.** La ONT recién activada no tiene ninguna dirección; aun así, la OLT ya le puede hablar.
- **Funciona aunque la parte de router esté rota.** Si el cliente desconfiguró su router o el firmware del router se colgó, la OLT sigue viendo y gestionando la parte óptica.
- **Solo lo habla la OLT.** No se puede alcanzar desde Internet ni desde la casa: para hablarle a la ONT por OMCI hay que estar en la OLT. El sistema de gestión le pide a la OLT, y la OLT traduce.

*Diagrama: **Tres canales en la misma fibra.** Un tubo horizontal entre la OLT, a la derecha, y la ONT de la casa 214, a la izquierda. Dentro del tubo, tres franjas. Arriba, PLOAM, delgada: mensajes de 13 bytes para la activación y la seguridad básica (número, distancia, contraseña, claves). En el medio, OMCI, en su propio canal GEM con el número de la ONT: mensajes de 48 bytes para armar los servicios, leer contadores y alarmas y cambiar el firmware. Abajo, los canales de datos GEM 1013, 1014 y 1015, por donde viajan Internet, la voz y la gestión del cliente, ya con Ethernet e IP. Abajo, una nota: ni PLOAM ni OMCI usan dirección IP; solo los canales de datos la llevan. PLOAM y OMCI van en el verde de la capa de enlace; los canales de datos, en el azul de la capa de red.* ([ver el diagrama](https://aaramirez.github.io/ont/06-omci.html#06-diagrama-1))

### Cómo es un mensaje de OMCI

En su forma básica, cada mensaje de OMCI mide exactamente **48 bytes** y tiene siempre las mismas partes:

| Bytes | Campo | Para qué sirve |
|---|---|---|
| 2 | Número de transacción (*transaction correlation identifier*) | Para unir cada respuesta con su pedido |
| 1 | Tipo de mensaje (*message type*) | Qué orden es (crear, borrar, escribir, leer…) y si pide respuesta |
| 1 | Identificador de formato (*device identifier*) | `0x0A` para el formato básico; `0x0B` para el extendido, de tamaño variable |
| 4 | Identificador de la pieza (*managed entity identifier*) | Dos bytes para la clase y dos para el número de esa pieza |
| 32 | Contenido (*message contents*) | Los datos de la orden: valores, máscaras, resultados |
| 8 | Cola (*trailer*) | Largo y un código de control de errores |

La conversación es muy ordenada: **la OLT pide y la ONT responde**, y en el formato básico la OLT espera la respuesta de un pedido antes de mandar el siguiente. Las únicas excepciones son los avisos que la ONT manda por su cuenta: una **alarma** (*alarm*), por ejemplo cuando se desconecta un cable de un puerto de la casa, o un **cambio de valor** (*attribute value change*), por ejemplo cuando cambia algo que la OLT pidió vigilar. Así la OLT se entera de lo que pasa en la casa sin tener que preguntar todo el tiempo.

*Diagrama: **Un mensaje de OMCI, byte por byte.** Una barra horizontal de 48 casilleros agrupados en seis bloques, con el ancho proporcional a sus bytes: identificador de transacción (2, «ID» en la figura), tipo (1), formato (1), pieza (4, partida en clase y número), contenido (32) y cola (8). Debajo, el mismo mensaje lleno con un ejemplo real del alta de Carmen: transacción 18, tipo `0x44` (crear, con respuesta), formato `0x0A` (básico), clase 268 (el canal GEM) número 1013, y en el contenido el Port-ID 1013 y el T-CONT `0x8001` al que se une. Las flechas de abajo dicen qué pregunta contesta cada bloque: ¿qué pedido es?, ¿qué orden?, ¿sobre qué pieza?, ¿con qué datos?* ([ver el diagrama](https://aaramirez.github.io/ont/06-omci.html#06-diagrama-2))

### Práctica (en la terminal): Lee tres mensajes de OMCI

Vas a decodificar con un pequeño programa en Python tres mensajes de OMCI del alta de Carmen, como haría un analizador de tráfico. Todo pasa en tu computadora; necesitas **Python 3**, que se instala gratis desde python.org (en macOS y Linux suele venir instalado). Copia este programa en un archivo llamado `omci.py`:

```
import sys

TIPOS = {4: "Create (crear)", 6: "Delete (borrar)", 8: "Set (escribir)", 9: "Get (leer)",
         13: "MIB upload (enviar el catalogo)", 15: "MIB reset (empezar de cero)", 25: "Reboot (reiniciar)"}
PIEZAS = {2: "ONU data", 256: "ONU-G", 262: "T-CONT", 263: "ANI-G", 268: "GEM port network CTP",
          266: "GEM interworking TP", 45: "MAC bridge service profile", 47: "MAC bridge port", 329: "VEIP"}
MENSAJES = [
    "0001 4F 0A 0002 0000" + "00" * 32 + "00000028" + "00000000",
    "0011 48 0A 0106 8001 8000 010A" + "00" * 28 + "00000028" + "00000000",
    "0012 44 0A 010C 03F5 03F5 8001 03 0000 0000 0000 0000 00" + "00" * 18 + "00000028" + "00000000",
]

def leer(hexa):
    b = bytes.fromhex(hexa.replace(" ", ""))
    tci = int.from_bytes(b[0:2], "big")
    tipo = b[2]
    clase = int.from_bytes(b[4:6], "big")
    inst = int.from_bytes(b[6:8], "big")
    datos = b[8:40]
    print(f"{len(b)} bytes | transaccion {tci} | formato {'basico' if b[3] == 0x0A else 'extendido'}")
    print(f"  orden: {TIPOS.get(tipo & 0x1F, tipo & 0x1F)} | pide respuesta: {'si' if tipo & 0x40 else 'no'}")
    print(f"  pieza: clase {clase} ({PIEZAS.get(clase, 'otra')}) | instancia {inst} (0x{inst:04X})")
    if clase == 268 and tipo & 0x1F == 4:
        print(f"  Port-ID {int.from_bytes(datos[0:2], 'big')} | apunta al T-CONT 0x{int.from_bytes(datos[2:4], 'big'):04X} | sentido {datos[4]} (3 = los dos)")
    if clase == 262 and tipo & 0x1F == 8:
        print(f"  mascara de atributos 0x{int.from_bytes(datos[0:2], 'big'):04X} | Alloc-ID {int.from_bytes(datos[2:4], 'big')}")
    print()

for m in (sys.argv[1:] or MENSAJES):
    leer(m)
```

Después, en la carpeta donde guardaste el archivo:

```
# Windows
python omci.py

# macOS y Linux
python3 omci.py
```

1. Mira el primer mensaje: es un `MIB reset` sobre la pieza de clase 2, la que guarda los datos generales de la ONT.
2. Mira el segundo: un `Set` sobre la pieza 262 (un T-CONT, la fila de turnos de subida) que le escribe el Alloc-ID 266.
3. Mira el tercero: un `Create` de la pieza 268, el canal GEM 1013, que apunta al T-CONT del segundo mensaje.

**Qué observar:** los tres mensajes miden 48 bytes, aunque el primero casi no tiene contenido: el formato básico es de tamaño fijo y se rellena con ceros. Fíjate en el tipo de mensaje: `4F`, `48` y `44` tienen encendido el bit `0x40`, que significa «respóndeme». Y mira cómo el tercer mensaje no repite nada del segundo: solo **apunta** a él, con el número `0x8001`. Así se arma todo en OMCI: piezas que apuntan a otras piezas. La cola de estos ejemplos lleva el código de control de errores en cero, porque el programa no lo revisa; en la fibra real, la ONT descartaría un mensaje con un código incorrecto.

## Las entidades gestionadas (G.988): el catálogo de piezas de la ONT

Cada pieza del catálogo se llama **entidad gestionada** (*managed entity*, ME). Tiene cuatro cosas:

- Una **clase** (*class*): un número fijo en la norma que dice qué tipo de pieza es. La 268 es siempre un canal GEM; la 11, siempre un puerto Ethernet de la casa.
- Un **número de instancia** (*instance*): cuál de las piezas de esa clase. Una ONT con cuatro puertos de red tiene cuatro instancias de la clase 11.
- **Atributos** (*attributes*): los datos de la pieza, como el número de un canal, una velocidad o un estado. Algunos se pueden leer y escribir; otros, solo leer.
- **Órdenes que acepta** (*actions*): crear, borrar, escribir, leer, y algunas especiales, como reiniciar o recibir un firmware nuevo.

Al conjunto de todas las piezas de una ONT se le llama su **MIB** (*Management Information Base*, base de información de gestión). La OLT guarda una copia de la MIB de cada ONT y la ONT guarda la suya, y las dos tienen que coincidir.

### Las piezas que la ONT trae y las que la OLT crea

Hay dos tipos de piezas, y conviene distinguirlas porque fallan distinto:

**Las que la ONT crea sola al arrancar**, porque describen su propio hardware. La OLT no puede inventar un puerto que la caja no tiene, así que la ONT se presenta con estas piezas ya creadas:

| Clase | Nombre en la norma | Qué representa en la ONT de Carmen |
|---|---|---|
| 256 | ONU-G | La ONT entera: fabricante, número de serie, estado y el LOID del capítulo 5 |
| 263 | ANI-G | El lado óptico: el puerto de fibra, con la potencia que recibe y que manda |
| 262 | T-CONT | Las filas de turnos de subida; vienen vacías y la OLT les escribe su Alloc-ID |
| 11 | PPTP Ethernet UNI | Cada uno de los cuatro puertos de red de la casa |
| 53 | PPTP POTS UNI | El puerto del teléfono |
| 329 | VEIP | La puerta hacia el router interno de la ONT |
| 7 | Software image | Las dos copias del firmware: la que corre y la de respaldo |

Las siglas raras tienen traducción. **ANI** (*Access Network Interface*, interfaz de la red de acceso) es el lado que mira a la calle; **UNI** (*User Network Interface*, interfaz de red del usuario), el que mira a la casa; **PPTP** (*Physical Path Termination Point*, punto de terminación del camino físico) quiere decir «un conector de verdad». **POTS** (*Plain Old Telephone Service*, el servicio telefónico de siempre) es el puerto del teléfono. Y **VEIP** (*Virtual Ethernet Interface Point*, punto de interfaz Ethernet virtual) es un puerto que no se ve: la conexión interna entre la parte óptica de la ONT y su router.

**Las que la OLT crea en cada alta**, porque describen el servicio:

| Clase | Nombre en la norma | Qué hace |
|---|---|---|
| 268 | GEM port network CTP | Un canal GEM, con su número y la fila de turnos (T-CONT) en que sube |
| 266 | GEM interworking TP | La salida de un canal GEM hacia el resto de la ONT |
| 45 | MAC bridge service profile | Un **puente** (*bridge*), el equipo interno que une canales y puertos, como un pequeño switch |
| 47 | MAC bridge port configuration data | Cada puerto de ese puente: de un lado los canales, del otro los puertos de la casa |
| 171 | Extended VLAN tagging operation configuration data | Las reglas de etiquetas: qué **VLAN** (*Virtual Local Area Network*, red de área local virtual, la etiqueta que separa el tráfico de cada servicio) poner, quitar o cambiar |
| 340 | TR-069 management server | La dirección del servidor de gestión remota, para que el router sepa a quién llamar |

La lista completa de la norma tiene cientos de clases: para la voz, para la TV, para la calidad de servicio, para contadores de errores, para alarmas. Una ONT real tiene, después del alta, entre cien y varios cientos de piezas.

### Cómo empieza la conversación: borrar, leer y comparar

Cuando una ONT queda autorizada, la OLT no supone nada sobre lo que tiene adentro. Hace tres cosas en orden:

1. **`MIB reset`**: le pide a la ONT que borre todas las piezas que creó la OLT en otra ocasión y vuelva a su estado de fábrica, con solo sus piezas de hardware.
2. **`MIB upload`**: le pide que le mande la lista completa de las piezas que tiene, una por una. Así la OLT sabe cuántos puertos, cuántas filas de turnos y qué versión de firmware tiene esta caja en particular.
3. **Crear y escribir**: con eso a la vista, crea las piezas del servicio y escribe sus atributos.

Para no repetir todo esto cada vez, la ONT lleva un contador, el **MIB data sync**, en la pieza de clase 2 (*ONU data*). Cada cambio que la OLT hace lo incrementa. Si un día la OLT pregunta el contador y no coincide con el suyo, sabe que las dos copias se separaron y vuelve a sincronizar. En las pantallas de algunas OLT, ese estado aparece como una ONT «en línea, pero sin sincronizar».

## Armar un servicio: puerto, canal, VLAN y perfil unidos por OMCI

El curso de OLT describe el servicio de Carmen con dos **perfiles** (*profiles*), las plantillas que se escriben una vez y se aplican a miles de casas: el perfil de línea «LINEA-500», que dice qué filas de turnos y qué canales tiene la casa, y el perfil de servicio «SRV-HGU», que dice qué sale por cada puerto de la ONT. Están en su capítulo 6, [Perfiles](https://aaramirez.github.io/olt/06-perfiles.html). Lo que hace la OLT al dar el alta es **traducir esos perfiles a piezas de OMCI**.

Para el servicio de Internet de Carmen, la cadena queda así, desde la fibra hacia la casa:

1. **ANI-G**, el puerto de fibra. Ya existía.
2. **T-CONT** número `0x8001`, la segunda fila de turnos de la ONT. Ya existía; la OLT le escribe el **Alloc-ID** 266, el número con que la OLT le da turnos de subida en cada trama.
3. **Canal GEM 1013** (clase 268), creado por la OLT, que apunta a ese T-CONT. Es el GEM 1 de Internet que el capítulo 7 sigue hasta la casa; 1013 es su número en la fibra. Por él viaja todo el tráfico de Internet de Carmen, en los dos sentidos.
4. **Salida del canal** (clase 266), creada por la OLT, que entrega lo que llega por el canal 1013 al puente.
5. **Puente** (clase 45) con sus **puertos** (clase 47), creados por la OLT: de un lado, la salida del canal 1013; del otro, el VEIP.
6. **Reglas de etiquetas** (clase 171), creadas por la OLT: lo que viene del router se marca con la VLAN 100 antes de subir, y a lo que baja se le quita.
7. **VEIP** (clase 329), la puerta hacia el router interno. Ya existía. Del VEIP para adentro empieza el mundo del router, que el capítulo 7 recorre.

La voz y la gestión se arman igual, con otras piezas: la voz en el canal GEM 1014 (el GEM 2 del capítulo 7), sobre la primera fila de turnos (T-CONT `0x8000`, Alloc-ID 265), con la VLAN 30 y las piezas de voz que configuran el teléfono; la gestión en el canal GEM 1015 (el GEM 3), sobre la misma fila, con la VLAN 50 y la pieza 340, que le dice al router la dirección del servidor de gestión remota. Los números de canal y de turno siguen el ejemplo del curso de OLT; en una red real los elige la OLT.

*Diagrama: **El alta de Carmen por OMCI, mensaje por mensaje.** Dos participantes: la OLT y la ONT de la casa 214; el tiempo corre hacia abajo. En el **inicio** (① y ②), la OLT pide `MIB reset` y la ONT confirma. En el **inventario** (③ y ④), la OLT pide `MIB upload` y la ONT le manda la lista de sus piezas de hardware: la ONT, el puerto de fibra, dos T-CONT, cuatro puertos de red, el teléfono y el VEIP. En el **armado de Internet** (⑤ a ⑨), la OLT escribe el Alloc-ID 266 en el T-CONT `0x8001`, crea el canal GEM 1013, su salida, el puente con sus puertos y las reglas de la VLAN 100; cada orden recibe su respuesta «hecho». En **voz y gestión** (⑩), lo mismo con los canales 1014 y 1015, más la dirección del servidor de gestión. En el **cierre** (⑪), la OLT lee el contador de sincronización y lo compara con el suyo. Todas las flechas viajan por el canal OMCI, sin IP; a la derecha, cuántos mensajes cuesta cada fase en este ejemplo simplificado. En una ONT real son varias decenas más.* ([ver el diagrama](https://aaramirez.github.io/ont/06-omci.html#06-diagrama-3))

Mira el árbol de piezas tal como queda después del alta y recorre cada servicio.

> **Laboratorio interactivo: Árbol OMCI**
>
> Recorre las piezas de la ONT de Carmen después del alta. Elige un servicio (Internet, voz o gestión) y mira qué cadena de piezas lo lleva, desde el puerto de fibra hasta el puerto de la casa. Toca cualquier pieza para ver su clase, su número, quién la crea y sus atributos más importantes. Fíjate en cuáles venían de fábrica y cuáles creó la OLT.
>
> Borde punteado: pieza que la ONT trae de fábrica. Borde lleno: pieza que crea la OLT. Toca una pieza (o selecciónala con Tab y Enter) para ver sus datos.
>
> Se usa en la página: https://aaramirez.github.io/ont/06-omci.html#06-lab-1

## Lo que pasa cuando la ONT no entiende una pieza

Cada respuesta de la ONT trae un **resultado** (*result*). Los más comunes son pocos y conviene reconocerlos, porque aparecen en los registros de las OLT cuando algo falla:

| Código | Qué dice la ONT | Qué suele significar |
|---|---|---|
| 0 | Hecho | Todo bien |
| 1 | Error al procesar | La ONT entendió la orden, pero algo falló al ejecutarla |
| 2 | Orden no soportada | La ONT no sabe hacer esa orden sobre esa pieza |
| 3 | Error de parámetro | Un valor fuera de rango o con formato inesperado |
| 4 | Pieza desconocida | La ONT no tiene esa clase en su catálogo |
| 5 | Instancia desconocida | La clase existe, pero no esa pieza con ese número |
| 6 | Ocupada | La ONT no puede atender ahora; la OLT reintenta |
| 7 | La instancia ya existe | La OLT intenta crear algo que ya estaba |
| 9 | Atributos fallidos o desconocidos | Algunos datos se aplicaron y otros no |

Cuando una respuesta trae un error, la OLT suele detener el alta en ese punto. La ONT queda **en línea**, con luz, número y autenticación correctos, pero **sin el servicio completo**: en el gestor aparece como «configuración fallida» o algo parecido. Desde la casa, el síntoma depende de qué pieza faltó: puede no andar nada, o andar Internet y no el teléfono.

> **Laboratorio interactivo: La pieza que falta**
>
> Las piezas del alta de Carmen están todas en su lugar y los tres servicios andan. Quita una pieza (el canal GEM de la voz, las reglas de etiquetas, el puente, el T-CONT de Internet o la dirección del servidor de gestión) y mira qué servicio deja de funcionar, qué ve el técnico en las luces, qué ve el cliente y qué resultado de OMCI aparecería en la OLT. Después vuelve a ponerla.
>
> Se usa en la página: https://aaramirez.github.io/ont/06-omci.html#06-lab-2

### El origen de los problemas entre marcas

Si OMCI es una norma, ¿por qué una ONT de una marca a veces no funciona con la OLT de otra, como la ONT de la marca C en la OLT de la marca A del capítulo 3? Por cuatro razones, todas relacionadas con el catálogo:

- **La norma es enorme y tiene opciones.** G.988 ocupa cientos de páginas y muchas piezas son opcionales. Una OLT puede usar una pieza que la ONT no implementó, y la respuesta es «pieza desconocida».
- **Hay más de una forma de armar lo mismo.** Las etiquetas de VLAN, por ejemplo, se pueden manejar con dos clases distintas, y una OLT puede esperar una y la ONT tener la otra. O una OLT arma Internet a través del VEIP, como una ONT con router, y la ONT es de las que solo hacen de puente.
- **Hay piezas propias de cada fabricante.** La norma reserva rangos de números de clase para piezas que cada marca define a su gusto, por ejemplo para su Wi-Fi o sus contadores. Una OLT que usa las piezas propias de su marca no se entiende con una ONT de otra.
- **Hay lecturas distintas de la misma frase.** Dos ingenieros leen el mismo párrafo de la norma y lo implementan distinto: el orden de los bytes de un campo, un valor por defecto, qué pasa si se escribe un atributo que no cambia.

Para reducir esas diferencias, el **Broadband Forum**, el consorcio de la industria de banda ancha, publica planes de prueba de interoperabilidad para GPON, como el TR-255, y organiza pruebas entre fabricantes. Pero la última palabra la tiene la prueba de la pareja concreta, con los firmwares concretos, en el laboratorio del operador. El capítulo 3 de este curso trata ese trabajo, la **homologación**, y por qué conviene hacerla antes de comprar miles de equipos.

> **Un caso real.** Un operador FTTH de la región incorporó un segundo modelo de ONT, de una marca distinta de la de su OLT, para bajar costos. En el laboratorio, Internet funcionó al primer intento y el modelo se aprobó. En la calle, a las pocas semanas, aparecieron reclamos de teléfonos mudos solo en las casas con ese modelo. El registro de la OLT mostró la causa: al crear una de las piezas de la voz, la ONT respondía «error de parámetro» por un valor que su firmware no aceptaba, y la OLT dejaba la línea a medias. La prueba de laboratorio solo había probado Internet. La solución fue una nueva versión del firmware de la ONT, y la lección quedó escrita en el plan de homologación del operador: se prueba cada servicio, no solo el primero que anda.

## OMCI frente a TR-069: quién configura qué

La ONT de Carmen tiene dos gestores. Uno es la OLT, por OMCI. El otro es el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), el servidor de gestión remota con el que la ONT conversa por **TR-069**, la norma del Broadband Forum que trata el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Si los dos tocaran lo mismo, se pisarían. Por eso el Broadband Forum describe en su informe **TR-142** cómo repartirse la ONT, y la frontera es una pieza que ya conoces: el **VEIP**.

- **De la fibra hasta el VEIP manda OMCI.** Las filas de turnos, los canales GEM, el puente, las etiquetas de VLAN de cada servicio, los puertos físicos cuando la ONT es puente, las alarmas y contadores ópticos y, si el operador quiere, el firmware.
- **Del VEIP hacia adentro manda TR-069.** El router: el Wi-Fi con su nombre y su clave, la sesión de Internet con su usuario y su clave, el reparto de direcciones de la casa, el cortafuegos, la cuenta de voz en muchos casos y el firmware a gran escala.

Hay un punto de contacto: la pieza 340 de OMCI, por la que la OLT le entrega al router la dirección del ACS. Así la ONT sabe a quién llamar sin que nadie la escriba a mano. Cómo sigue esa llamada, con el primer aviso de la ONT al ACS, está en el capítulo 7 de «Gestión remota de equipos», [Aprovisionamiento sin tocar](https://aaramirez.github.io/gestion-remota-de-equipos/07-aprovisionamiento-sin-tocar.html), y el reparto completo entre los dos gestores, en su capítulo 2, [Quién configura qué](https://aaramirez.github.io/gestion-remota-de-equipos/02-quien-configura-que.html).

*Diagrama: **Dos gestores, una ONT.** La ONT de Carmen dibujada por dentro, sobre la franja de la casa. A la derecha, el lado de la fibra, con el puerto óptico (ANI-G), los T-CONT, los canales GEM, el puente y las reglas de VLAN, todo en verde y rodeado por un borde que dice «lo configura la OLT por OMCI». En el medio, el VEIP como una puerta. A la izquierda, el router interno, el Wi-Fi, el reparto de direcciones, la sesión de Internet y el cortafuegos, en rosado y rodeados por un borde que dice «lo configura el ACS por TR-069». Arriba a la derecha, la OLT, unida a la ONT por la fibra; arriba a la izquierda, el ACS, unido a la ONT por una línea punteada que entra por el canal de gestión. Una flecha fina sale de la pieza 340 con la dirección del ACS. Abajo, la regla: OMCI hasta el VEIP, TR-069 desde el VEIP.* ([ver el diagrama](https://aaramirez.github.io/ont/06-omci.html#06-diagrama-4))

Para una ONT puente, de las que el capítulo 1 llama **SFU** (*Single Family Unit*, unidad unifamiliar), no hay router ni VEIP: OMCI configura todo, hasta el puerto de red por donde sale la conexión hacia el router del cliente, y el ACS, si existe, gestiona ese otro equipo.

### Práctica (en el navegador): La frontera en el documento del Broadband Forum

Vas a buscar en el informe técnico TR-142 la frontera entre OMCI y TR-069. Es un documento público y gratuito.

1. Abre [el informe TR-142 del Broadband Forum](https://www.broadband-forum.org/pdfs/tr-142-3-0-0.pdf) (en inglés, PDF).
2. Busca (Ctrl+F) `VEIP` y mira las figuras donde aparece: separan lo que gestiona la OLT de lo que gestiona el ACS.
3. Busca `OMCI` y `TR-069 management server` y mira cómo la OLT le entrega al equipo la dirección de su servidor de gestión.
4. Busca `MIB` para ver cómo el documento llama a cada lado de la frontera.

**Qué observar:** el documento dibuja la ONT con dos zonas, una gestionada por OMCI desde la OLT y otra por TR-069 desde el ACS, unidas por el VEIP, como en el diagrama de este capítulo. Verás que reconoce varias formas de repartir la gestión según el tipo de equipo y que deja algunas decisiones al operador. No hace falta leerlo entero: con las figuras alcanza para ver que la frontera la fija la industria, no cada fabricante.

> **En la práctica.** Cuando una ONT está en línea, con buena potencia, y el cliente no tiene un servicio, conviene mirar la configuración por OMCI antes de mandar a nadie: muchas OLT y gestores muestran si el alta terminó o quedó a medias, y en qué pieza. Si falta Internet, pero el teléfono anda, la parte óptica está bien y el problema está en las piezas o el perfil de Internet. Si la configuración está completa y falla el Wi-Fi o la sesión, el problema ya no es de la OLT: está del VEIP para adentro, en el ACS o en el BNG.

A las diez y diecisiete, la barra del celular de Jorge llega al final: «servicio configurado». La ONT de Carmen tiene ahora sus tres canales con sus etiquetas, y su router ya sabe a qué servidor de gestión llamar. Lo que pasa con cada servicio de la puerta de la ONT para adentro, la sesión de Internet, el teléfono y la TV, es el tema del capítulo 7.

La idea con la que cierra este capítulo: **la OLT no le manda a la ONT una configuración de texto: le manda piezas y conexiones de un catálogo que los dos conocen.**

### Pruébate

- **¿Por qué se dice que OMCI funciona sin dirección IP, y qué ventaja tiene?**
  Respuesta: Porque sus mensajes viajan directamente en un canal GEM de la PON, sin Ethernet ni IP. Así la OLT puede configurar la ONT apenas se activa, aunque la ONT no tenga dirección o su router esté roto.
- **¿Qué es una entidad gestionada y qué tiene?**
  Respuesta: Una pieza del catálogo de la norma G.988. Tiene una clase (qué tipo de pieza es), un número de instancia (cuál de ellas), atributos (sus datos) y las órdenes que acepta.
- **¿Qué piezas crea la ONT sola y cuáles crea la OLT?**
  Respuesta: La ONT crea las que describen su hardware: la propia ONT (ONU-G), el puerto óptico (ANI-G), los T-CONT, los puertos de la casa y el VEIP. La OLT crea las del servicio: los canales GEM, sus salidas, los puentes, sus puertos y las reglas de VLAN.
- **¿Para qué sirven el MIB reset, el MIB upload y el contador MIB data sync?**
  Respuesta: El reset deja la ONT con solo sus piezas de fábrica; el upload le cuenta a la OLT qué piezas tiene esa ONT; el contador permite saber si la copia de la OLT y la de la ONT siguen iguales sin repasarlas todas.
- **Una ONT está en línea y con buena potencia, pero la OLT dice «configuración fallida» y el registro muestra el resultado 4 al crear una pieza. ¿Qué pasó?**
  Respuesta: La ONT no tiene esa clase de pieza en su catálogo: la OLT usa una pieza que ese modelo no implementa. Es un problema de interoperabilidad, no de la fibra.
- **¿Qué configura OMCI y qué configura TR-069 en una ONT con router?**
  Respuesta: OMCI configura desde la fibra hasta el VEIP: turnos, canales GEM, puente y VLAN. TR-069 configura del VEIP hacia adentro: el router, el Wi-Fi, la sesión y el resto de la red de la casa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código de control de errores CRC y cómo descubre que un mensaje llegó dañado?
   Pista: busca «CRC-32 cómo funciona».
2. ¿Qué es SNMP y qué tiene en común su MIB con la MIB de OMCI?
   Pista: busca «SNMP MIB OID».
3. ¿Qué es un switch o puente Ethernet y cómo aprende por qué puerto está cada equipo?
   Pista: busca «MAC learning tabla de direcciones switch».
4. ¿Por qué el firmware de una ONT viene en dos copias y cómo se cambia de una a otra sin dejar el equipo inservible?
   Pista: busca «dual image firmware commit activate OMCI».
5. ¿Qué son NETCONF y YANG, y por qué la industria intenta usarlos también para gestionar ONT?
   Pista: busca «Broadband Forum TR-385 YANG ONU».

### Para saber más

- [Recomendación UIT-T G.988: la especificación de OMCI (inglés)](https://www.itu.int/rec/T-REC-G.988) · norma
- [GEM y T-CONT: los canales y las filas de la PON, capítulo 4 del curso OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html) · lectura
- [Perfiles, capítulo 6 del curso OLT](https://aaramirez.github.io/olt/06-perfiles.html) · lectura
- [TR-142: marco para equipos PON gestionados con TR-069 (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-142-3-0-0.pdf) · norma
- [TR-255: plan de pruebas de interoperabilidad de GPON (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-255-1-0-0.pdf) · norma
- [omci-lib-go: las piezas de OMCI en código abierto, del proyecto VOLTHA (inglés)](https://github.com/opencord/omci-lib-go) · herramienta

---

# Internet, voz y TV: los servicios que entrega la ONT

*Por la misma fibra llegan a la casa Internet, teléfono, televisión y la gestión del operador, y la ONT los mantiene separados de punta a punta. Este capítulo abre la caja por el lado de los servicios: qué conexión arma la ONT para cada uno, por qué puerto sale cada servicio y por qué el teléfono puede quedar mudo mientras Internet sigue andando.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/07-servicios-de-la-ont.html.

Un mes después de la instalación, Carmen, la clienta de la casa 214 de Las Acacias, sumó la televisión a su plan de 500 Mbps con teléfono fijo. Jorge, el técnico de Fibra Ejemplo, volvió con un decodificador, lo conectó al cuarto puerto de la ONT con un cable de red y, en cinco minutos, el televisor de la sala mostraba los canales. No tocó la fibra ni cambió la caja: la ONT ya sabía hacer TV. Solo faltaba que alguien se lo pidiera.

Dos semanas más tarde, Carmen llamó al centro de atención: «El teléfono no tiene tono, pero Internet anda perfecto». Del otro lado atendió Lucía, y para ella esa frase dice mucho. Si un servicio anda y el otro no, la fibra está bien, la ONT está encendida y registrada en la central, y el problema está en algo que solo usa el teléfono. Para entender qué es ese «algo» hay que mirar cómo arma la ONT cada servicio por dentro. De eso trata este capítulo.

## Una conexión por servicio dentro de la ONT

Hasta ahora el curso miró la ONT de la puerta para afuera: cómo se activa (capítulo 4), cómo demuestra quién es (capítulo 5) y cómo la OLT le arma sus piezas por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU) en el capítulo 6. Ahora toca mirar de la puerta para adentro: qué hace la ONT con lo que llega.

> **Imagínalo así.** Piensa en un edificio de oficinas con una sola entrada de servicio. Por esa puerta llegan cuatro tipos de entregas: paquetería para los empleados, la valija del correo certificado, los diarios del día y el técnico de mantenimiento. En la recepción hay cuatro mostradores, uno por tipo de entrega, cada uno con su libro de registro, su horario y su ascensor. Si se rompe el ascensor de la paquetería, los diarios igual llegan a cada piso. Y si el técnico de mantenimiento no puede entrar, nadie en las oficinas se entera hasta que algo necesita un arreglo.

La ONT es esa recepción. Por la fibra llegan, mezclados, los cuatro servicios de Fibra Ejemplo, y la ONT los separa en cuatro **conexiones** independientes, una por servicio. En las pantallas de muchas ONT del mercado se llaman **conexiones WAN** (*WAN connections*), donde **WAN** (*Wide Area Network*, red de área amplia) es el lado que mira hacia el operador; algunos fabricantes las nombran con el número, el servicio, el modo y la VLAN, como `1_INTERNET_R_VID_100`.

Cada conexión se apoya en las piezas que vimos en los cursos vecinos. Dentro de la fibra, cada servicio viaja por su propio canal, un **puerto GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON), con un número que solo conocen la OLT y esa ONT. Al salir de ese canal, la ONT etiqueta cada servicio con su **VLAN** (*Virtual Local Area Network*, red de área local virtual), un número de 12 bits que la red usa para saber qué es cada trama. En la ONT de Carmen, una marca A que la OLT conoce como la ONT 5 del puerto 0/5/3, esos canales son los que el capítulo 6 le armó por OMCI: el 1013, el 1014 y el 1015, que aquí llamamos GEM 1, 2 y 3. Las VLAN son las mismas en todas las ONT de Fibra Ejemplo, como explica el capítulo 7 del curso [OLT](https://aaramirez.github.io/olt/07-vlan-y-servicios.html):

| Servicio | Canal en la fibra | VLAN | Cómo se conecta la ONT | Sale hacia la casa por |
|---|---|---|---|---|
| Internet | GEM 1 (1013) | 100 | Abre una sesión PPPoE con usuario y clave | Puertos LAN 1 a 3 y el Wi-Fi |
| Voz | GEM 2 (1014) | 30 | Pide su propia dirección y se registra con SIP | El puerto de teléfono |
| Gestión | GEM 3 (1015) | 50 | Pide su propia dirección y llama al ACS | Ninguno: es para el operador |
| TV | GEM multicast, compartido | 40 | Escucha los pedidos de canal del decodificador | El puerto LAN 4 |

Fíjate en la última columna. Cada conexión termina en un lugar distinto de la casa, y eso no es casualidad: la ONT **ata** cada puerto a una conexión. A esa atadura se le dice **asignación de puertos** (*port binding*). El puerto 4 de la casa de Carmen está atado a la TV; si ella enchufa ahí su computadora, la computadora no navega, porque ese puerto no lleva a Internet.

*Diagrama: **Cuatro servicios, cuatro caminos dentro de la ONT.** A la izquierda, la fibra que llega a la casa de Carmen, con los cuatro canales que la OLT le abrió: GEM 1, 2 y 3 en los dos sentidos y el GEM multicast de la TV, solo de bajada. En el medio, dentro de la ONT, la conexión de cada servicio con su VLAN y su forma de conectarse: Internet con PPPoE, la voz con SIP, la gestión con TR-069 y la TV con IGMP. A la derecha, dónde termina cada una: los puertos LAN 1 a 3 y el Wi-Fi para Internet, el puerto de teléfono para la voz, el puerto 4 para el decodificador y, para la gestión, ningún puerto: esa conexión la usa la propia ONT para hablar con el ACS. Los colores son los de las capas: verde para el enlace (canales y VLAN), azul para la red y rosa para las aplicaciones.* ([ver el diagrama](https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-diagrama-1))

¿Por qué tanta separación? Por tres razones. **La prioridad**: un paquete de voz que llega tarde ya no sirve, así que la voz viaja en un canal con turnos asegurados y nunca hace fila detrás de una película. **La seguridad**: la conexión de gestión no se ve desde la casa. **El diagnóstico**: cuando falla un servicio, falla en su conexión y los demás siguen, y eso permite encontrar el problema con una sola pregunta.

¿Quién arma estas conexiones? La OLT, por OMCI, arma los canales, las VLAN y la atadura de puertos (capítulo 6); el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) suele cargar después, por TR-069, el usuario de PPPoE, la cuenta de voz y el Wi-Fi. El reparto exacto es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

## Internet: la ONT abre la sesión PPPoE o pide dirección por IPoE

Cuando la ONT es también el router de la casa, como la de Carmen, Internet necesita un paso más que los demás servicios: alguien tiene que **pedir permiso** para entrar a Internet. Ese permiso lo da el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo de la red del operador que reconoce a cada cliente, le da su dirección y le aplica la velocidad del plan. La ONT es la que pide. Hay dos formas de hacerlo, y cada operador elige una.

**Con usuario y clave: PPPoE.** **PPPoE** (*PPP over Ethernet*, PPP sobre Ethernet) toma un protocolo de la época de los módems telefónicos, **PPP** (*Point-to-Point Protocol*, protocolo punto a punto), y lo hace viajar por Ethernet. Lo describe la [RFC 2516](https://www.rfc-editor.org/rfc/rfc2516) de la **IETF** (*Internet Engineering Task Force*, grupo de trabajo de ingeniería de Internet). La ONT de Carmen tiene cargados un usuario, como `c214@fibraejemplo`, y una clave. Al encenderse, y cada vez que la sesión se cae, hace esto:

1. **Busca un BNG.** Manda por la VLAN 100 un mensaje a todos, el **PADI** (*PPPoE Active Discovery Initiation*, inicio del descubrimiento): «¿hay algún servidor de PPPoE?».
2. **Recibe una oferta.** El BNG contesta con un **PADO** (*Offer*, oferta). Si contestan varios, la ONT elige uno.
3. **Pide la sesión.** La ONT manda un **PADR** (*Request*, pedido) a ese BNG.
4. **Recibe su número de sesión.** El BNG contesta con un **PADS** (*Session-confirmation*, confirmación), que trae un número de sesión. Desde ahí, cada trama de Internet de la casa lleva ese número.
5. **Acuerda las reglas.** Con **LCP** (*Link Control Protocol*, protocolo de control del enlace), los dos se ponen de acuerdo en el tamaño máximo de los paquetes y en cómo se va a autenticar la ONT.
6. **Se identifica.** La ONT manda el usuario y la prueba de que conoce la clave, con **PAP** (*Password Authentication Protocol*, protocolo de autenticación por contraseña) o, mejor, con **CHAP** (*Challenge-Handshake Authentication Protocol*, protocolo de autenticación por desafío), que no manda la clave sino una respuesta calculada con ella. El BNG consulta con sus servidores y dice sí o no.
7. **Recibe su dirección.** Con **IPCP** (*IP Control Protocol*, protocolo de control de IP), el BNG le da a la ONT su dirección pública, como `203.0.113.25`, y los servidores de nombres que debe usar.

Desde ese momento, la ONT y el BNG se mandan cada pocos segundos un pequeño «¿sigues ahí?» (los mensajes de eco de LCP). Si varios seguidos no tienen respuesta, la ONT da la sesión por muerta y vuelve a empezar desde el paso 1. En la pantalla de la ONT, la conexión de Internet dice «conectada» o «desconectada»; en el frente, la luz de Internet suele encenderse solo cuando la sesión está arriba.

**Sin usuario ni clave: IPoE.** En **IPoE** (*IP over Ethernet*, IP sobre Ethernet), la ONT no se presenta con usuario: pide una dirección con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), el mismo protocolo que usa un celular para pedir dirección en el Wi-Fi de la casa, con sus cuatro mensajes: descubrir, ofrecer, pedir y confirmar. ¿Cómo sabe entonces el BNG quién es? Por la línea: la OLT agrega al pedido la ubicación del puerto y de la ONT, o la red ya lo sabe por la VLAN propia de ese cliente. El cliente queda identificado por **dónde** está conectado, no por **qué clave** sabe. El capítulo 10 del curso OLT explica cómo la OLT agrega ese dato.

*Diagrama: **Abrir Internet, visto desde la ONT.** Tres participantes: la ONT de la casa 214 (la 0/5/3/5 de la OLT), la OLT y el BNG; el tiempo corre hacia abajo. Arriba, PPPoE: en el **descubrimiento** (① a ④) la ONT busca un BNG con un PADI, recibe la oferta, pide la sesión y recibe su número; en la **sesión** (⑤ a ⑦) acuerdan las reglas con LCP, la ONT se identifica con CHAP y recibe su dirección con IPCP; después se mandan ecos para saber que el otro sigue ahí. Abajo, para comparar, IPoE: los cuatro mensajes de DHCP, con la OLT agregando la ubicación de la línea al pedido. Las flechas verdes son de la capa de enlace y las azules, de la capa de red; la OLT solo deja pasar los mensajes por la VLAN 100, salvo el dato de la línea que agrega en IPoE. Lo que pasa del otro lado del BNG, con sus servidores, está en el curso «BNG».* ([ver el diagrama](https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-diagrama-2))

Lo que hace el BNG con esos mensajes es tema del curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html), en sus capítulos 3 y 4. Para la ONT, lo que importa es que **el usuario y la clave están cargados en ella**, y que un error en esos datos deja la luz de la fibra perfecta y a Carmen sin Internet.

PPPoE tiene un costo pequeño que se nota en un lugar inesperado. Cada trama de la sesión lleva 8 bytes más de cabecera, así que el paquete más grande que cabe ya no es de 1.500 bytes, el tamaño normal de Ethernet, sino de 1.492. A ese tamaño máximo se le dice **MTU** (*Maximum Transmission Unit*, unidad máxima de transmisión). Algunos operadores agrandan las tramas de su red para devolverle al cliente los 1.500 bytes completos, una opción que describe la [RFC 4638](https://www.rfc-editor.org/rfc/rfc4638). Puedes buscar tu propio límite.

### Práctica (en la terminal): ¿Cuál es el paquete más grande que sale de tu casa?

Vas a mandar unos pocos `ping` de distinto tamaño marcados como «no fragmentar» y ver cuál es el más grande que pasa. No cambia nada en tu red.

```
# Windows
ping -n 2 -f -l 1472 1.1.1.1
ping -n 2 -f -l 1464 1.1.1.1
ping -n 2 -f -l 1400 1.1.1.1

# macOS
ping -c 2 -D -s 1472 1.1.1.1
ping -c 2 -D -s 1464 1.1.1.1
ping -c 2 -D -s 1400 1.1.1.1

# Linux
ping -c 2 -M do -s 1472 1.1.1.1
ping -c 2 -M do -s 1464 1.1.1.1
ping -c 2 -M do -s 1400 1.1.1.1
```

1. El número es el tamaño de los datos del `ping`. Súmale 28 bytes de cabeceras (20 de IP y 8 de ICMP) para obtener el tamaño del paquete: 1.472 da un paquete de 1.500, y 1.464, uno de 1.492.
2. Anota cuál es el primero que recibe respuesta. Si el sistema dice «Es necesario fragmentar» o «Message too long», ese tamaño no pasó.
3. Si ninguno pasa, prueba con números más chicos (1.300, 1.200) hasta encontrar uno que sí.

**Qué observar:** si pasa el de 1.472, tu camino admite paquetes de 1.500 bytes: tu conexión es IPoE o una sesión PPPoE con tramas agrandadas. Si falla el de 1.472 y pasa el de 1.464, el límite es de 1.492: la huella típica de una sesión PPPoE como la de Carmen. Si el límite es todavía menor, hay otro túnel en el camino, como una VPN o el Wi-Fi de una oficina con sus propias reglas. En redes móviles el resultado cambia. Algunos servidores no contestan `ping`; `1.1.1.1` suele hacerlo.

## Voz: el puerto de teléfono y el cliente SIP de la ONT

El teléfono de Carmen es el mismo aparato de siempre, con su cable en espiral, conectado a un conector que la ONT tiene atrás, más chico que los de red. Ese puerto se llama **FXS** (*Foreign Exchange Station*, estación de intercambio externo), un nombre heredado de la telefonía clásica que quiere decir «aquí se enchufa un teléfono». Del otro lado del cable, el teléfono cree que está conectado a una central telefónica de las de antes. Para que lo crea, la ONT hace todo lo que hacía esa central:

- **Da el tono** cuando Carmen levanta el auricular.
- **Hace sonar el timbre** con la tensión que necesita la campanilla del teléfono.
- **Entiende las teclas**: los tonos que suenan al marcar, llamados **DTMF** (*Dual-Tone Multi-Frequency*, multifrecuencia de dos tonos).
- **Convierte la voz** en datos y al revés: toma la señal del micrófono, la digitaliza con un **códec** (*codec*, codificador-decodificador), casi siempre **G.711**, que usa 64 kbps (kilobits por segundo), y la manda en paquetes.

Todo eso lo hace una parte de la ONT que, si fuera una caja aparte, se llamaría **ATA** (*Analog Telephone Adapter*, adaptador de teléfono analógico). En la ONT de Carmen viene adentro.

Pero digitalizar la voz no alcanza: hay que **armar las llamadas**. Para eso la ONT habla **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión), la norma de la IETF ([RFC 3261](https://www.rfc-editor.org/rfc/rfc3261)) con la que se arman casi todas las llamadas por Internet. La ONT es un **cliente SIP** (*SIP user agent*, agente de usuario SIP), igual que una aplicación de llamadas en un celular. Del otro lado está la **plataforma de voz** del operador, el conjunto de servidores que hace hoy el trabajo de la antigua central.

La conexión de voz de la ONT tiene sus propios datos, separados de los de Internet: su propia dirección IP, que pide por DHCP en la VLAN 30; la dirección de la plataforma de voz; el número de teléfono de Carmen, y una clave de voz que no es la de PPPoE. Esos datos se los carga la OLT por OMCI o el ACS por TR-069, según el operador. En el árbol de parámetros que usa el ACS viven en la rama `Device.Services.VoiceService`, que define la norma **TR-104** del Broadband Forum.

Con esos datos, el trabajo de la ONT con la voz tiene dos momentos:

1. **Registrarse.** Apenas tiene dirección, la ONT manda un `REGISTER` a la plataforma: «el número de Carmen está aquí, en esta dirección». La plataforma le pide que demuestre que conoce la clave y, si la prueba es buena, contesta `200 OK`. El registro vence, típicamente en una hora, y la ONT lo renueva antes. Mientras el registro esté vigente, la plataforma sabe adónde mandar las llamadas que entran.
2. **Llamar.** Cuando Carmen marca, la ONT manda un `INVITE` con el número de destino; la plataforma contesta `100 Trying` (lo estoy intentando), luego `180 Ringing` (está sonando) y, cuando atienden, `200 OK`. La ONT confirma con un `ACK` y empieza a mandar y recibir la voz en paquetes **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real). Al colgar, uno de los dos manda un `BYE`.

*Diagrama: **La voz de Carmen, del auricular a la plataforma.** Tres participantes: el teléfono de la casa, la ONT con su puerto de teléfono y su cliente SIP, y la plataforma de voz del operador; el tiempo corre hacia abajo. En el **registro** (① y ②), apenas se enciende, la ONT manda un REGISTER con el número de Carmen y la plataforma lo acepta. En la **llamada** (③ a ⑧), Carmen levanta el auricular y la ONT le da tono; marca, la ONT manda un INVITE, recibe «está sonando» y «atendieron», confirma con un ACK y empiezan a ir y venir los paquetes de voz. Las flechas grises entre el teléfono y la ONT son señal eléctrica de telefonía analógica; las rosadas son SIP y la doble, la voz en paquetes RTP. A la derecha, cuántas veces pasa cada fase: el registro, cada hora; la llamada, cada vez que alguien marca.* ([ver el diagrama](https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-diagrama-3))

SIP, los códecs y la plataforma de voz se explican desde cero en «Voz sobre IP», el [capítulo 22 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/22-voz-sobre-ip.html). Para la ONT, conviene recordar tres cosas. La primera: **el tono lo da la ONT, no la plataforma**. Muchas ONT dan tono aunque su registro haya fallado (otras lo cortan o dan un tono distinto, según cómo las configure el operador), así que un teléfono con tono no prueba que la línea funcione. La segunda: **sin registro no hay llamadas**, ni las que salen ni las que entran, aunque Internet ande perfecto. Y la tercera: **sin electricidad no hay voz**. El teléfono de cobre de antes recibía energía de la central; el de Carmen depende del enchufe de la ONT. El capítulo 2 explica qué cambia con una batería de respaldo.

### Práctica (en el navegador): Mira un registro y una llamada SIP de verdad

Vas a abrir una captura pública de ejemplo con una llamada SIP y leerla mensaje por mensaje. Necesitas **Wireshark**, el analizador de tráfico gratuito ([wireshark.org](https://www.wireshark.org/download.html)). No se captura nada de tu red: solo se abre un archivo.

1. Descarga la captura [sip-rtp-g711.pcap](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/sip-rtp-g711.pcap) de la página de capturas de ejemplo de Wireshark y ábrela.
2. Escribe `sip` en la barra de filtro y presiona Enter. Mira la columna *Info*: verás el `INVITE`, las respuestas y el `BYE`.
3. Abre el menú *Telefonía* → *Llamadas VoIP* (*Telephony* → *VoIP Calls*), elige la llamada y aprieta *Diagrama de flujo* (*Flow Sequence*).
4. Cambia el filtro a `rtp` y mira cada cuánto sale un paquete de voz y cuántos bytes lleva.

**Qué observar:** el diagrama de flujo que dibuja Wireshark es el de la figura de esta sección, sin el teléfono analógico: `INVITE`, `100 Trying`, `200 OK`, `ACK`, la voz y el `BYE`. Esta captura la armó un programa de pruebas que atiende al instante, así que no trae el `180 Ringing`, y tampoco un `REGISTER`; en una ONT real, el registro sale apenas se enciende. Los paquetes RTP salen cada 20 milisegundos, 50 por segundo, con 160 bytes de voz cada uno: 160 × 8 × 50 da los 64 kbps de G.711. Es exactamente lo que hace la ONT de Carmen mientras ella habla.

## TV: el decodificador, la VLAN de TV y la salida de RF

La televisión es el servicio más distinto de los cuatro, porque **no viaja por un canal propio de la casa**. Un partido de fútbol lo miran cientos de vecinos a la vez, y mandar una copia por casa llenaría la fibra. Por eso la TV en vivo viaja como **multicast** (difusión a un grupo): una sola copia de cada canal baja por cada puerto de la OLT, y la reciben solo las casas que la pidieron. Cada canal tiene una dirección de grupo, como `239.1.1.11` para el de deportes de Fibra Ejemplo. Dentro de la fibra, esa copia baja por un único **GEM multicast**, el mismo para todas las ONT del puerto, y afuera, por la VLAN 40.

El que pide los canales es el **decodificador** (*set-top box*, STB), la caja que Jorge conectó al puerto 4. Cuando Carmen aprieta un número en el control remoto, el decodificador manda un mensaje **IGMP** (*Internet Group Management Protocol*, protocolo de gestión de grupos de Internet): «quiero unirme al grupo `239.1.1.11`». Cuando cambia de canal, manda otro: «dejo el grupo anterior». La ONT tiene tres trabajos en ese ir y venir:

1. **Revisar el pedido.** La OLT le dejó por OMCI una lista de grupos permitidos según el paquete que pagó Carmen. Si el decodificador pide un canal que no está en la lista, la ONT no lo deja pasar.
2. **Avisar hacia arriba.** La ONT sube el pedido hacia la OLT, que se encarga de que el canal baje al puerto. En muchas ONT, en vez de pasar el mensaje tal cual, la ONT lo lee al pasar (**IGMP snooping**, «espiar IGMP») o lo contesta en nombre de la red (**IGMP proxy**, intermediario IGMP).
3. **Filtrar lo que baja.** Como la luz llega a todas las casas, por el GEM multicast bajan todos los canales que pidió cualquier vecino del puerto. La ONT deja pasar hacia el puerto 4 **solo** los grupos que pidió su decodificador. Si no filtrara, el cable del decodificador recibiría treinta canales a la vez.

*Diagrama: **Cambiar de canal, con la ONT en el medio.** Cuatro participantes: el decodificador de la sala, la ONT, la OLT y la cabecera de TV del operador; el tiempo corre hacia abajo. ① Carmen aprieta un número y el decodificador pide el grupo del canal de deportes con un mensaje IGMP. ② La ONT revisa que ese canal esté en su lista de permitidos y anota que el puerto 4 lo quiere. ③ La ONT sube el pedido hacia la OLT. ④ El canal baja de la cabecera a la OLT por la VLAN 40 y la OLT lo copia al GEM multicast del puerto. ⑤ La ONT, que recibe todos los canales del puerto, deja pasar al puerto 4 solo el de deportes. ⑥ Al cambiar de canal, el decodificador avisa que deja el grupo y la ONT deja de copiarlo. Las flechas azules son IGMP; la morada gruesa, el video.* ([ver el diagrama](https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-diagrama-4))

Lo que pasa en la OLT con esos pedidos está en el capítulo 8 del curso [OLT](https://aaramirez.github.io/olt/08-tv-en-la-olt.html), y cómo funcionan el multicast y la TV por IP en general, en el [capítulo 23 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/23-television-por-ip.html).

Hay una segunda forma de llevar la TV que no usa nada de esto. Algunas ONT tienen una salida coaxial de **RF** (*radio frequency*, radiofrecuencia), la que el capítulo 1 presentó: la central manda los canales como una tercera luz de 1550 nm por la misma fibra, y la ONT la convierte en la señal de antena de siempre, que va directo al televisor sin decodificador. Para la ONT ese servicio es casi pasivo: no hay VLAN, ni pedidos, ni lista de permitidos; cada televisor sintoniza lo que quiera de lo que llega. Si la luz de 1550 nm no llega, no hay TV por RF, aunque Internet y voz anden perfecto.

## Puente o router: qué cambia para cada servicio

El capítulo 1 presentó las dos formas de trabajar de una ONT: **puente** (*bridge*), cuando solo traduce y entrega la conexión tal cual a un router de atrás, y **router**, cuando hace también el trabajo de la casa. Ahora se puede decir con precisión qué cambia, porque la elección no es para toda la caja: **se hace conexión por conexión**. Por eso las pantallas del mercado muestran una `R` (*route*, enrutar) o una `B` (*bridge*, puente) en el nombre de cada conexión.

Supón que el vecino de Carmen, el de la casa 215, tiene un router propio muy bueno y pide usarlo. Fibra Ejemplo pasa **solo la conexión de Internet** de su ONT a modo puente:

- **Internet**: la ONT ya no abre la sesión. Deja pasar la VLAN 100 hacia el puerto 1, y es el router del vecino el que manda el PADI, se identifica con el usuario y la clave y recibe la dirección pública. Las direcciones de la casa y el Wi-Fi también pasan a ser del router del vecino. El Wi-Fi de la ONT se apaga, para que no haya dos redes peleando por el aire.
- **Voz**: no cambia. La conexión de voz sigue en modo router, dentro de la ONT, con su propia dirección y su registro SIP. El teléfono sigue enchufado a la ONT.
- **TV**: casi no cambia. Suele trabajar en puente desde el principio: la ONT deja pasar la VLAN 40 hacia el puerto del decodificador y solo revisa y filtra los pedidos IGMP.
- **Gestión**: no cambia. La ONT sigue hablando con el ACS por la VLAN 50. Lo que cambia es **lo que el ACS puede ver**: la ONT, sí; el router del vecino y su Wi-Fi, no.

*Diagrama: **La misma ONT, en modo router y con Internet en puente.** Dos columnas, una por casa. En la casa 214, la ONT hace de router para Internet: abre la sesión PPPoE, reparte direcciones y da el Wi-Fi. En la casa 215, la conexión de Internet de la ONT está en puente: la VLAN 100 pasa al puerto 1 y el router del cliente abre la sesión, reparte direcciones y da su propio Wi-Fi. Las filas de voz, TV y gestión son iguales en las dos casas, en gris, porque no cambian. Abajo, la fila que más pesa para atención: en la casa 215 el ACS ve la ONT, pero no el Wi-Fi.* ([ver el diagrama](https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-diagrama-5))

La consecuencia práctica es para quien atiende. En una casa con Internet en puente, cuando el cliente dice «Internet anda lento», el agente puede confirmar que la ONT está bien y que la sesión está abierta, pero no puede mirar ni ajustar el Wi-Fi: ese pertenece al router del cliente. Las razones por las que un operador decide una cosa u otra, y la trampa de dos routers en fila, siguen en el capítulo 9.

## Cuando un servicio anda y otro no

Con las cuatro conexiones a la vista, la frase de Carmen («el teléfono no tiene tono, pero Internet anda perfecto») se puede leer como la lee Lucía. Si Internet anda, hay luz, la ONT está activa y registrada en la OLT, y los canales GEM funcionan. Lo que falla está en algo que solo usa la voz: el puerto de teléfono, el canal GEM 2, la conexión de voz o el registro SIP.

Pero hay un detalle: Carmen dijo «no tiene tono». Como el tono lo da la ONT, un teléfono sin tono apunta primero a lo más cercano: el aparato, el cable o el puerto FXS. Si eso está bien, sigue el registro, porque hay ONT configuradas para cortar el tono cuando no están registradas. Un teléfono **con** tono que no puede llamar apunta más lejos: el registro SIP o la plataforma. En el caso de Carmen, el cable del teléfono se había salido a medias del conector cuando movieron el mueble. Lucía lo resolvió con una pregunta y sin visita.

| Lo que dice el cliente | Lo que eso descarta | Dónde mirar primero |
|---|---|---|
| «Nada funciona y hay una luz roja» | Nada: es la fibra o la activación | Potencia y estado en la OLT (capítulos 4 y 10) |
| «Hay TV y teléfono, pero no Internet» | La luz y la activación | La sesión PPPoE: usuario, clave, estado de la cuenta (curso «BNG») |
| «Internet anda, pero el teléfono no tiene tono» | La luz, la activación y la red | El aparato, el cable y el puerto de teléfono; después, el registro SIP |
| «El teléfono tiene tono, pero no puede llamar» | El aparato y el puerto | El registro SIP: la cuenta de voz y el canal GEM 2 |
| «Internet anda, pero la TV dice "sin señal"» | La luz y la activación | El decodificador en el puerto 4, la lista de canales permitidos, el GEM multicast |
| «Todo anda, pero no pueden cambiarme la clave del Wi-Fi» | Todos los servicios del cliente | La conexión de gestión: el canal GEM 3 y la VLAN 50 hacia el ACS |

La última fila merece una nota. Si la conexión de gestión se cae, **el cliente no nota nada**; lo nota el operador, que ya no puede ver ni cambiar esa ONT desde el ACS. Por eso conviene vigilar las ONT que no llaman al ACS desde hace días: el día que tengan un problema no se van a poder atender a distancia.

Pruébalo tú: sigue cada servicio de la fibra al puerto y corta, de a uno, los tramos que lo sostienen.

> **Laboratorio interactivo: Dentro de la ONT**
>
> Elige un servicio y mira su camino, de la fibra al puerto: el canal GEM, la conexión con su VLAN y el puerto de la casa. Después corta un tramo por vez (un canal GEM, la sesión PPPoE, el registro SIP o la luz entera) y mira qué servicios caen, qué luces ve Carmen y dónde buscaría Lucía. Al final pasa Internet a modo puente y mira qué cambia.
>
> Modelo simplificado de la ONT de Carmen. En este modelo la ONT da tono aunque no esté registrada, como hacen muchas; otras lo cortan.
>
> Se usa en la página: https://aaramirez.github.io/ont/07-servicios-de-la-ont.html#07-lab-1

> **Un caso real.** Un operador FTTH de la región empezó a recibir llamadas de clientes recién instalados que «no tenían TV» aunque el decodificador estaba encendido. La fibra estaba bien e Internet funcionaba. El patrón apareció al cruzar las órdenes: en todos los casos, el técnico había conectado el decodificador en el primer puerto libre, no en el que la ONT tenía atado a la TV. El decodificador pedía su canal por un puerto que llevaba a Internet, y ningún canal le llegaba. La solución fue doble: una etiqueta de color en el puerto de TV de cada ONT y una línea más en el guion de atención («¿en qué número de puerto está conectado el decodificador?»). La lección: la asignación de puertos es invisible para el cliente y para el técnico apurado, y conviene hacerla visible.

> **En la práctica.** Cuando un cliente tiene un servicio y no otro, la pregunta útil no es «¿ya reinició?», sino «¿qué servicio anda?». Lo que anda descarta la fibra, la activación y todo lo que los servicios comparten. Desde los sistemas del operador se puede confirmar sin molestar al cliente: la OLT muestra si la ONT está activa y con qué potencia; el BNG, si hay sesión de Internet; la plataforma de voz, si el número está registrado, y el ACS, cuándo llamó la ONT por última vez. Cuatro miradas, una por conexión, y casi siempre una sola está en rojo.

A las once de la mañana, el teléfono de Carmen volvió a tener tono. En la central, nada había cambiado: la OLT la seguía viendo activa, el BNG mantenía su sesión de 500 Mbps, la plataforma de voz la tenía registrada desde el amanecer y el decodificador seguía pidiendo el canal de noticias. Cuatro conexiones, cada una por su lado.

La idea con la que cierra este capítulo es la que ordena todo el diagnóstico de servicios: **cada servicio tiene su propia conexión dentro de la ONT; por eso puede fallar el teléfono y seguir andando Internet.**

### Pruébate

- **¿Qué cuatro conexiones arma la ONT de Carmen y con qué VLAN sale cada una?**
  Respuesta: Internet por la VLAN 100, la voz por la 30, la gestión por la 50 y la TV por la 40, cada una con su propio canal GEM dentro de la fibra (la TV, con un GEM multicast compartido por todo el puerto).
- **¿Qué diferencia hay entre conectar Internet por PPPoE y por IPoE?**
  Respuesta: En PPPoE la ONT abre una sesión y se identifica con un usuario y una clave guardados en ella; en IPoE pide una dirección por DHCP y el operador la reconoce por la línea donde está conectada, sin usuario ni clave.
- **Un teléfono tiene tono pero no puede llamar ni recibir llamadas. ¿Qué conviene revisar?**
  Respuesta: El registro SIP de la ONT en la plataforma de voz: la cuenta de voz, su clave y el canal de voz. El tono lo da la propia ONT, y muchas lo dan aunque no estén registradas: tenerlo solo prueba que la ONT está encendida y el puerto funciona.
- **¿Por qué la ONT tiene que filtrar los canales de TV que deja pasar al decodificador?**
  Respuesta: Porque por el GEM multicast llegan a todas las ONT del puerto los canales que pidió cualquier vecino; la ONT deja pasar solo los que pidió su decodificador y están permitidos en su paquete.
- **Si la conexión de Internet de una ONT se pasa a modo puente, ¿qué pasa con la voz?**
  Respuesta: Nada: la voz es otra conexión, sigue en modo router dentro de la ONT, con su dirección y su registro SIP, y el teléfono sigue enchufado a la ONT.
- **Si se corta solo el canal de gestión de una ONT, ¿qué nota el cliente?**
  Respuesta: Nada: sus servicios siguen andando. Lo nota el operador, que deja de poder ver y cambiar la ONT desde el ACS.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un SBC y por qué las plataformas de voz suelen poner uno entre las ONT y sus servidores?
   Pista: busca «Session Border Controller VoIP».
2. ¿Por qué CHAP es más seguro que PAP, y qué es un «desafío» en autenticación?
   Pista: busca «[RFC 1994](https://www.rfc-editor.org/rfc/rfc1994) CHAP challenge».
3. ¿Qué son las tensiones de llamada (*ringing voltage*) de una línea telefónica analógica y por qué un puerto FXS puede hacer sonar solo unos pocos teléfonos a la vez?
   Pista: busca «FXS REN ringer equivalence number».
4. ¿Cómo hace una llamada de emergencia para llegar desde una línea de voz por IP y qué pasa si la casa se quedó sin energía?
   Pista: busca «VoIP emergency calls battery backup ONT».
5. ¿Qué diferencia hay entre IGMPv2 e IGMPv3 y por qué algunos operadores de TV usan multicast «de fuente específica»?
   Pista: busca «IGMPv3 SSM source specific multicast».

### Para saber más

- [Voz sobre IP, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
- [Televisión por IP, capítulo 23 de Cómo funciona un telco](https://aaramirez.github.io/telco/23-television-por-ip.html) · lectura
- [VLAN y servicios, capítulo 7 del curso OLT](https://aaramirez.github.io/olt/07-vlan-y-servicios.html) · lectura
- [RFC 2516: A Method for Transmitting PPP Over Ethernet (PPPoE) (inglés)](https://www.rfc-editor.org/rfc/rfc2516) · norma
- [TR-104: modelo de datos del servicio de voz (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-104-2-0-0.pdf) · norma

---

# El Wi-Fi de la ONT: bandas, canales y por qué no llegan los megas

*La fibra entrega 500 Mbps en la puerta de la ONT; el celular del dormitorio del fondo mide 60. Este capítulo sigue esos megas en el aire de la casa: qué radio tiene la ONT, qué cambian las generaciones y las bandas, cuánto se comen las paredes y los vecinos, qué tan rápido sabe hablar el equipo del cliente y cuándo un repetidor o una malla ayudan de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/08-wifi.html.

Cuatro meses después de la instalación, Carmen vuelve a llamar a Fibra Ejemplo. Esta vez no hay luces rojas ni teléfono mudo: «Pago 500 megas y mi hija, en su cuarto, no puede ver una clase en video. Hice la prueba de velocidad con mi celular y me dio 60».

Lucía, del centro de atención, mira los sistemas: la ONT de la casa 214 recibe buena luz, la sesión está abierta con su plan de 500 Mbps y la propia ONT, en una prueba desde adentro, mide casi 500 hacia Internet. La red entrega lo que Carmen paga. Los megas llegan hasta la caja blanca de la pared del frente. Lo que se pierde, se pierde después: en los diez metros de aire, dos paredes de ladrillo y un celular de 2019 que separan la ONT del cuarto del fondo.

Este capítulo trata de esos diez metros. El Wi-Fi en general, generación por generación, se explica en el [capítulo 25 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html); aquí se mira desde la ONT: qué radio trae, dónde se instala, qué se puede ajustar y qué hay que explicarle al cliente.

## Wi-Fi 5, 6, 6E y 7: qué cambia en la práctica

**Wi-Fi** es el nombre comercial de las redes inalámbricas que siguen la familia de normas **IEEE 802.11**, del **IEEE** (*Institute of Electrical and Electronics Engineers*, instituto de ingenieros eléctricos y electrónicos). Cada pocos años sale una generación nueva, y la **Wi-Fi Alliance**, la asociación de fabricantes que certifica los equipos, les puso números para que nadie tenga que recordar las letras de la norma.

> **Imagínalo así.** Piensa en una sala de reuniones donde todos tienen que hablar por turnos con una sola persona, la ONT. Cada generación de Wi-Fi le enseña a esa sala un truco nuevo: hablar más rápido, usar una sala más grande, atender a varios en la misma frase o abrir una segunda puerta. Pero los trucos solo sirven si **los dos** los conocen: si el invitado no sabe el idioma nuevo, la conversación se hace en el viejo, por moderna que sea la sala.

| Generación | Norma | Año | Lo que trajo, en la práctica |
|---|---|---|---|
| Wi-Fi 4 | 802.11n | 2009 | Varias antenas a la vez; todavía vive en televisores y equipos baratos |
| Wi-Fi 5 | 802.11ac | 2013 | La banda de 5 GHz y canales anchos: el primero que podía con cientos de megas |
| Wi-Fi 6 | 802.11ax | 2019 | Atender a muchos dispositivos a la vez y hablar más denso: pensado para la casa llena |
| Wi-Fi 6E | 802.11ax en 6 GHz | 2020 | Lo mismo, en una banda nueva y vacía, donde el país la permite |
| Wi-Fi 7 | 802.11be | 2024 | Canales el doble de anchos y varias bandas a la vez para un mismo dispositivo |

Dos números de esa evolución explican casi todo lo que el cliente mide. El primero es **cuántas antenas** hablan a la vez. Cada antena del lado del router y del lado del dispositivo permite mandar un **flujo espacial** (*spatial stream*), una conversación paralela por el mismo canal; los celulares casi siempre tienen dos, las computadoras dos y los televisores baratos, una. El segundo es **qué tan denso se habla**: la **modulación** (*modulation*), la forma de escribir los bits en la onda de radio. Wi-Fi 5 escribe 8 bits por símbolo, Wi-Fi 6 llega a 10 y Wi-Fi 7 a 12, pero las modulaciones más densas solo funcionan cerca y sin ruido, como hablar rápido en voz baja.

La ONT de Carmen, de la marca A, es una ONT **Wi-Fi 6 «AX3000»**. Ese nombre comercial suma las velocidades máximas de sus dos radios, cada una con dos antenas: unos 574 Mbps en 2,4 GHz y unos 2.402 Mbps en 5 GHz con un canal de 160 MHz. Ningún dispositivo ve 3.000 Mbps: usa una banda a la vez, y de la velocidad de la radio a lo que mide una prueba de velocidad se pierde entre un tercio y la mitad en turnos, confirmaciones y cabeceras.

*Diagrama: **Cinco generaciones frente a un plan de 500 Mbps.** Una fila por generación, de Wi-Fi 4 a Wi-Fi 7, con un celular de dos antenas cerca de la ONT y sin vecinos. La barra clara es la velocidad máxima de la radio con el canal más ancho que suele usar esa generación en una casa; la barra oscura, lo que mediría una prueba de velocidad, alrededor del 60 % de la radio. La línea vertical roja marca los 500 Mbps del plan de Carmen y la gris, los 940 Mbps que entrega un puerto de red de 1 Gbps. Wi-Fi 4 no llega al plan ni pegado a la ONT; Wi-Fi 5 llega justo, y solo en las mejores condiciones; Wi-Fi 6 lo pasa con holgura cerca de la ONT; Wi-Fi 6E y 7 dejan el límite en el plan o en el cable. Debajo de cada nombre, la banda y el ancho de canal de la comparación.* ([ver el diagrama](https://aaramirez.github.io/ont/08-wifi.html#08-diagrama-1))

La consecuencia comercial es directa: **un plan de 500 Mbps necesita, como mínimo, una ONT Wi-Fi 6** para que el cliente pueda verlo en el aire, y un plan de 1 Gbps empieza a necesitar Wi-Fi 6E o 7, o un cable. Por eso los operadores revisan qué ONT entregan cuando suben las velocidades de sus planes: una ONT Wi-Fi 5 en un plan de 1 Gbps es un reclamo asegurado.

## 2,4 GHz, 5 GHz y 6 GHz: alcance frente a velocidad

El Wi-Fi usa tres porciones del espectro de radio, llamadas **bandas** (*bands*), que se nombran por su frecuencia en **GHz** (gigahercios). La ONT de Carmen tiene dos radios, una para 2,4 GHz y otra para 5 GHz, y las dos trabajan al mismo tiempo. La regla para recordar es una sola: **cuanto más alta la frecuencia, más velocidad y menos alcance**.

- **2,4 GHz** atraviesa mejor las paredes y llega más lejos, pero es angosta: tiene espacio para tres canales que no se pisan. Además la comparten el Wi-Fi de todos los vecinos, el Bluetooth y los hornos de microondas. Es la banda de los equipos lejanos o viejos, y de los aparatos inteligentes de la casa (enchufes, cámaras, aspiradoras), que muchas veces solo la conocen.
- **5 GHz** es mucho más ancha: permite canales de 80 y 160 MHz (megahercios) y por eso da cientos de megas. A cambio, pierde más fuerza en cada pared. Es la banda donde un plan de 500 Mbps se puede notar.
- **6 GHz** es la más nueva, más ancha todavía y casi vacía, porque solo la usan equipos Wi-Fi 6E y 7. Es la de menos alcance: rinde en la misma habitación o la de al lado. Cada país decide si la habilita y cuánto de ella; la ONT y el celular la usan solo si los dos la tienen y el país la permite.

*Diagrama: **Hasta dónde llega cada banda dentro de una casa.** Tres barras horizontales, una por banda, con la distancia a la ONT en metros abajo, en una casa con paredes de ladrillo cada cuatro o cinco metros. El color de cada tramo es la velocidad que mediría un celular moderno ahí: oscuro, más de 300 Mbps; medio, entre 100 y 300; claro, menos de 100; gris, sin conexión útil. La de 6 GHz es la más rápida cerca y la primera que se corta; la de 5 GHz da cientos de megas hasta la segunda pared; la de 2,4 GHz nunca pasa de unos 150 Mbps, pero sigue llegando cuando las otras dos ya se cortaron. Los valores son de ejemplo; en cada casa cambian.* ([ver el diagrama](https://aaramirez.github.io/ont/08-wifi.html#08-diagrama-2))

Si las dos bandas de la ONT tienen el mismo nombre de red, el celular no elige: elige la ONT. A esa función se le dice **separación de bandas** (*band steering*): la ONT empuja a cada dispositivo hacia la banda que más le conviene, a los cercanos y modernos hacia 5 GHz y a los lejanos o viejos hacia 2,4. Es cómoda para el cliente, que ve una sola red, pero a veces se equivoca: deja un celular en 2,4 GHz porque se conectó desde la puerta de calle y nunca lo vuelve a mirar. Algunos operadores prefieren dos nombres, como `Carmen-214` y `Carmen-214-5G`, para que el cliente sepa en qué banda está; otros prefieren uno solo. No hay una respuesta correcta: es una decisión de producto.

## Canales, ancho de canal e interferencia de los vecinos

Dentro de cada banda, el aire se reparte en **canales** (*channels*), como los carriles de una autopista. Un canal básico ocupa 20 MHz. En 2,4 GHz hay trece canales numerados, pero están tan juntos que se pisan: solo el **1, el 6 y el 11** no se tocan entre sí. En 5 GHz hay más de veinte canales de 20 MHz que no se pisan, y se pueden juntar de a dos, de a cuatro o de a ocho para formar un **canal ancho** (*wide channel*) de 40, 80 o 160 MHz. Duplicar el ancho duplica, en teoría, la velocidad.

El problema son los vecinos. El Wi-Fi tiene una regla de cortesía: **antes de hablar, escucha**, y si alguien está usando el canal, espera. Si la red de Carmen y la del vecino de la casa 213 comparten canal, se turnan, y cada una tiene menos tiempo de aire. Si están en canales que se pisan a medias, como el 3 y el 6 en 2,4 GHz, es peor: no se reconocen como red sino como ruido, y los paquetes se dañan y hay que repetirlos. A todo eso se le llama **interferencia** (*interference*).

*Diagrama: **Canales y vecinos.** Arriba, la banda de 2,4 GHz: cada arco es un canal de 20 MHz, del 1 al 13. Los canales 1, 6 y 11, en color, no se tocan; el vecino en el canal 3, en rojo, se pisa a medias con el 1 y con el 6. Abajo, un trozo de la banda de 5 GHz: ocho canales de 20 MHz que no se pisan, agrupados de a cuatro en un canal de 80 MHz o de a ocho en uno de 160. La red de Carmen en 80 MHz, en verde azulado, choca con un solo vecino; si se ensancha a 160 MHz, choca con tres. Más ancho es más rápido solo si el aire está libre.* ([ver el diagrama](https://aaramirez.github.io/ont/08-wifi.html#08-diagrama-3))

En el barrio de Carmen, de casas separadas, los vecinos se oyen poco y casi siempre en 2,4 GHz. En un edificio de departamentos, el aire de 5 GHz puede tener diez redes, y ahí un canal de 160 MHz se vuelve contraproducente: choca con todos. Bajar a 80 o a 40 MHz, en un canal sin vecinos fuertes, suele dar más velocidad real que el canal más ancho. Las ONT eligen canal solas al encenderse, con la **selección automática de canal** (*auto channel*), y algunas la repiten cada cierto tiempo. Funciona razonablemente bien, pero a veces se queda con un canal que estaba libre a las tres de la mañana y se llena a las nueve de la noche.

En 5 GHz hay además un grupo de canales que el Wi-Fi comparte con radares meteorológicos y de aeropuertos. En esos canales, la ONT tiene que escuchar antes si hay un radar y, si detecta uno, abandonar el canal de inmediato. A esa obligación se le llama **DFS** (*Dynamic Frequency Selection*, selección dinámica de frecuencia). Por eso, de vez en cuando, el Wi-Fi de 5 GHz de una casa desaparece unos segundos y vuelve en otro canal.

## Paredes, pisos y dónde se instala la ONT

Cada metro de distancia y cada obstáculo le quitan fuerza a la señal. La fuerza que recibe un dispositivo se mide en **dBm** (decibelios referidos a un milivatio), una escala con números negativos donde más cerca de cero es mejor: −40 dBm es estar al lado de la ONT, −65 alcanza para video, −75 es una señal débil y por debajo de −80 la conexión se corta. Las pérdidas se suman en **dB** (decibelios), y cada 3 dB de pérdida es la mitad de la potencia.

| Obstáculo | Pérdida aproximada en 5 GHz |
|---|---|
| Pared de yeso o madera | 3 a 5 dB |
| Pared de ladrillo | 10 a 12 dB |
| Pared o losa de hormigón | 15 a 20 dB o más |
| Puerta de metal, espejo, refrigerador | Más de 20 dB: casi una pared de radio |
| Un mueble cerrado alrededor de la ONT | 5 a 10 dB, en todas las direcciones |

En 2,4 GHz las pérdidas son menores, más o menos dos tercios de esos valores; en 6 GHz, algo mayores. Los números cambian con cada material y cada casa: sirven para comparar, no para calcular al decibelio.

El problema de fondo es que **la ONT se instala donde entra la fibra**, y la fibra entra por donde le conviene a la acometida: la pared del frente, junto a la puerta, al lado del medidor de luz. Casi nunca es el centro de la casa. Y una ONT en una esquina gasta la mitad de su señal en la calle. La casa de Carmen es el caso típico: la ONT quedó en la pared del frente de la sala, y el cuarto de su hija está al fondo, detrás de tres paredes de ladrillo.

*Diagrama: **La casa de Carmen con la ONT en dos lugares.** Dos planos iguales, vistos desde arriba: sala y cocina al frente, un pasillo en el medio y tres dormitorios y un baño al fondo. Cada habitación está pintada con la velocidad que mediría un celular moderno en 5 GHz. A la izquierda, la ONT donde entró la fibra, en la pared del frente: la sala, la cocina y el pasillo reciben los 500 Mbps del plan, pero el cuarto del fondo, detrás de tres paredes de ladrillo, queda en unos 35 Mbps. A la derecha, la ONT en el pasillo central, en alto: ninguna habitación queda a más de dos paredes, la mayoría recibe el plan completo y todas superan los 150 Mbps. Entre los dos planos, lo que costó moverla: unos ocho metros más de cable de fibra por dentro de la casa.* ([ver el diagrama](https://aaramirez.github.io/ont/08-wifi.html#08-diagrama-4))

Hay tres maneras de corregirlo, y conviene decidirlas **en la instalación**, porque después cuestan una visita:

1. **Llevar la fibra más adentro.** El técnico puede pasar el latiguillo o la fibra interior por un ducto o por el zócalo hasta un punto central, y dejar la ONT ahí. Cuesta unos minutos y unos metros de cable más, y es la solución más barata a largo plazo.
2. **Dejar la ONT en la entrada y poner un punto de acceso en el centro**, unido a la ONT por un cable de red. El punto de acceso da el Wi-Fi donde hace falta.
3. **Ubicar bien la ONT dentro de la habitación.** En alto, a la vista y fuera de muebles; nunca dentro de un mueble de metal, detrás del televisor ni en el piso. Parece poco, pero un mueble cerrado puede costar tantos dB como una pared.

Hay un detalle más que el técnico debe explicar: **las antenas internas de la ONT radian mejor hacia los costados que hacia arriba o hacia abajo**. Una ONT pegada al techo de la planta baja da peor señal al piso de arriba que una colocada a media altura en la escalera. En casas de dos pisos, la losa de hormigón entre plantas es, casi siempre, el obstáculo más grande.

Mueve tú la ONT por la casa de Carmen y mira qué pasa en cada habitación.

> **Laboratorio interactivo: Plano de la casa**
>
> Elige dónde instalar la ONT, la banda y el material de las paredes, y mira la señal y la velocidad real que mediría un celular moderno en cada habitación. Después agrega un repetidor o un nodo de malla, elige dónde va y compara: el repetidor llega más lejos, pero ¿cuánto se pierde en el camino?
>
> Modelo simplificado: celular Wi-Fi 6 de dos antenas (Wi-Fi 6E para 6 GHz), plan de 500 Mbps, sin vecinos. La velocidad real es el 60 % de la velocidad de la radio. Las pérdidas de pared y distancia son valores de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/ont/08-wifi.html#08-lab-1

## El plan de 500 Mbps y el celular de hace cinco años

Supón que la ONT de Carmen está bien ubicada, con buena señal en todas las habitaciones. ¿Mide 500 su celular? Todavía no necesariamente. Falta la última pieza, que casi nadie mira: **el dispositivo del cliente**.

La conversación entre la ONT y el celular va siempre a la velocidad **del que sabe menos**. La ONT Wi-Fi 6 de Carmen, con un celular Wi-Fi 5 de dos antenas, habla Wi-Fi 5 de dos antenas. Y no solo eso: muchos celulares de gama media de hace cinco años usan canales de 80 MHz como máximo, aunque la ONT ofrezca 160. Con todo a favor, ese celular conecta a unos 867 Mbps de radio y mide, en una prueba de velocidad pegado a la ONT, entre 500 y 550. Con una pared en el medio, la modulación baja y mide unos 300; con los vecinos ocupando el canal, 150 o 200. El plan de Carmen está entero en la ONT, pero su celular no tiene cómo verlo.

El recorrido completo, desde los 500 Mbps del plan hasta lo que mide el cliente, se resta en este orden:

1. **El dispositivo**: qué generación habla, cuántas antenas tiene y qué ancho de canal acepta. Fija el techo.
2. **La señal**: cuánto aire y cuántas paredes hay entre el dispositivo y la ONT. Con menos señal, la modulación baja y el techo se achica.
3. **El costo del aire**: turnos, confirmaciones y cabeceras. De la velocidad de la radio llega a la aplicación entre un 60 y un 70 %.
4. **Los vecinos y los demás dispositivos de la casa**, que comparten el tiempo de aire del canal.
5. **El plan**, que pone el techo final: ni el mejor Wi-Fi da más de 500 si el plan es de 500.

Un caso aparte son los televisores y los aparatos baratos: muchos tienen una sola antena y solo Wi-Fi 4 o Wi-Fi 5. Un televisor con Wi-Fi 5 de una antena conecta, en el mejor caso, a 433 Mbps de radio, y mide unos 250. Para una película en 4K, que necesita unos 25 Mbps, sobra. Para la prueba de velocidad del cliente, parece un plan roto.

Por eso, antes de culpar a la fibra o a la ONT, **la única forma de medir el plan es con un cable**, o con la prueba que hace la propia ONT desde adentro. Un cable de red categoría 5e o superior en un puerto de 1 Gbps mide entre 900 y 940 Mbps, así que un plan de 500 se ve completo. Si el cable da 500 y el Wi-Fi da 60, la red está bien y el problema está en el aire o en el dispositivo.

### Práctica (en la terminal): ¿Qué tan rápido habla tu dispositivo con la ONT, habitación por habitación?

Vas a leer la generación, la banda, la señal y la velocidad del enlace de tu computadora con el Wi-Fi de tu casa, en dos lugares distintos, y compararlas con una prueba de velocidad. Solo se lee: no cambia nada.

```
# Windows
netsh wlan show interfaces

# macOS
system_profiler SPAirPortDataType

# Linux
iw dev
nmcli -f IN-USE,SSID,CHAN,RATE,SIGNAL dev wifi list
```

1. Junto al router, anota tres datos: el tipo de radio (*Radio type* o *PHY Mode*: 802.11ac es Wi-Fi 5 y 802.11ax, Wi-Fi 6), el canal y la velocidad del enlace (*Receive rate*, *Transmit Rate* o `RATE`, en Mbps). En Windows, la señal aparece en porcentaje y además el `Rssi` en dBm.
2. Haz una prueba en [speed.cloudflare.com](https://speed.cloudflare.com/) y anota la bajada.
3. Lleva la computadora a la habitación más lejana, con dos o tres paredes de por medio, y repite los dos pasos. En Linux, el primer comando te da el nombre de tu interfaz Wi-Fi, si quieres más detalle con `iw dev <nombre> link`.
4. Divide, en cada lugar, la bajada de la prueba por la velocidad del enlace.

**Qué observar:** la velocidad del enlace cae mucho más que la distancia: con dos paredes puede ser la tercera parte que junto al router, porque la modulación baja de a escalones. La prueba de velocidad suele dar entre la mitad y dos tercios del enlace; si da mucho menos, el aire está ocupado por vecinos o por otros dispositivos de la casa. Si junto al router la prueba ya da menos que tu plan, mira el tipo de radio: con 802.11n o con una sola antena, tu dispositivo no puede ver un plan de 500 Mbps aunque la fibra lo entregue. En Windows 11 y en macOS recientes, algunos datos pueden pedir el permiso de ubicación.

Ahora arma tú la cadena completa y busca dónde se pierden los megas.

> **Laboratorio interactivo: ¿Por qué no llegan los 500?**
>
> Elige el dispositivo del cliente, la banda, el ancho de canal, cuántas paredes lo separan de la ONT y cuántos vecinos comparten el canal. Las barras muestran, paso a paso, cuánto se pierde desde los 500 Mbps del plan hasta lo que mediría la prueba de velocidad, y la lectura dice cuál es el culpable principal. Empieza con el celular de hace cinco años de Carmen, en 5 GHz y con una pared.
>
> Modelo simplificado con valores de ejemplo: las velocidades máximas por antena son las de cada norma; la señal, el costo del aire (65 %) y el efecto de los vecinos son aproximaciones para comparar, no para prometer una cifra.
>
> Se usa en la página: https://aaramirez.github.io/ont/08-wifi.html#08-lab-2

## Repetidores y mallas

Cuando la casa es grande, tiene dos pisos o paredes de hormigón, una sola radio no alcanza, por bien ubicada que esté. Hay dos soluciones que el cliente confunde y que dan resultados muy distintos.

Un **repetidor** (*repeater*) es un aparato que escucha a la ONT y repite lo que oye. Es barato y se instala solo, pero en su forma simple tiene un defecto de nacimiento: usa **la misma radio y el mismo canal** para hablar con la ONT y con el celular. Cada dato viaja dos veces por el mismo aire, una de la ONT al repetidor y otra del repetidor al celular, y como el canal es uno solo, las dos no pueden ocurrir a la vez: la velocidad que llega al celular es, como mucho, **la mitad** de la que tenía el repetidor con la ONT. Y si el repetidor se puso donde la señal ya era débil, repite una señal pobre. Muchos además crean una red con otro nombre, y el celular se queda pegado a la que vio primero.

Un sistema de **malla** (*mesh*) usa varios **nodos** (*nodes*) repartidos por la casa que forman **una sola red**, con el mismo nombre y la misma clave, coordinados por un **controlador** (*controller*). Los buenos sistemas de malla resuelven los dos problemas del repetidor:

- **El camino entre nodos va por otro lado**: por una tercera radio dedicada, en otro canal, o, mejor todavía, por un **cable de red**. A ese camino se le llama **retorno** (*backhaul*). Con retorno por cable, el nodo del fondo entrega casi la misma velocidad que la ONT.
- **El controlador decide** a qué nodo conviene conectar cada dispositivo y le sugiere cambiarse cuando se mueve por la casa.

*Diagrama: **Un mismo video, por un repetidor y por una malla.** Dos flujos lado a lado, con el tiempo hacia abajo. A la izquierda, con un repetidor simple: el bloque de video sale de la ONT y llega al repetidor por el canal 36 (①); recién cuando termina, el repetidor lo manda al celular por el mismo canal 36 (②); mientras tanto, nadie más puede usar ese canal. El siguiente bloque (③ y ④) repite la espera: cada bloque gasta el doble de tiempo de aire. A la derecha, con una malla con retorno por cable: el bloque viaja de la ONT al nodo por el cable (①) y del nodo al celular por el aire (②), y el siguiente bloque ya viaja por el cable mientras el anterior está en el aire. Abajo de cada flujo, cuánto llega al celular con un enlace de 400 Mbps: unos 200 con el repetidor y casi 400 con la malla.* ([ver el diagrama](https://aaramirez.github.io/ont/08-wifi.html#08-diagrama-5))

La industria tiene además una norma para que las mallas de distintas marcas se entiendan: **EasyMesh**, de la Wi-Fi Alliance. Con ella, la ONT del operador puede hacer de controlador y sumar nodos de otro fabricante a la misma red, y el operador puede ver y gestionar la malla completa desde sus sistemas. Es la base de un producto que muchos operadores ya venden: «Wi-Fi para toda la casa», con la ONT más uno o dos nodos, por un cargo mensual. Para el operador tiene una ventaja que no aparece en el folleto: **un nodo bien puesto evita una visita técnica**.

> **Un caso real.** Un operador FTTH de la región revisó durante un trimestre los reclamos de «Internet lento» en los que la fibra estaba bien. En la mayoría, la ONT estaba en la entrada de la casa y la prueba desde la propia ONT daba el plan completo. Muchos de esos clientes ya habían comprado un repetidor por su cuenta, colocado donde «la señal ya era mala», y medían menos que antes. El operador cambió dos cosas: en la instalación, el técnico debía medir la señal en la habitación más lejana antes de irse y, si no alcanzaba, ofrecer mover la ONT o un nodo de malla con retorno por cable; y en atención, la primera pregunta pasó a ser «¿tiene un repetidor?». La lección: el aire de la casa se decide en la instalación, y lo que no se decide ahí vuelve como reclamo.

## Gestionar el Wi-Fi a distancia es tema de «Gestión remota de equipos»

Casi todo lo que este capítulo nombró se puede ver y cambiar sin ir a la casa. Desde el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), con la norma TR-069, el operador lee qué dispositivos están conectados a la ONT de Carmen, en qué banda, con qué señal y a qué velocidad; pide un escaneo de las redes vecinas, y cambia el canal, el ancho de canal, la potencia o la separación de bandas. Todo eso, con el árbol de parámetros `Device.WiFi` y las precauciones para no cortarle una videollamada al cliente, está en el capítulo 10 del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html).

Lo que este curso deja es el criterio: **con lo que se ve desde el ACS, el agente puede decidir si el problema es de la red, del aire o del dispositivo**. Si la ONT mide el plan completo, la red está bien. Si el dispositivo del cliente tiene buena señal pero habla Wi-Fi 4, el límite es el dispositivo. Si tiene mala señal, el límite es el aire: ubicación, paredes o una malla. Si tiene buena señal, buen dispositivo y muchos reintentos, son los vecinos, y un cambio de canal puede alcanzar.

> **En la práctica.** Ante «pago 500 y me llegan 60», el orden que ahorra tiempo es este. Primero, la prueba desde la ONT o con cable: si da el plan, la red está bien, y conviene decírselo al cliente con esas palabras. Segundo, dónde y con qué se midió: la habitación, el aparato y su generación. Tercero, la señal de ese aparato en la ONT: si es débil, la solución es mover la ONT, un nodo de malla o un cable, no un plan más caro. Cuarto, si la señal es buena y la velocidad no, el canal y los vecinos. Lo que no conviene nunca es venderle al cliente un plan más rápido para arreglar un problema de Wi-Fi: va a seguir midiendo lo mismo.

Al final de la llamada, Lucía le explicó a Carmen que la red le entregaba los 500 Mbps completos y le ofreció dos caminos: mover la ONT al pasillo en una visita corta o sumar un nodo de malla unido por cable. Carmen eligió el nodo. Una semana después, su hija midió 280 Mbps en su cuarto con el mismo celular de 2019. No es el plan entero, y está bien: es lo que ese celular sabe hacer a través de una pared.

La idea con la que cierra este capítulo es la que el agente necesita para cada reclamo de velocidad: **el plan llega a la ONT; lo que se pierde después casi siempre se pierde en el aire de la casa.**

### Pruébate

- **¿Por qué una ONT «AX3000» no le da 3.000 Mbps a ningún celular?**
  Respuesta: Porque esa cifra suma las velocidades máximas de sus dos radios; un celular usa una banda a la vez, casi siempre con dos antenas, y de la velocidad de la radio se pierde entre un tercio y la mitad en turnos y cabeceras.
- **¿Qué banda conviene para un televisor ubicado tres paredes más allá de la ONT y por qué?**
  Respuesta: La de 2,4 GHz, porque atraviesa mejor las paredes y llega más lejos; a esa distancia la de 5 GHz probablemente ya no tenga conexión útil, y 6 GHz menos todavía.
- **En un edificio con muchas redes en 5 GHz, ¿por qué bajar de 160 a 80 MHz puede aumentar la velocidad real?**
  Respuesta: Porque un canal más angosto choca con menos vecinos; con menos turnos compartidos y menos repeticiones, se gana más de lo que se pierde por el ancho.
- **Un cliente mide 500 Mbps con cable y 150 por Wi-Fi junto a la ONT con un celular Wi-Fi 5. ¿Dónde está el límite?**
  Respuesta: En el dispositivo y en el aire: la red entrega el plan completo; un celular Wi-Fi 5 de dos antenas con vecinos en el canal no llega a 500 ni pegado a la ONT.
- **¿Por qué un repetidor simple entrega como mucho la mitad de la velocidad que recibe?**
  Respuesta: Porque usa la misma radio y el mismo canal para hablar con la ONT y con el celular: cada dato cruza dos veces el mismo aire, y las dos transmisiones no pueden ocurrir a la vez.
- **¿Qué ventaja tiene una malla con retorno por cable frente a un repetidor?**
  Respuesta: El camino entre nodos va por el cable y no ocupa el aire; el nodo entrega casi la velocidad de la ONT, y toda la casa es una sola red coordinada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la modulación QAM y por qué 1024-QAM solo funciona cerca del router?
   Pista: busca «QAM constelación relación señal ruido Wi-Fi».
2. ¿Qué dice la regulación de tu país sobre la banda de 6 GHz para Wi-Fi y cuánto de ella habilitó?
   Pista: busca el nombre de tu regulador de telecomunicaciones junto con «6 GHz Wi-Fi».
3. ¿Por qué las ondas de mayor frecuencia atraviesan peor las paredes?
   Pista: busca «atenuación de materiales de construcción según frecuencia».
4. ¿Qué es el BSS coloring de Wi-Fi 6 y cómo ayuda en un edificio con muchas redes?
   Pista: busca «802.11ax BSS coloring spatial reuse».
5. ¿Qué mide la norma TR-398 del Broadband Forum y para qué la usan los operadores al elegir una ONT?
   Pista: busca «TR-398 Wi-Fi in-premises performance testing».

### Para saber más

- [El Wi-Fi de la casa, capítulo 25 de Cómo funciona un telco](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html) · lectura
- [El Wi-Fi de la casa, gestionado desde el operador, capítulo 10 de Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html) · lectura
- [Discover Wi-Fi: las generaciones y certificaciones (Wi-Fi Alliance, inglés)](https://www.wi-fi.org/discover-wi-fi) · referencia
- [Wi-Fi EasyMesh (Wi-Fi Alliance, inglés)](https://www.wi-fi.org/discover-wi-fi/wi-fi-easymesh) · referencia
- [TR-398: pruebas de desempeño del Wi-Fi en la casa (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-398-3-0-0.pdf) · norma

---

# La red de la casa: direcciones, NAT, puertos e IPv6

*Cuando la ONT es también el router, es la puerta de la casa: le da una dirección a cada equipo, sale a Internet en nombre de todos y decide qué puede entrar desde afuera. Este capítulo recorre ese trabajo desde la ONT: DHCP, NAT, los puertos que se abren para una cámara o una consola, la trampa de dos routers en fila y lo que cambia con IPv6.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/09-la-red-de-la-casa.html.

Medio año después de la instalación, Carmen compró una cámara de seguridad para el patio de la casa 214 de Las Acacias. La conectó al Wi-Fi, la vio en su celular desde la cocina y quedó contenta. Al día siguiente, desde la oficina, abrió la aplicación de la cámara: «sin conexión». Llamó a Fibra Ejemplo.

Lucía, del centro de atención, revisó lo de siempre: luz bien, sesión abierta, Wi-Fi sin problemas. La cámara estaba encendida y conectada. El problema era de otra clase: **desde adentro de la casa todo funciona, desde afuera no se llega**. Para entender por qué, hay que mirar el trabajo que la ONT de Carmen hace como router, ese que nadie ve mientras funciona.

En el capítulo 7, la ONT abrió la sesión PPPoE y recibió **una sola** dirección pública: `203.0.113.25`. En la casa hay una computadora, tres celulares, un televisor, el decodificador y ahora una cámara. Este capítulo cuenta cómo esa única dirección alcanza para todos y qué consecuencias trae.

> **Imagínalo así.** Piensa en la portería de un edificio de oficinas con un solo número de teléfono. Al que llega a trabajar, el portero le da un número de interno. Cuando alguien de adentro llama hacia afuera, la llamada sale con el número del edificio, y el portero anota en su libreta qué interno llamó a quién, para pasarle la respuesta al interno correcto. Si alguien de afuera llama al edificio sin haber sido llamado antes y no pide un interno, el portero no sabe a quién pasarle la llamada, y cuelga. Salvo que tenga una instrucción escrita: «las llamadas por el tema cámaras, pásalas al interno 20».

*Diagrama: **La casa de Carmen, vista como red.** Tres franjas: la casa a la izquierda, la red del operador en el medio e Internet a la derecha. En la casa, cada equipo tiene su dirección privada de la red `192.168.1.0/24` y una dirección IPv6 que empieza con el prefijo de la casa, `2001:db8:214:1::/64`. En el borde, la ONT router con sus dos caras: hacia adentro, `192.168.1.1`, el servidor DHCP, el traductor NAT y el cortafuegos; hacia afuera, la dirección pública `203.0.113.25` y el bloque IPv6 `2001:db8:214::/56` que le delegó el BNG. Las líneas azules son la capa de red. A la derecha, Internet ve una sola dirección IPv4 para toda la casa, pero una IPv6 distinta para cada equipo.* ([ver el diagrama](https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-diagrama-1))

## DHCP de la casa: la ONT reparte direcciones a cada equipo

Cada equipo que se conecta a la red de la casa necesita cuatro datos para hablar con el mundo: su **dirección IP**, la **máscara** que dice qué parte de la dirección es «la casa» y qué parte es el equipo, la **puerta de enlace** (*default gateway*), el equipo al que le entrega todo lo que va hacia afuera, y los **servidores DNS** (*Domain Name System*, sistema de nombres de dominio), que traducen nombres como `ejemplo.com` en direcciones. Nadie los escribe a mano: los entrega la ONT con **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos), definido en la [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) de la **IETF** (*Internet Engineering Task Force*, grupo de trabajo de ingeniería de Internet).

La ONT de Carmen trae de fábrica la red de la casa `192.168.1.0/24`: ella misma es `192.168.1.1` y reparte el resto entre los equipos. Las direcciones `192.168.x.x` son **privadas** (*private addresses*): cualquiera puede usarlas dentro de su casa porque nunca salen a Internet tal cual. Por eso millones de casas tienen a la vez una `192.168.1.10`, sin que choquen.

Cuando la cámara de Carmen se conectó al Wi-Fi, pasaron cuatro mensajes, con iniciales que forman una palabra fácil de recordar en inglés, **DORA**:

1. **Descubrir** (*Discover*): la cámara, que todavía no tiene dirección, grita a toda la red: «¿hay algún servidor DHCP?».
2. **Ofrecer** (*Offer*): la ONT contesta: «te ofrezco la `192.168.1.20`, por 24 horas».
3. **Pedir** (*Request*): la cámara la pide formalmente. Si hubiera dos servidores, este mensaje dice a cuál le acepta la oferta.
4. **Confirmar** (*Acknowledge*): la ONT la confirma y le da el resto de los datos: máscara `255.255.255.0`, puerta de enlace `192.168.1.1` y servidor DNS `192.168.1.1`.

La dirección no es para siempre: es una **concesión** (*lease*), un préstamo con fecha de vencimiento. A la mitad del plazo, la cámara le pide a la ONT renovarla, y la ONT normalmente le renueva la misma. Si el equipo se va de la casa y no vuelve, la concesión vence y la dirección queda libre para otro.

*Diagrama: **La cámara pide su dirección.** Dos participantes: la cámara del patio y la ONT de la casa; el tiempo corre hacia abajo. ① La cámara, sin dirección, pregunta a todos si hay un servidor DHCP. ② La ONT le ofrece la `192.168.1.20` por 24 horas. ③ La cámara la pide. ④ La ONT la confirma con la máscara, la puerta de enlace y el DNS, que son la propia ONT. Doce horas después, a la mitad del plazo, ⑤ la cámara pide renovar y ⑥ la ONT confirma. Todas las flechas son de la capa de aplicación (DHCP viaja sobre UDP); a la derecha, qué ganó la cámara en cada fase.* ([ver el diagrama](https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-diagrama-2))

Hay tres detalles de la ONT que conviene conocer, porque aparecen en las llamadas:

- **El DNS que reparte es ella misma.** La ONT les dice a los equipos «pregúntame a mí» y reenvía las preguntas a los servidores DNS que le dio el BNG al abrir la sesión. Si la sesión se cae, los equipos siguen conectados al Wi-Fi, pero ningún nombre se resuelve: «tengo Wi-Fi, pero no abre nada».
- **El rango tiene un tamaño.** Muchas ONT reparten, por ejemplo, de la `.2` a la `.254`, que alcanza para 253 equipos. Otras traen un rango corto de fábrica, como de la `.100` a la `.199`. En una casa con muchos aparatos inteligentes, un rango corto se puede llenar, y el equipo número cien no consigue dirección.
- **Se pueden fijar direcciones.** Una **reserva** (*DHCP reservation*) le dice a la ONT: «al equipo con esta dirección física, dale siempre la `192.168.1.20`». Para una cámara a la que se le van a abrir puertos, es obligatoria: si un día la cámara recibe otra dirección, la puerta queda apuntando a nada.

Cómo se calculan las redes, las máscaras y las direcciones especiales está en el [capítulo 5 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/05-ip.html). Mira ahora la red de tu propia casa.

### Práctica (en la terminal): Lo que te dio el DHCP de tu casa

Vas a ver la dirección, la puerta de enlace, el DNS y la concesión que tu router o tu ONT le dio a tu computadora, y la lista de vecinos que tu computadora conoce en la red de la casa. Solo se lee: no cambia nada.

```
# Windows
ipconfig /all
arp -a

# macOS
ipconfig getpacket en0
arp -a

# Linux
ip -4 addr show
ip route
ip neigh
```

1. Busca tu dirección IPv4, la máscara y la **puerta de enlace predeterminada** (en macOS, `router`; en Linux, la línea `default via` de `ip route`).
2. Busca el **servidor DHCP** y los **servidores DNS**. En Windows, mira también «Concesión obtenida» y «La concesión expira»; en macOS, `lease_time`, en segundos. En macOS, si estás por cable, cambia `en0` por `en1` u otra interfaz.
3. En la lista de `arp -a` o `ip neigh`, cuenta cuántos equipos de la red de tu casa aparecen.

**Qué observar:** en la mayoría de las casas, la puerta de enlace, el servidor DHCP y el DNS son la misma dirección, terminada en `.1` o `.254`: tu router, que en muchas casas con fibra es la ONT. La concesión suele durar entre unas horas y unos días. La lista de vecinos muestra solo los equipos con los que tu computadora habló hace poco, con su dirección física al lado; no es un inventario completo. Si tu dirección empieza con `169.254`, tu computadora no consiguió respuesta de ningún servidor DHCP. Si la puerta de enlace y el DNS no coinciden, quizá tu router reparte un DNS público o hay dos routers en fila, como verás más abajo.

## NAT en la ONT

Las direcciones privadas no pueden salir a Internet: si el celular de Carmen le mandara un pedido a un servidor con origen `192.168.1.30`, el servidor no tendría a quién responder. Por eso la ONT, al reenviar cada paquete hacia afuera, **cambia la dirección de origen** por su dirección pública `203.0.113.25` y un número de **puerto** libre, y anota el cambio en su **tabla NAT** (*NAT table*). Cuando vuelve la respuesta a ese puerto, la ONT busca la línea en su tabla, deshace el cambio y le entrega la respuesta al celular. Eso es **NAT** (*Network Address Translation*, traducción de direcciones de red), y la variante que hace la ONT, que cambia dirección y puerto para sacar a muchos equipos por una sola dirección, se llama **PAT** o **NAPT** (*Network Address Port Translation*, traducción de dirección y puerto). El **puerto** es el número de 16 bits que distingue cada conversación dentro de una misma dirección.

Los tipos de NAT, cuántas conexiones caben en una dirección y su flujo paso a paso están en el [capítulo 5 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/05-ip.html). Desde la ONT, alcanza con retener cuatro cosas:

- **La tabla tiene un tamaño.** La ONT guarda una línea por cada conversación abierta, y su memoria es finita. Una ONT barata con una casa llena de aparatos y alguien descargando con un programa que abre miles de conexiones puede llenar su tabla. Los síntomas son raros: páginas que cargan a medias o llamadas que se cortan, con la luz y la señal perfectas.
- **Las líneas vencen.** Una conversación sin tráfico se borra después de un tiempo: segundos o minutos para **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), más para **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión). Es la razón por la que algunas aplicaciones mandan un mensaje vacío cada tanto: para que su línea no venza.
- **El NAT solo deja entrar respuestas.** Si llega a `203.0.113.25` algo que nadie de adentro pidió, la ONT no encuentra línea en su tabla y lo descarta. Eso protege la casa, y es exactamente lo que le pasó a la cámara de Carmen.
- **Al NAT lo acompaña un cortafuegos** (*firewall*), las reglas que deciden qué tráfico pasa y cuál no. En la ONT, el NAT y el cortafuegos trabajan juntos, y en IPv6, como se verá, el cortafuegos queda solo.

## Abrir puertos, DMZ y UPnP: cámaras, juegos y acceso remoto

Para que la aplicación de Carmen llegue a la cámara desde la oficina, la ONT necesita la instrucción escrita de la analogía: una excepción en su tabla. Hay tres maneras de dársela, de la más controlada a la más abierta.

**El reenvío de puertos** (*port forwarding*) es una regla fija: «lo que llegue a la dirección pública por el puerto 8080, mándaselo a `192.168.1.20` por el puerto 80». Se configura en la página de la ONT o, en muchos operadores, desde el ACS a pedido del cliente. Exige que la cámara tenga su dirección reservada en el DHCP, y abre **un solo puerto hacia un solo equipo**.

*Diagrama: **Una conexión que entra hasta la cámara.** Tres participantes: el celular de Carmen en la oficina, la ONT de la casa y la cámara del patio; el tiempo corre hacia abajo. ① El celular pide conectarse a `203.0.113.25`, puerto 8080. ② La ONT no tiene una línea en su tabla NAT para esa conexión, pero sí una regla de reenvío: cambia el destino por `192.168.1.20`, puerto 80, anota la conversación y se la pasa a la cámara. ③ La cámara responde a la ONT. ④ La ONT cambia el origen por su dirección pública y le devuelve la respuesta al celular. Abajo, en gris, lo que pasa sin la regla: la ONT descarta el pedido en el paso ② y el celular espera hasta rendirse. Las flechas son de la capa de red; en cada una, el origen y el destino del paquete.* ([ver el diagrama](https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-diagrama-3))

**La DMZ de la ONT** manda **todo** lo que llega sin dueño a un solo equipo de la casa, en todos los puertos. El nombre viene de *demilitarized zone* (zona desmilitarizada), una red aparte que usan las empresas, pero en la ONT no separa nada: deja a ese equipo tan expuesto como si estuviera conectado directo a Internet. Tiene un solo uso razonable, que aparece en la sección siguiente: apuntar a otro router.

**UPnP** (*Universal Plug and Play*, conexión universal automática) permite que un programa o un equipo de la casa le pida a la ONT que le abra un puerto por su cuenta, sin que nadie entre a la configuración. Lo usan las consolas de juego, algunas aplicaciones de llamadas y muchas cámaras. Es cómodo, pero cualquier programa de la casa puede abrir puertos sin preguntar, incluido uno malicioso. Por eso muchos operadores lo entregan apagado, y otros lo dejan encendido porque las consolas sin él muestran un «NAT estricto» y generan llamadas.

Toda puerta abierta tiene un costo. Hay programas que recorren Internet entera probando puertos y contraseñas de fábrica, y una cámara con un puerto abierto aparece en sus listas en cuestión de horas. **Abrir solo lo justo, cambiar la contraseña de fábrica de la cámara y mantener su firmware al día** son condiciones, no recomendaciones. Por eso muchas cámaras modernas ni siquiera usan reenvío de puertos: se conectan desde adentro a un servidor del fabricante en la nube, y la aplicación del celular llega a la cámara por ahí. La conexión sale de la casa, como cualquier otra, y la ONT la deja pasar sin reglas.

Lucía le explicó a Carmen las dos opciones: activar en la aplicación la conexión por la nube del fabricante, que la cámara traía apagada, o pedir un reenvío de puertos con una reserva de dirección. Carmen eligió la nube, y en un minuto veía el patio desde la oficina.

## Doble NAT: la ONT y un router propio del cliente

El vecino de la casa 215, el del capítulo 7, conectó su router propio a un puerto de la ONT antes de que Fibra Ejemplo pasara su Internet a modo puente. Durante una semana su casa tuvo **dos routers en fila**, y su consola de juegos se quejaba de un «NAT estricto». Así se ve esa casa por dentro:

- La ONT tiene la dirección pública `203.0.113.40` y su red `192.168.1.0/24`. Le da al router del vecino, por DHCP, la `192.168.1.2`.
- El router del vecino trata esa `192.168.1.2` como si fuera su dirección hacia Internet y arma su propia red, `192.168.0.0/24`. La consola recibe la `192.168.0.15`.
- Cada paquete de la consola pasa por **dos traducciones**: el router cambia `192.168.0.15` por `192.168.1.2`, y la ONT cambia `192.168.1.2` por `203.0.113.40`.

Para salir a Internet, el **doble NAT** casi nunca molesta: navegar, ver videos y usar redes sociales funciona igual. Los problemas aparecen con todo lo que necesita **entrar**:

- **Los reenvíos tienen que estar en los dos routers.** Abrir un puerto en el router del vecino no sirve si la ONT no lo deja pasar primero, y al revés.
- **UPnP abre solo la primera puerta.** La consola le pide al router del vecino que abra su puerto, y el router lo hace, pero no sabe que hay otra puerta delante. Por eso la consola dice «NAT estricto».
- **Hay dos Wi-Fi.** Si la ONT tiene su Wi-Fi encendido, la casa tiene dos redes peleando por el aire, y los equipos se conectan a la que encuentran primero, como en el caso real del capítulo 1.
- **El operador ve solo la mitad.** Desde el ACS se ve la ONT, pero no el router de atrás, ni sus equipos, ni su Wi-Fi.

*Diagrama: **Dos routers en fila y tres formas de arreglarlo.** Arriba, la casa 215 con doble NAT: la consola con `192.168.0.15`, el router del vecino con `192.168.0.1` hacia adentro y `192.168.1.2` hacia la ONT, y la ONT con `192.168.1.1` y la pública `203.0.113.40`; una conexión que llega desde Internet se detiene en la ONT, que no tiene regla. Abajo, tres soluciones lado a lado. La ONT en modo puente: el router del vecino abre la sesión y recibe la dirección pública, y queda un solo NAT; es la mejor. La DMZ de la ONT apuntando al router: la ONT le pasa todo lo que llega al router, que decide con sus reglas; funciona y deja dos traducciones. Los reenvíos en los dos: funciona puerto por puerto, y hay que mantener dos configuraciones. Debajo de cada una, si UPnP sirve y qué ve el operador.* ([ver el diagrama](https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-diagrama-4))

La mejor solución es la del capítulo 7: **pasar la conexión de Internet de la ONT a modo puente**. El router del vecino abre la sesión PPPoE él mismo, recibe la dirección pública y queda un solo NAT. Si el operador no permite el modo puente, la segunda opción es la **DMZ de la ONT apuntando al router del cliente**: la ONT le pasa todo lo que llega sin dueño, y el router decide con sus propias reglas, incluidas las que abre UPnP. Es el único uso sensato de la DMZ: apuntar a otro equipo que tiene su propio cortafuegos.

## IPv6 en la casa

Todo lo anterior existe porque no alcanzan las direcciones IPv4: una por casa, compartida entre todos los equipos. **IPv6** resuelve el problema de fondo con direcciones de 128 bits, tantas que el operador le puede dar a cada casa millones de millones. Cómo se escriben y cómo funcionan está en el [capítulo 5 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/05-ip.html); aquí importa lo que hace la ONT.

Con IPv6, la ONT de Carmen no recibe **una** dirección: recibe **un bloque**. Después de abrir la sesión, le pide al BNG un prefijo con **DHCPv6** (la versión de DHCP para IPv6, [RFC 8415](https://www.rfc-editor.org/rfc/rfc8415)) usando la **delegación de prefijo** (*prefix delegation*), y el BNG le delega, por ejemplo, el bloque `2001:db8:214::/56`. Un /56 alcanza para 256 redes de tamaño /64, el tamaño normal de una red de casa. La ONT usa una de ellas para la red de la casa, `2001:db8:214:1::/64`, y la anuncia a todos los equipos.

Los equipos no piden dirección: **la arman ellos mismos**. La ONT manda cada tanto un **anuncio de router** (*Router Advertisement*) con el prefijo de la red, y cada celular, computadora o cámara le pega 64 bits propios al final. A ese mecanismo se le dice **SLAAC** (*Stateless Address Autoconfiguration*, autoconfiguración de direcciones sin estado). La mayoría de los sistemas, además, arman direcciones **temporales** que cambian cada tanto, para que nadie pueda seguir a un equipo por su dirección.

*Diagrama: **Cómo recibe IPv6 la casa de Carmen.** Cuatro participantes: el celular, la ONT, el BNG y, a la derecha, alguien en Internet; el tiempo corre hacia abajo. En la **delegación** (① a ④), con la sesión ya abierta, la ONT pide un prefijo con DHCPv6 (Solicit), el BNG le ofrece el bloque `2001:db8:214::/56` (Advertise), la ONT lo pide (Request) y el BNG lo confirma (Reply). En la **casa** (⑤ y ⑥), la ONT anuncia la red `2001:db8:214:1::/64` y el celular arma su propia dirección con ese prefijo, sin NAT. En la **puerta** (⑦ y ⑧), una conexión que llega desde Internet a la dirección de la cámara se detiene en el cortafuegos de la ONT, salvo que una regla la permita. Las flechas rosadas son DHCPv6 y las azules, capa de red.* ([ver el diagrama](https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-diagrama-5))

La consecuencia que más se confunde es esta: **con IPv6 no hay NAT, pero sí hay puerta**. La cámara de Carmen tiene una dirección IPv6 que es única en todo el mundo, y en principio cualquiera podría llegar a ella. Lo que lo impide es el **cortafuegos de la ONT**, que por defecto deja salir todo y deja entrar solo las respuestas, igual que el NAT pero sin traducir nada. Es lo que recomiendan las normas para los routers de casa, como la [RFC 6092](https://www.rfc-editor.org/rfc/rfc6092). Para ver la cámara por IPv6 desde afuera no hace falta un reenvío de puertos: hace falta **una regla en el cortafuegos** que permita entrar a esa dirección y ese puerto. Y desde una red que no tiene IPv6, como algunas redes de oficina, no se llega de ninguna manera.

En la práctica, casi todas las casas tienen las dos versiones a la vez: IPv4 con NAT para lo que todavía no habla IPv6, e IPv6 sin NAT para todo lo demás. Los grandes sitios y aplicaciones ya responden por IPv6, y ese tráfico no pasa por ninguna traducción.

### Práctica (en la terminal): ¿Qué dirección te ve Internet, en IPv4 y en IPv6?

Vas a pedirle a un servicio público que te diga desde qué dirección le llegas, una vez por IPv4 y otra por IPv6, y compararlas con las direcciones de tu computadora. Solo se consulta: no cambia nada.

```
# Windows
curl.exe -4 https://ifconfig.me
curl.exe -6 https://ifconfig.me
ipconfig

# macOS y Linux
curl -4 https://ifconfig.me
curl -6 https://ifconfig.me
ifconfig
```

1. Anota la dirección IPv4 del primer comando y compárala con la IPv4 de tu computadora. En Linux, si no tienes `ifconfig`, usa `ip addr`.
2. Mira si el segundo comando responde. Si da error, tu conexión no tiene IPv6.
3. Si responde, busca entre las direcciones IPv6 de tu computadora una que empiece igual que la que vio Internet. En Windows aparecen como «Dirección IPv6» y «Dirección IPv6 temporal».

**Qué observar:** la IPv4 que ve Internet no se parece a la `192.168.x.x` de tu computadora: entre las dos está el NAT de tu router, y tal vez otro del operador. La IPv6, si la tienes, es la de tu propia computadora, normalmente la temporal: no hubo traducción en el camino. Los primeros grupos son el prefijo que tu operador le delegó a tu casa. Si tienes una VPN encendida, verás la dirección de la VPN. Si en la página de estado de tu router la dirección del lado de Internet está entre `100.64` y `100.127`, o es privada, y no coincide con la IPv4 que ve Internet, hay un segundo NAT en el operador: es el tema de la sección siguiente.

## El CGNAT del operador está en «BNG»

Hay un caso en que ninguna regla de la ONT abre la puerta. Cuando un operador no tiene direcciones IPv4 públicas para todos sus clientes, le da a la ONT una dirección que tampoco es pública, del rango `100.64.0.0/10`, y hace una segunda traducción en su red, compartiendo una misma dirección pública entre decenas de casas. Eso es **CGNAT** (*Carrier-Grade NAT*, NAT de nivel operador). Para salir a Internet no se nota; para entrar desde afuera por IPv4, el paquete muere en el CGNAT, que no sabe a qué casa mandarlo, antes de llegar a la ONT. Ni el reenvío, ni la DMZ, ni UPnP ayudan. Las salidas son tres: una IP pública como servicio del operador, IPv6 o la conexión por la nube del fabricante. Cómo funciona el CGNAT, cómo se reparten los puertos y qué registros guarda el operador está en el curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html), en su capítulo 9.

Prueba ahora los cuatro escenarios con la cámara de Carmen.

> **Laboratorio interactivo: Abre la puerta**
>
> Elige cómo está conectada la casa (NAT simple, doble NAT con un router propio, CGNAT o IPv6) y activa las reglas que quieras: un reenvío de puertos en la ONT, uno en el router propio, la DMZ de la ONT, el modo puente o una regla en el cortafuegos IPv6. Después aprieta «Conectar desde la oficina» y mira hasta dónde llega la conexión, dónde se detiene y por qué.
>
> Direcciones de ejemplo. En los cuatro escenarios, la salida desde la casa hacia Internet funciona igual: lo que cambia es lo que puede entrar.
>
> Se usa en la página: https://aaramirez.github.io/ont/09-la-red-de-la-casa.html#09-lab-1

> **Un caso real.** Un operador FTTH de la región recibía muchas llamadas de jugadores con «NAT estricto» en la consola. Al revisarlas, la mayoría tenía dos routers en fila: la ONT router del operador y un router propio comprado para jugar, conectado detrás sin cambiar nada. El operador sumó al guion de atención una pregunta («¿tiene otro router conectado a la ONT?») y una acción remota: pasar la conexión de Internet de la ONT a modo puente y apagar su Wi-Fi, con el acuerdo del cliente. Las llamadas por ese motivo bajaron mucho. Las que quedaron eran de clientes detrás de CGNAT, y para ellos el operador ofreció una IP pública como servicio adicional. La lección: antes de abrir puertos, contar cuántas traducciones hay entre el equipo e Internet.

> **En la práctica.** Ante «no puedo ver mi cámara desde afuera» o «mi consola dice NAT estricto», el orden que ahorra tiempo es contar puertas. Primera: ¿la dirección del lado de Internet de la ONT es pública o es una `100.64.x.x`? Si es del rango de CGNAT, ninguna regla en la casa lo resuelve. Segunda: ¿hay otro router detrás de la ONT? Si lo hay, modo puente o DMZ hacia ese router. Tercera: ¿el equipo tiene su dirección reservada y su reenvío o su regla de cortafuegos? Y siempre, la pregunta que evita la mitad del trabajo: ¿el fabricante ofrece conexión por la nube? Si la ofrece, casi siempre es la opción más segura.

La idea con la que cierra este capítulo es la que ordena todos estos reclamos: **la ONT router es la puerta de la casa: reparte direcciones adentro y decide qué entra desde afuera.**

### Pruébate

- **¿Qué cuatro datos le da la ONT a un equipo por DHCP y por qué el DNS suele ser la propia ONT?**
  Respuesta: Dirección, máscara, puerta de enlace y DNS. La ONT reparte su propia dirección como DNS y reenvía las preguntas a los servidores que le dio el BNG al abrir la sesión.
- **¿Por qué hay que reservar la dirección de una cámara antes de abrirle un puerto?**
  Respuesta: Porque el reenvío apunta a una dirección fija; si la cámara recibe otra dirección al renovar su concesión, la regla queda apuntando a un equipo equivocado o a ninguno.
- **¿Qué diferencia hay entre un reenvío de puertos y la DMZ de la ONT?**
  Respuesta: El reenvío manda un solo puerto a un solo equipo; la DMZ manda todo lo que llega sin dueño, en todos los puertos, a un equipo, que queda expuesto como si estuviera directo en Internet.
- **En una casa con doble NAT, ¿por qué UPnP no alcanza para que la consola reciba conexiones?**
  Respuesta: Porque UPnP abre el puerto solo en el router al que está conectada la consola; la ONT, que está delante, no se entera y sigue descartando lo que llega.
- **Con IPv6 no hay NAT. ¿Por qué igual no se puede entrar a la cámara desde afuera sin configurar nada?**
  Respuesta: Porque el cortafuegos de la ONT deja entrar solo respuestas a lo que salió de la casa; hace falta una regla que permita esa dirección y ese puerto.
- **Si la ONT tiene una dirección `100.64.12.7` del lado de Internet, ¿sirve un reenvío de puertos en la ONT?**
  Respuesta: No: es una dirección de CGNAT; la conexión que viene de Internet muere en el CGNAT del operador antes de llegar a la ONT. Hace falta una IP pública, IPv6 o la conexión por la nube del fabricante.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *hairpinning* o NAT *loopback* y por qué a veces no puedes ver tu cámara usando tu dirección pública desde dentro de tu propia casa?
   Pista: busca «NAT hairpinning [RFC 4787](https://www.rfc-editor.org/rfc/rfc4787)».
2. ¿Qué es PCP y cómo pretende reemplazar a UPnP y servir incluso detrás de CGNAT?
   Pista: busca «Port Control Protocol [RFC 6887](https://www.rfc-editor.org/rfc/rfc6887)».
3. ¿Cómo funcionan las direcciones IPv6 temporales y cada cuánto cambian en tu sistema operativo?
   Pista: busca «IPv6 temporary addresses [RFC 8981](https://www.rfc-editor.org/rfc/rfc8981)».
4. ¿Qué es mDNS y cómo encuentran las impresoras y los televisores a los demás equipos de la casa sin un servidor DNS?
   Pista: busca «multicast DNS [RFC 6762](https://www.rfc-editor.org/rfc/rfc6762)».
5. ¿Por qué algunos operadores delegan un /56 a cada casa y otros un /60 o un /48?
   Pista: busca «RIPE-690 IPv6 prefix delegation end users».

### Para saber más

- [IP: direcciones, subredes, ARP, NAT e IPv6, capítulo 5 de Cómo funciona un telco](https://aaramirez.github.io/telco/05-ip.html) · lectura
- [BNG: la puerta de banda ancha (temario)](https://aaramirez.github.io/bng/temario.html) · curso
- [RFC 2131: Dynamic Host Configuration Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc2131) · norma
- [RFC 7084: requisitos básicos de IPv6 para routers de casa (inglés)](https://www.rfc-editor.org/rfc/rfc7084) · norma
- [RFC 6092: seguridad básica recomendada para routers de casa con IPv6 (inglés)](https://www.rfc-editor.org/rfc/rfc6092) · norma

---

# La luz que llega: potencia óptica y alarmas de la ONT

*Antes de preguntar por el Wi-Fi o por la factura, hay una pregunta que lo decide todo: ¿cuánta luz le llega a la ONT? Este capítulo enseña a leer las dos potencias del equipo, a saber cuándo están en rango, a reconocer la luz LOS roja y a entender el último aviso que manda la ONT cuando se queda sin energía.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/10-diagnostico-optico.html.

En el capítulo 2, Carmen llamó a Fibra Ejemplo porque se le había prendido una luz roja, y Lucía, la agente de atención, resolvió la llamada preguntando por las luces. Pero Lucía tenía algo más que la voz de Carmen: en su pantalla, la ficha de la casa 214 mostraba tres datos de la ONT. Hasta la noche anterior recibía la luz a −21,4 dBm, como siempre; desde las 7:42 no recibía nada, y la última alarma decía «LOS», sin ningún aviso de corte de energía. Las demás casas de su caja seguían en línea.

Con esos tres datos Lucía ya sabía lo más importante antes de escuchar la descripción de las luces: **el problema era de luz, no de energía; era de esa casa sola, no del barrio; y ningún reinicio lo iba a arreglar.** Las luces lo confirmaron, y la pregunta por el cable encontró el latiguillo aplastado bajo la pata de un sillón.

Este capítulo enseña a leer esos datos: qué potencias mide la ONT, qué rango se considera sano, qué significa cuando la luz es poca, demasiada o inestable, y qué alarmas manda la ONT cuando se queda sin luz o sin energía. Es la base de todo el diagnóstico de la parte 4.

*Diagrama: **Las dos potencias de la ONT.** En el centro, la ONT de la casa 214 con su módulo óptico. Por la fibra llegan, de izquierda a derecha, la luz de bajada de 1490 nm que manda la OLT (naranja), y salen, de derecha a izquierda, las ráfagas de subida de 1310 nm de la propia ONT. Tres medidores marcan quién mide qué: la ONT mide la luz que recibe (**Rx**, −21,4 dBm en la casa de Carmen) y la que emite su láser (**Tx**, unos +2 dBm); la OLT mide la luz que le llega de cada ONT, ráfaga por ráfaga (unos −23 dBm). Debajo, los datos que acompañan a las potencias en el módulo: temperatura, tensión y corriente del láser. A la derecha, por dónde viaja cada dato: la página de la ONT, OMCI hacia la OLT y TR-069 hacia el ACS.* ([ver el diagrama](https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-diagrama-1))

## Potencia recibida y potencia enviada: los dos números que importan

> **Imagínalo así.** Piensa en dos personas que hablan a gritos de un lado al otro de un valle. Cada una sabe dos cosas: qué tan fuerte grita ella y qué tan fuerte le llega la voz de la otra. Si la voz que llega es un susurro, puede ser que el otro grite poco o que el viento se la lleve en el camino. Para saber cuál de las dos cosas pasa, hay que comparar lo que sale de una boca con lo que llega al otro oído.

La ONT mide la luz en su **módulo óptico** (*optical module*), la pieza que tiene el láser que emite y el **fotodetector** (*photodetector*), el sensor que convierte la luz en corriente eléctrica. Igual que los módulos enchufables de los equipos de red, ese módulo tiene **diagnóstico digital** (*Digital Diagnostic Monitoring*, DDM, monitoreo de diagnóstico digital): cada pocos segundos lee sus propios sensores y deja los valores disponibles para quien los pida. Son cinco números, y dos de ellos son los que importan para el diagnóstico.

**La potencia recibida** (*received optical power*, Rx), la luz de bajada de 1490 nm que manda la OLT, después de recorrer la fibra y pasar por los splitters. Es el número que dice si la fibra está bien. En la casa más lejana de Las Acacias, la del fondo de la manzana 32, a 4,6 km de fibra, el diseño dice que llegan **−21,6 dBm**.

**La potencia enviada** (*transmitted optical power*, Tx), la luz de subida de 1310 nm que emite el láser de la ONT. No depende de la fibra sino del propio equipo: es lo que el láser «grita». En una ONT sana ronda unos +2 dBm.

La unidad es el **dBm** (decibeles referidos a un milivatio): 0 dBm es un milivatio, los números negativos son luz más débil y **cada 3 dB menos es la mitad de la luz**. Por eso −24 dBm no es «un poco menos» que −21: es la mitad de luz. El curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html) explica la escala y las cuentas; aquí basta con leerla.

Los otros tres números del módulo sirven para interpretar los dos primeros:

- **La temperatura** del módulo. Una ONT encerrada en un mueble sin ventilación, o al sol en una ventana, trabaja caliente, y el láser rinde menos con calor.
- **La tensión** (*supply voltage*) con que se alimenta el módulo. Si baja, la fuente de energía está fallando.
- **La corriente de polarización del láser** (*laser bias current*), cuánta corriente necesita el láser para emitir su luz. Con los años el láser se gasta y pide más corriente para dar la misma potencia: una corriente que sube mes a mes es un láser que se acerca al final de su vida.

### Quién ve cada número

La ONT mide su Rx y su Tx, pero esos números no se quedan en la casa. Viajan por tres caminos:

- **A la OLT, por OMCI.** La **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU) es el canal de gestión que viaja dentro de la misma fibra, y que el capítulo 6 recorre. En su catálogo de entidades, la norma UIT-T G.988 define una para la interfaz óptica de la ONT, el **ANI-G** (*Access Network Interface*, interfaz de la red de acceso), con atributos para la potencia recibida, la potencia emitida y los umbrales de alarma. Cuando el gestor de la OLT muestra «Rx de la ONT: −21,6 dBm», es ese dato el que leyó.
- **Al ACS, por TR-069.** El modelo de datos del equipo, que es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), también tiene un objeto para la interfaz óptica, y muchos operadores lo leen desde ahí para mostrarlo en la pantalla de atención.
- **A la página de la ONT.** Casi todas las ONT tienen una página de estado, en la dirección de la puerta de enlace de la casa, con una sección de información óptica o «PON». El capítulo 11 la usa en la llamada.

Hay un cuarto número que no mide la ONT: **la potencia que recibe la OLT** de cada ONT. La mide el módulo del puerto de la OLT, ráfaga por ráfaga. En Las Acacias, la ONT emite unos +2 dBm, la subida pierde unos 25 dB en el camino y a la OLT llegan unos −23 dBm. Cómo la OLT vigila esos valores para todo el barrio es tema del capítulo [Vigilar la OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) del curso [OLT](https://aaramirez.github.io/olt/temario.html).

Comparar los números de los dos lados es lo que la analogía del valle enseñaba:

| Lo que se ve | Qué suele indicar |
|---|---|
| Rx de la ONT baja y Rx de la OLT también baja | La fibra pierde en los dos sentidos: un conector sucio, una curva, un empalme malo |
| Rx de la ONT bien, Tx de la ONT bajo y Rx de la OLT bajo | El láser de la ONT está débil: el equipo, no la fibra |
| Rx de la ONT bien, Tx de la ONT bien, Rx de la OLT bajo | Algo pierde solo en la subida o la lectura de un lado está mal calibrada: se mide en campo |
| Las dos bien | La parte óptica no es el problema: hay que buscar más arriba |

Una advertencia: **la ONT no es un instrumento de precisión.** Su lectura puede errar por un par de decibeles. Sirve muy bien para comparar una ONT consigo misma a lo largo del tiempo y con sus vecinas; para certificar una instalación o buscar un tramo dañado, el técnico usa su medidor PON, como cuenta el capítulo [Medir la potencia](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) del curso GPON.

## El rango de una ONT GPON clase B+: de −8 a −27 dBm

¿Cuánta luz necesita una ONT? Lo dice la norma de la capa física de GPON, la **UIT-T G.984.2**. La norma ordena los equipos en **clases ópticas** (*optical classes*), según cuánta pérdida de luz toleran entre la OLT y la ONT. La más común en las ONT de hogar es la **clase B+**, y para ella fija estos valores:

| Valor (ONT clase B+) | En la norma | Qué quiere decir |
|---|---|---|
| **Sensibilidad** (*sensitivity*) | −27 dBm | La luz más débil con que el receptor todavía entiende la señal con muy pocos errores |
| **Sobrecarga** (*overload*) | −8 dBm | La luz más fuerte que el receptor tolera sin saturarse |
| **Potencia emitida** (*mean launched power*) | de +0,5 a +5 dBm | Lo que debe emitir el láser de subida |

La **sensibilidad** se define con una tasa de errores muy baja: en la norma, un bit equivocado cada diez mil millones (una **tasa de error de bit**, *bit error rate*, BER, de 10⁻¹⁰). No es que a −27,1 dBm la ONT se apague: es que por debajo de ese número **los errores empiezan a crecer muy rápido**, y unos decibeles más abajo ya no hay forma de entender la señal.

La **ventana** (*window*) de trabajo de la ONT es, entonces, **de −8 a −27 dBm**. Todas las ONT de Las Acacias caen cerca del medio. La más lejana recibe −21,6 dBm, y la más cercana, a 3,2 km de fibra, unos −21,2: solo cuatro décimas de diferencia, porque casi toda la pérdida la ponen los dos splitters 1:8 del barrio, 21 dB entre los dos, y no la distancia. Hasta el borde de −27 le quedan a la casa más lejana **5,4 dB**: un poco más que lo que se come un conector muy sucio.

*Diagrama: **La regla de la potencia recibida.** Una barra horizontal de −4 dBm, a la izquierda, a −32 dBm, a la derecha. Cinco tramos: la sobrecarga, más allá de −8 (rojo); la zona normal, de −8 a −24 (verde); el margen corto, de −24 a −27 (ámbar), donde todavía hay servicio pero poca reserva; fuera de rango, de −27 a unos −30, donde los errores crecen y el servicio se corta a ratos (rojo); y la pérdida de señal, más abajo (gris). Sobre la barra, las casas de Las Acacias: la más cercana a −21,2 y la más lejana a −21,6, con una llave que mide los 5,4 dB que le quedan hasta el borde. También aparece la clienta de la manzana 27 del curso GPON, a −25,8 por un conector sucio. Los límites de −8 y −27 son de la norma; el aviso en −24 y el piso de unos −30 son valores de ejemplo de un operador.* ([ver el diagrama](https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-diagrama-2))

Hay una zona de la barra que no está en la norma, pero sí en la práctica de casi todos los operadores: **el margen corto**, entre −24 y −27 dBm. Una ONT ahí funciona, pero cualquier cosa que agregue pérdida, un conector que se ensucia, una curva que se aprieta o un empalme que envejece, la saca de la ventana. Por eso Fibra Ejemplo exige que una instalación nueva quede en −24 dBm o más, y por eso muchos gestores de OLT pintan de amarillo las ONT entre −24 y −27. Dónde poner esos umbrales es una decisión del NOC que el curso OLT discute a fondo.

### Práctica (en el navegador): Busca la ventana de la ONT en la norma

La UIT publica sus recomendaciones gratis. Vas a encontrar en la norma los valores de este capítulo. Solo lectura: necesitas un lector de PDF.

1. Abre la página de la [Recomendación UIT-T G.984.2](https://www.itu.int/rec/T-REC-G.984.2) y descarga la versión en vigor (el enlace dice *In force*; el PDF está en inglés).
2. Busca la palabra *B+*: la clase aparece en una enmienda o en un anexo, según la edición. Encuentra la tabla de la ONU (así llama la norma a la ONT) y anota la sensibilidad mínima, la sobrecarga mínima y el rango de potencia emitida.
3. En la misma tabla, busca la tasa de error de referencia (*BER*) con que se define la sensibilidad.
4. Compara con la tabla de la OLT de la misma clase: ¿cuál de los dos receptores es más sensible?

**Qué observar:** deberías encontrar −27 dBm de sensibilidad, −8 dBm de sobrecarga y una potencia de emisión entre +0,5 y +5 dBm para la ONU de clase B+, con una BER de referencia de 10⁻¹⁰. El receptor de la OLT de la misma clase es un poco más sensible (−28 dBm), porque recibe ráfagas de muchas casas y la norma le exige más. Si la página cambió de forma, busca «ITU-T G.984.2 class B+ ONU sensitivity».

## Muy poca luz, demasiada luz y luz que sube y baja

Un número fuera de la ventana no dice por sí solo qué pasa. Hay tres formas de estar mal, y cada una tiene sus causas y sus síntomas.

### Muy poca luz

Es el caso de todos los días. La luz llega, pero débil, y la ONT empieza a equivocarse al leer los bits. GPON tiene una defensa: la **corrección de errores hacia adelante** (*Forward Error Correction*, FEC), que agrega a cada bloque de datos unos bits de control con los que el receptor puede reparar algunos errores sin pedir que se repita nada. Mientras la FEC alcanza, el cliente no nota nada; la ONT y la OLT sí lo notan, porque cuentan los bloques que tuvieron que corregir y los que ya no pudieron.

Por eso la potencia baja tiene una progresión típica, que conviene reconocer en la voz del cliente:

1. **Margen corto** (−24 a −27): todo anda; solo un contador de errores corregidos que sube. El cliente no llama.
2. **En el borde** (cerca de −27): la FEC no alcanza a ratos. Hay paquetes perdidos, videollamadas que se congelan, juegos que se traban. El cliente dice «anda lento» o «se pega».
3. **Fuera de rango** (por debajo de −27): la ONT pierde la sincronía con la OLT, se cae, vuelve a entrar, se cae otra vez. El cliente dice «se corta a cada rato».
4. **Sin luz**: la ONT declara LOS y queda fuera de servicio. El cliente dice «no tengo Internet» y ve la luz roja.

Las causas son las de la planta: un conector sucio, una curva cerrada, un empalme malo, agua en una caja. El curso GPON las recorre en [Fallas de planta](https://aaramirez.github.io/gpon/13-fallas-de-planta.html). Desde la casa interesan dos pistas. Si la pérdida empezó el día que el cliente movió un mueble, la sospechosa es una curva o un latiguillo pisado dentro de la casa. Y si el latiguillo está enrollado con vueltas apretadas o doblado contra una esquina, basta con mirarlo.

### Demasiada luz

Parece raro, pero también falla. Con más de −8 dBm el receptor de la ONT se **satura** (*saturates*): es como mirar una linterna directo a los ojos, que encandila tanto que no se ve nada. Los bits se deforman y aparecen errores, igual que con poca luz.

En un barrio como Las Acacias no puede pasar: con dos splitters en el camino, la luz nunca llega tan fuerte. Pasa en tres situaciones concretas:

- **Una ONT en la misma central o muy cerca, sin splitters**, como la de una oficina del operador o una prueba con un latiguillo directo a la OLT.
- **Un enlace con un solo splitter chico**, como un 1:2 o 1:4, en un edificio pegado a la central, sobre todo con una OLT de **clase C+**, que emite más fuerte.

La solución es un **atenuador** (*attenuator*), una pieza pasiva que se intercala en la fibra y resta una cantidad fija de luz, por ejemplo 5 o 10 dB. Nunca se resuelve «aflojando el conector»: eso agrega pérdida, sí, pero también suciedad y reflexiones.

### Luz que sube y baja

El caso más difícil de diagnosticar es la potencia que **no se queda quieta**. A las diez de la mañana la ONT recibe −22 dBm; a las tres de la tarde, −27,5; a las diez de la noche, otra vez −22. El cliente dice que «se corta en la tarde», el técnico va a las diez de la mañana, mide −22 y no encuentra nada.

Las causas típicas son tres:

- **Un conector flojo o un latiguillo que se mueve**: con la puerta que se abre, la mascota que pasa o el viento que mueve el cable aéreo.
- **Una curva que cambia con la temperatura**: el plástico del cable se dilata y se contrae, y una curva que de noche es inocente se cierra con el calor de la tarde. Las curvas, además, pierden más en los colores largos: una curva afecta más a la bajada de 1490 nm que a la subida de 1310. Si la Rx de la ONT cae mucho y la Rx de la OLT casi nada, la curva es buena sospechosa.
- **Agua en una caja o en un empalme**, que entra con la lluvia y se va con el sol.

La herramienta para estos casos no es una medición sino **la historia**: el gestor de la OLT guarda la potencia de cada ONT cada cierto tiempo, y una gráfica de una semana muestra el patrón que una medición suelta nunca va a ver.

*Diagrama: **Cuatro historias de potencia.** Cuatro gráficas de una semana, una debajo de la otra, con la potencia recibida de una ONT en el eje vertical y la franja de −8 a −27 dBm en verde. Arriba, una ONT sana: una línea casi plana en −21,6. Segunda, una degradación lenta: la línea baja medio decibel por día y entra en el margen corto; es un conector que se ensucia. Tercera, la luz que sube y baja con el día: cada tarde la línea cae por debajo de −27 y cada noche se recupera; es una curva que cambia con el calor. Abajo, un corte: la línea va plana y de golpe desaparece; es la fibra cortada. A la derecha de cada una, lo que diría el cliente y qué técnico conviene mandar.* ([ver el diagrama](https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-diagrama-3))

Prueba las tres formas de estar mal en el laboratorio. Empieza por las casas de Las Acacias y luego mueve la potencia hacia los extremos.

> **Laboratorio interactivo: Semáforo de potencia**
>
> Mueve la potencia que recibe la ONT y mira en qué zona cae, cuántos errores tiene que corregir y qué notaría el cliente. Prueba los botones de Las Acacias, del conector sucio y de la oficina junto a la central. Después sube la variación diaria y mira cómo una ONT que «en promedio está bien» se cae todas las tardes.
>
> Los bordes de −8 y −27 dBm son de la norma UIT-T G.984.2 para una ONT clase B+. El aviso en −24, el piso de pérdida de señal en −30 y la curva de errores son de ejemplo: cada receptor tiene la suya.
>
> Se usa en la página: https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-lab-1

### Práctica (en la terminal): Cuánta pérdida aguanta la casa más lejana

Vas a calcular cuánta luz le queda a la ONT de la casa más lejana de Las Acacias si se le suman pérdidas extra, como un conector sucio o una curva. Es solo una cuenta: no toca nada de tu computadora.

```
# Windows (PowerShell)
foreach ($extra in 0,1,2,3,4,5,6) { "{0} dB extra -> {1} dBm" -f $extra, (-21.6 - $extra) }
foreach ($extra in 0,1,2,3,4,5,6) { "{0} dB extra -> {1:N2} % de la luz" -f $extra, (100 * [math]::Pow(10, -$extra/10)) }

# macOS y Linux
for extra in 0 1 2 3 4 5 6; do awk -v e=$extra 'BEGIN{printf "%d dB extra -> %.1f dBm\n", e, -21.6-e}'; done
for extra in 0 1 2 3 4 5 6; do awk -v e=$extra 'BEGIN{printf "%d dB extra -> %.2f %% de la luz\n", e, 100*10^(-e/10)}'; done
```

1. En la primera lista, marca en qué línea la potencia pasa de −24 dBm (el margen corto) y en cuál pasa de −27 dBm (fuera de la ventana).
2. En la segunda lista, mira qué porcentaje de la luz original queda en cada caso.
3. Cambia −21.6 por −21.2, la casa más cercana, y repite la primera lista.

**Qué observar:** la casa más lejana entra en el margen corto con 3 dB extra y sale de la ventana con unos 6 dB; la más cercana, casi igual, porque las dos están a la misma distancia práctica de los splitters. Esos 3 dB que bastan para pasar a amarillo son la mitad de la luz (la segunda lista dice 50 %), y es lo que puede comerse un solo conector sucio. Por eso el margen de un barrio no se mide en kilómetros sino en conectores.

## La luz LOS roja: sin señal en la fibra

Casi todas las ONT tienen una luz rotulada **LOS** (*Loss of Signal*, pérdida de señal) que en un equipo sano está **apagada**. Si se enciende en rojo, la ONT está diciendo una cosa precisa: **no le llega la luz de la OLT**, o le llega tan débil que no la distingue del ruido. Las luces de la ONT y sus combinaciones son tema del capítulo 2; aquí interesa qué hay detrás de esa luz roja.

Cuando el receptor deja de detectar la bajada, la ONT no se queda esperando. La norma de convergencia de GPON, la **UIT-T G.984.3**, le dice qué hacer:

1. **Detecta la pérdida.** El receptor deja de ver la señal (LOS) o la ve pero no encuentra el comienzo de las tramas (*Loss of Frame*, LOF, pérdida de trama).
2. **Se calla.** Sin bajada, la ONT no sabe cuándo es su turno para hablar, y hablar fuera de turno taparía a sus vecinas. Por eso apaga su láser. Pasa a un estado de espera que la norma llama **O6** o *POPUP*.
3. **Espera un rato.** Si la luz vuelve pronto, por ejemplo porque alguien movió el latiguillo y lo volvió a acomodar, la OLT la recupera rápido, sin repetir toda la activación.
4. **Vuelve a empezar.** Si la luz no vuelve antes de que venza un temporizador, la ONT regresa al estado inicial, **O1**, y cuando la luz aparezca tendrá que pasar otra vez por la activación completa del capítulo 4.

Del otro lado, la OLT nota que en los turnos que le asignó a esa ONT no llega ninguna ráfaga. Después de unos pocos turnos vacíos, levanta su propia alarma de LOS para esa ONT y avisa al gestor. Fíjate en lo que **no** pasa: la ONT nunca le dice a la OLT «perdí la luz», porque justamente perdió la luz y se calló. La OLT lo deduce del silencio.

*Diagrama: **Qué pasa cuando se corta la fibra.** Cuatro participantes: el cliente, la ONT de la casa, la OLT y el gestor de la OLT; el tiempo corre hacia abajo. ① La bajada deja de llegar a la ONT (el latiguillo quedó aplastado bajo un sillón). ② La ONT detecta LOS, apaga su láser y pasa al estado O6. ③ Se enciende la luz LOS roja: el cliente la ve. ④ La OLT da el turno de la ONT y no llega nada; ⑤ después de varios turnos vacíos levanta la alarma de LOS de esa ONT y ⑥ la manda al gestor. ⑦ Vence el temporizador y la ONT vuelve al estado O1. En la fase de regreso, cuando se acomoda la fibra: ⑧ la luz llega otra vez, ⑨ la ONT repite la activación y ⑩ la OLT despeja la alarma. Las flechas naranjas son de la capa física; las verdes, de la de enlace. A la derecha, cuánto sabe cada uno de la causa: la ONT sabe que no tiene luz, la OLT sabe que la ONT calló sin avisar.* ([ver el diagrama](https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-diagrama-4))

### LOS roja frente a PON parpadeando

La luz LOS roja se confunde con otra situación que también deja al cliente sin servicio: la luz **PON parpadeando** con la LOS apagada. Son mundos distintos:

- **LOS roja**: no llega luz. El problema está **en la fibra**, entre la ONT y la OLT: el latiguillo, la roseta, la acometida, la caja o algo más arriba. La ONT no puede hacer nada.
- **PON parpadeando, LOS apagada**: llega luz, la ONT la entiende y está intentando activarse, pero la OLT no la autoriza o no termina de configurarla. El problema **no está en la fibra**: suele ser un número de serie o una LOID que no coincide, un tema del capítulo 5.

Qué hace exactamente cada luz depende del fabricante (si parpadea o queda fija, de qué color es), porque la norma de GPON no define las luces. El manual de cada modelo lo dice, y conviene que el guion de atención lo traiga ya traducido.

Lo que nunca se le pide al cliente es desconectar el latiguillo para «limpiarlo» o mirar la punta: la luz de la fibra es invisible y no conviene mirarla, y un conector limpiado con la ropa queda peor que antes.

## El último aviso: la ONT avisa que se queda sin energía

Ahora el otro caso. La ONT de don Raúl, en la manzana 9, desaparece de la OLT a las 6:10. Si la OLT solo supiera que calló, no distinguiría una fibra cortada de un enchufe desconectado. Pero sabe, porque la ONT alcanzó a decirlo.

Cuando la fuente de energía deja de entregar corriente, la ONT no se apaga en el acto: tiene un **condensador** (*capacitor*), un pequeño depósito de energía en su circuito que la mantiene viva unos milisegundos. La ONT vigila la tensión de su alimentación y, apenas la ve caer, usa esos milisegundos para una sola cosa: mandar a la OLT un último mensaje por el **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), el canal de mensajes cortos de la PON. El mensaje se llama, literalmente, **dying gasp** (último aliento), y la norma G.984.3 lo define como uno de los mensajes de subida.

*Diagrama: **El último aliento.** Cuatro participantes: la fuente de energía de la casa, la ONT, la OLT y el gestor; el tiempo corre hacia abajo y la escala de la izquierda está en milisegundos. ① La fuente deja de entregar corriente (corte de luz o enchufe desconectado). ② La ONT detecta que su tensión cae y empieza a vivir del condensador. ③ En su siguiente turno de subida manda el mensaje PLOAM *dying gasp*. ④ Se apaga. ⑤ La OLT registra el último aliento y, cuando los turnos siguientes llegan vacíos, ⑥ marca a la ONT como caída por energía, no por fibra, y ⑦ avisa al gestor con esa causa. Abajo, una franja gris compara este caso con el corte de fibra del diagrama anterior: allí la ONT calla sin avisar; aquí alcanza a decir por qué.* ([ver el diagrama](https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-diagrama-5))

Con ese mensaje, el diagnóstico cambia por completo:

| Lo que vio la OLT | Lo que probablemente pasó | Qué hacer |
|---|---|---|
| *Dying gasp* de una sola casa | Se cortó la energía en la casa, se desenchufó la ONT, se apagó la regleta o falló la fuente | Preguntar por el enchufe y la fuente; no mandar a nadie a la fibra |
| *Dying gasp* de muchas casas en el mismo minuto | Corte de electricidad en la zona | Esperar a la empresa eléctrica; avisar a los clientes; no abrir un caso por casa |
| LOS sin *dying gasp* | La ONT siguió encendida pero perdió la luz | Revisar la fibra, de la casa hacia la calle |

Hay dos detalles que conviene conocer. El primero: el último aliento **no siempre llega**. Si la ONT es vieja, si su condensador se gastó o si la energía no cae de golpe sino de a poco, el mensaje puede no salir, y la caída aparece como un LOS. Una ONT que «pierde la luz» exactamente a la misma hora que un corte eléctrico en el barrio probablemente se quedó sin energía, aunque no lo haya dicho.

El segundo: algunas ONT tienen **batería de respaldo** (*battery backup*), sobre todo donde la regulación pide que el teléfono fijo funcione durante un corte de luz para poder llamar a emergencias. Una ONT con batería no manda el último aliento cuando se corta la luz de la casa: sigue funcionando, y puede avisar por OMCI que está trabajando con batería o que la batería está baja. El último aliento llega horas después, cuando la batería se agota.

> **Laboratorio interactivo: ¿Luz o fibra?**
>
> Es un puerto de la OLT de Las Acacias, con sus 64 casas agrupadas por caja. En cada caso, algunas ONT acaban de caer con un último aliento (rayo gris) o con LOS (rojo). Mira cuántas son, dónde están y a qué hora cayeron, y elige qué pasó: una casa sin energía, una casa sin luz, una caja, todo el puerto o un corte eléctrico en la zona. El laboratorio te dice si acertaste y a quién habría que mandar.
>

>
> Se usa en la página: https://aaramirez.github.io/ont/10-diagnostico-optico.html#10-lab-2

## De la ONT hacia la calle: cuándo el problema es de planta

La ONT ve solo lo que llega a su puerta. Sabe cuánta luz recibe, pero no dónde se perdió la que falta. Para ubicar el tramo hay que salir de la casa, y esa es la frontera de este curso: **la fibra, los splitters y las cajas son del curso GPON**, que tiene el capítulo [Medir la potencia](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) con el medidor PON y la búsqueda del tramo, y el de [Fallas de planta](https://aaramirez.github.io/gpon/13-fallas-de-planta.html) con los patrones y el despacho.

Desde la ONT se puede hacer, sin embargo, la pregunta que decide a quién se llama: **¿le pasa solo a esta casa?** La respuesta está en las vecinas.

- **Solo esta ONT está mal y sus vecinas de la misma caja están bien**: el problema está entre la caja y la ONT. Es decir, la acometida, la roseta, el latiguillo o la propia ONT. Es la visita de un técnico de instalación, y puede empezar con una pregunta al cliente sobre muebles, mascotas y obras en la casa.
- **Todas las ONT de una caja bajaron a la vez**: el problema está en la caja o en la fibra que la alimenta. Es la cuadrilla de planta.
- **Todas las de un puerto**: la troncal, el splitter del armario o la OLT. Es el NOC.

Una ONT con la potencia en rango, en cambio, **descarta la fibra**: si la luz llega bien, reiniciar, limpiar o cambiar la acometida no va a arreglar nada, y el diagnóstico tiene que seguir hacia la sesión, la red de la casa y el Wi-Fi, como enseña el capítulo 11.

> **Un caso real.** Un operador FTTH de la región notó que buena parte de las visitas de «sin servicio» terminaban con el técnico escribiendo «ONT desenchufada» o «corte de luz en la casa». Al revisar, vio que su pantalla de atención mostraba «ONT fuera de línea» para cualquier caída, sin la causa que la OLT ya conocía. Agregó a la pantalla la última causa de caída y la potencia antes de caer, con una frase en lenguaje de cliente: «el equipo avisó que se quedó sin energía a las 6:10». Los agentes empezaron a preguntar por el enchufe antes de agendar, y las visitas inútiles por energía casi desaparecieron. La lección: la OLT ya sabía la causa; solo faltaba mostrársela a quien atiende.

> **En la práctica.** Tres preguntas resumen el capítulo y caben en la primera pantalla de cualquier agente: **¿la ONT está en línea?**, **¿con cuánta luz?**, y **si cayó, ¿avisó que se quedaba sin energía?** Con la potencia en rango, la fibra está descartada. Con un último aliento, la fibra probablemente también. Con un LOS sin último aliento, el problema es de luz, y el siguiente paso es mirar a las vecinas antes de mandar a nadie.

Volviendo a Carmen: Jorge, el técnico, cambió el latiguillo aplastado, la luz LOS se apagó, la PON parpadeó un minuto y quedó fija. En la pantalla de Lucía, la potencia volvió a −21,4 dBm, el mismo número de antes del sillón: la prueba de que el daño estaba en ese cable y en ningún otro lado. Si hubiera vuelto a −24, habría quedado otro problema escondido, y la historia de potencia lo habría delatado en pocos días.

La idea con la que cierra este capítulo es la que ordena todo el diagnóstico desde la casa: **si la potencia está en rango, el problema no es la fibra; si no lo está, ningún reinicio lo arregla.**

### Pruébate

- **¿Qué dos potencias mide la ONT y cuál de ellas dice si la fibra está bien?**
  Respuesta: La potencia recibida (Rx), la luz de bajada de 1490 nm que llega de la OLT, y la potencia enviada (Tx), la que emite su propio láser en 1310 nm. La que dice si la fibra está bien es la recibida; la enviada habla del láser de la ONT.
- **¿Cuál es la ventana de una ONT GPON de clase B+ y qué pasa fuera de ella?**
  Respuesta: De −8 a −27 dBm. Por debajo de −27 los errores crecen rápido, el servicio se corta a ratos y al final la ONT pierde la señal; por encima de −8 el receptor se satura y también aparecen errores.
- **Una ONT recibe −25,5 dBm y el cliente no se queja. ¿Hay algo que hacer?**
  Respuesta: Conviene revisar su historia: está en el margen corto, con solo 1,5 dB hasta el borde. Si antes estaba en −21, algo se degrada (un conector o una curva) y vale la pena programar una revisión antes de que el cliente llame.
- **¿Por qué la ONT apaga su láser cuando pierde la bajada?**
  Respuesta: Porque sin la bajada no sabe cuándo es su turno de hablar, y hablar fuera de turno taparía a las ONT vecinas que comparten la fibra.
- **La ONT de una casa cayó con un último aliento a las 6:10. ¿Conviene mandar un técnico de fibra?**
  Respuesta: No: el último aliento indica que la ONT se quedó sin energía. Primero se pregunta por el enchufe, la regleta y la fuente; si cayeron muchas casas a la vez, es un corte eléctrico en la zona.
- **Una ONT tiene la luz PON parpadeando y la LOS apagada. ¿Dónde está el problema?**
  Respuesta: No en la fibra: llega luz y la ONT la entiende, pero no termina de activarse. Suele ser la autorización en la OLT, por ejemplo un número de serie o una LOID que no coinciden.
- **¿Por qué una curva en el cable afecta más a la bajada que a la subida?**
  Respuesta: Porque las curvas pierden más luz en las longitudes de onda largas: la bajada viaja en 1490 nm y la subida en 1310 nm.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un decibel y por qué se usa una escala logarítmica para la luz, el sonido y las señales de radio?
   Pista: busca «decibel escala logarítmica historia Bell».
2. ¿Cómo funciona por dentro un fotodiodo de avalancha (APD) y por qué es más sensible que uno PIN?
   Pista: busca «APD vs PIN photodiode sensitivity».
3. ¿Qué código de corrección de errores usa la FEC de GPON y cuántos errores por bloque puede reparar?
   Pista: busca «GPON FEC Reed-Solomon RS(255,239)».
4. ¿Qué norma define el diagnóstico digital (DDM) de los módulos ópticos enchufables y qué precisión exige en la potencia recibida?
   Pista: busca «SFF-8472 digital diagnostic monitoring accuracy».
5. ¿Qué es la pérdida por macrocurvatura y qué fibras «insensibles a la curvatura» (G.657) existen para las acometidas?
   Pista: busca «ITU-T G.657 bend insensitive fiber».

### Para saber más

- [Recomendación UIT-T G.984.2: la capa física de GPON, con las clases ópticas (inglés)](https://www.itu.int/rec/T-REC-G.984.2) · norma
- [Recomendación UIT-T G.984.3: convergencia de transmisión de GPON, con los estados de la ONU y el mensaje de último aliento (inglés)](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Medir la potencia: medidor, inspección y limpieza, en el curso GPON](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) · lectura
- [Vigilar la OLT: alarmas, potencias y estadísticas del puerto, en el curso OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura

---

# Diagnosticar desde la casa: el guion de la llamada

*La mayoría de las fallas que el cliente reporta se resuelven sin que nadie vaya a su casa, si se pregunta en el orden correcto. Este capítulo arma el guion de la llamada desde la ONT: de la energía a la luz, de la luz a la sesión, de la sesión a la red de la casa y al Wi-Fi, y cuándo, por fin, mandar al técnico.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html.

Es lunes, y Lucía, la agente de atención de Fibra Ejemplo que en el capítulo 2 resolvió la luz roja de Carmen, tiene una cola de cinco llamadas que empiezan casi igual. «No tengo Internet.» «El Internet anda pésimo.» «Se me corta.» «El módem está muerto.» «Desde ayer no me anda nada.» Cinco frases parecidas que esconden cinco causas distintas: un cable de la calle arrancado por un camión, una factura vencida, un Wi-Fi que no llega al cuarto del fondo, un enchufe apagado y un conector que se ensucia de a poco.

Lucía podría mandar un técnico a las cinco casas. Sería lo más rápido para ella y lo más caro para todos: cinco visitas, cinco clientes esperando un día entero, y al menos tres técnicos que llegarían a una casa donde no hay nada que reparar en la fibra. O podría pedirle a todos que reinicien el equipo, que es lo que el cliente ya hizo antes de llamar.

Hay un camino mejor: **preguntar en orden**. Este capítulo arma ese orden desde la ONT: qué se revisa primero, qué se le pide al cliente, qué se mira en los sistemas sin molestarlo y cuándo, por fin, vale la pena una visita. El proceso completo de atención, con todos los sistemas del operador, está en el capítulo 42 de «Cómo funciona un telco»; aquí se ve desde la cajita de la pared.

## El orden: energía, luz, sesión, red de la casa y Wi-Fi

> **Imagínalo así.** Piensa en la ducha que no da agua. El plomero con oficio no desarma la ducha primero: pregunta si hay agua en la cocina, después si la llave de paso de la casa está abierta, después si el calentador funciona, y recién al final mira la regadera. Cada pregunta descarta media casa. Empezar por la regadera puede ser lo más vistoso, pero si el problema era la llave de paso, todo ese trabajo fue en vano.

La falla de una conexión de fibra se busca igual, siguiendo el camino del servicio desde la calle hacia adentro. Cada tramo depende del anterior: si un tramo falla, todos los que vienen después fallan con él, y revisarlos es perder tiempo.

1. **Energía.** ¿La ONT está encendida? Sin energía no hay nada más que revisar.
2. **Luz.** ¿Le llega la luz de la OLT, en rango y sin alarmas? Es el capítulo 10.
3. **Sesión.** ¿La ONT abrió su conexión a Internet con el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo del operador que reconoce al cliente y le da su dirección? ¿La cuenta está al día?
4. **Red de la casa.** ¿Los equipos de la casa reciben dirección de la ONT y navegan por cable?
5. **Wi-Fi.** ¿La señal inalámbrica llega bien a donde está el cliente, con la banda y la velocidad que su equipo puede usar?

*Diagrama: **El guion de la llamada.** Cinco preguntas en fila, de arriba abajo, cada una con su color de capa: energía y luz en naranja (capa física), sesión en azul (capa de red), red de la casa en verde azulado y Wi-Fi en rosa. Cada pregunta tiene dos salidas: si la respuesta es «sí», la flecha baja a la siguiente pregunta; si es «no», sale hacia la derecha a una acción concreta: revisar el enchufe y la fuente, mirar la fibra o mandar al técnico, derivar a cobranza o reiniciar la sesión, revisar la configuración o el cable, o ubicar mejor la ONT y cambiar de banda. A la izquierda, quién responde cada pregunta: el cliente con las luces, la OLT, el BNG, la ONT y el ACS. Debajo, el tiempo típico de cada paso: los primeros tres se responden en menos de un minuto desde los sistemas.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-1))

¿Por qué ese orden y no otro? Por tres razones que se refuerzan.

**Va de lo que más cosas tumba a lo que menos.** Un corte de energía o de luz deja a la casa sin nada; un problema de Wi-Fi deja sin servicio a un cuarto. Si la luz falla, el Wi-Fi puede tener todas las rayitas y no servir de nada.

**Va de lo que no se arregla por teléfono a lo que sí.** Una fibra cortada necesita un técnico; un Wi-Fi mal ubicado, una buena explicación. Saber pronto que hace falta un técnico ahorra veinte minutos de pruebas inútiles con el cliente.

**Las primeras preguntas se responden sin el cliente.** La energía, la luz y la sesión se ven en los sistemas del operador en segundos: la OLT sabe si la ONT está en línea, con qué potencia y por qué cayó la última vez; el BNG sabe si hay sesión. Las últimas, en cambio, necesitan al cliente frente a sus equipos. Por eso un buen guion empieza mirando la pantalla, no pidiendo cosas.

Hay un error frecuente que este orden evita: **empezar por el reinicio**. Reiniciar es lo que todos hacen, y a veces funciona, pero borra pistas. Una ONT que se reinicia pierde su registro de errores reciente, vuelve a activarse y, si la falla era intermitente, puede quedar bien justo durante la llamada y volver a fallar a la noche. Mirar primero y reiniciar después, si hace falta, cuesta un minuto más y ahorra una segunda llamada.

| Paso | Qué se pregunta | Quién lo sabe | Si falla, ¿se resuelve sin visita? |
|---|---|---|---|
| Energía | ¿Está encendida? | La OLT (último aliento) y el cliente | Casi siempre: enchufe, regleta o fuente de repuesto |
| Luz | ¿Llega en rango? | La OLT y la ONT | Rara vez: salvo un latiguillo pisado, hace falta un técnico |
| Sesión | ¿Hay conexión con el BNG? | El BNG y la cuenta del cliente | Casi siempre: pago, clave de la sesión o reinicio |
| Red de la casa | ¿Navega por cable? | La ONT y el cliente | Casi siempre: configuración, cable o equipo del cliente |
| Wi-Fi | ¿Llega bien la señal? | El ACS y el cliente | Casi siempre: ubicación, banda, canal o un punto de acceso más |

## Qué pedirle al cliente: las luces, un reinicio bien hecho y una prueba por cable

Cuando los sistemas no alcanzan, hay que pedirle algo al cliente. El cliente no es técnico, está molesto y casi siempre ya hizo algo por su cuenta. Lo que se le pide tiene que ser poco, claro y en el orden correcto. Son tres cosas.

### Las luces, dichas en su idioma

La pregunta «¿cómo está la luz PON?» no sirve: el cliente no sabe cuál es, y muchas ONT ni siquiera la rotulan igual. Funciona mejor pedirle que describa lo que ve, luz por luz, con lo que dice al lado: «¿qué luces están prendidas y de qué color?, ¿alguna parpadea?, ¿hay alguna roja?». El agente traduce. El capítulo 2 tiene la tabla de las luces y su significado; para el guion basta con tres lecturas:

- **Ninguna luz**: no hay energía. Se revisan el enchufe, la regleta y la fuente, en ese orden. Si la ONT se enchufa en otro tomacorriente que sí funciona y sigue apagada, la fuente o la ONT están dañadas.
- **Una luz roja (LOS)**: no llega la luz de la fibra. Se pregunta si se movió algo, se le pide al cliente que mire el cable delgado de la pared a la ONT, sin desconectarlo, y si no se ve nada raro, es una visita (capítulo 10).
- **Las luces de la fibra bien, pero la de Internet apagada**: el problema está en la sesión. Se mira la cuenta y el BNG antes de pedir nada más.

### Un reinicio bien hecho

Si después de mirar la pantalla el reinicio tiene sentido (por ejemplo, la ONT está en línea pero no abre la sesión, o la página de la ONT no responde), hay que pedirlo bien, porque **hay un reinicio que arregla y otro que rompe**.

El que arregla es **desenchufar la ONT de la corriente**, esperar unos treinta segundos para que se descarguen sus condensadores y vuelva a arrancar desde cero, y enchufarla otra vez. Después hay que esperar, y aquí es donde más se falla: la ONT necesita **dos o tres minutos** para arrancar su programa interno, escuchar la luz, activarse con la OLT, recibir su configuración, abrir la sesión con el BNG y encender el Wi-Fi. Si el cliente prueba el celular a los cuarenta segundos, va a decir que «sigue igual».

El que rompe es **el botón de atrás**. Casi todas las ONT tienen un orificio rotulado *Reset* que, apretado con un clip durante varios segundos, devuelve el equipo a **valores de fábrica** (*factory defaults*): borra el nombre y la clave del Wi-Fi, y en algunos equipos también la identidad con que la ONT se presenta ante la OLT o la clave de su sesión. El cliente cree que «reinició más fuerte» y lo que hizo fue dejar el equipo como salió de la caja. El capítulo 12 explica cuándo conviene volver a fábrica; en una llamada de soporte, casi nunca.

Y hay un tercer reinicio que no hay que pedir nunca: **desconectar la fibra**. No acelera nada, ensucia el conector y es la forma más rápida de convertir una falla de sesión en una falla de luz.

*Diagrama: **Qué pasa durante un reinicio bien hecho.** Cinco participantes: el cliente, la ONT, la OLT, el BNG y el ACS; el tiempo corre hacia abajo con una escala en segundos a la izquierda. En 0 s el cliente desenchufa la ONT y espera unos 30. Al enchufarla, la ONT arranca su programa interno (unos 30 a 60 s más), escucha la luz y se activa con la OLT, que le manda su configuración por OMCI (verde). Luego abre la sesión con el BNG (azul) y, con la sesión abierta, llama al ACS con el evento de arranque (rosa) y enciende el Wi-Fi. A la derecha, una barra con el reloj acumulado: el servicio vuelve recién a los dos o tres minutos. Abajo, en gris, los dos reinicios que no hay que pedir: el botón Reset, que vuelve a fábrica, y desconectar la fibra.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-2))

### Una prueba por cable

Cuando la luz y la sesión están bien y el cliente igual dice que «anda lento», la pregunta que separa todo es: **¿y por cable?** Si una computadora conectada con un cable de red a la ONT navega a la velocidad del plan, el servicio del operador está entregando lo que vende, y el problema está en el aire de la casa: el Wi-Fi, la distancia, las paredes, el celular viejo. El capítulo 8 explica por qué un plan de 500 Mbps casi nunca llega entero por Wi-Fi.

La prueba por cable tiene sus trampas, y conviene conocerlas antes de sacar conclusiones:

- **El puerto y el cable importan.** Un cable viejo o un puerto que negocia a 100 Mbps, en vez de a 1 Gbps, limita la prueba a menos de 100 Mbps aunque todo lo demás esté perfecto.
- **La computadora importa.** Una laptop con un adaptador lento o con muchos programas descargando cosas en segundo plano mide menos.
- **El sitio de la prueba importa.** Una medición contra un servidor lejano o saturado da menos que la capacidad real.

Por eso la prueba que más vale es la que hace **la propia ONT**: muchas ONT pueden medir la velocidad hacia un servidor del operador por orden del ACS, sin pasar por el Wi-Fi ni por la computadora del cliente. Ese diagnóstico remoto es tema del capítulo [Diagnósticos remotos](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html) del curso «Gestión remota de equipos».

### Práctica (en la terminal): ¿A qué velocidad está conectada tu computadora?

Antes de culpar al plan, mira a qué velocidad negocia tu computadora con la ONT o el router, por cable y por Wi-Fi. Solo se lee: no cambia nada.

```
# Windows (PowerShell)
Get-NetAdapter | Format-Table Name, Status, LinkSpeed
netsh wlan show interfaces

# macOS
networksetup -listallhardwareports
ifconfig en0 | grep media

# Linux
ip -br link
nmcli device wifi list
```

1. En Windows, la primera línea muestra cada adaptador con su velocidad de enlace (`LinkSpeed`): un adaptador cableado conectado debería decir `1 Gbps`. La segunda, si estás por Wi-Fi, muestra la banda, el canal, la señal en porcentaje y la velocidad de recepción y transmisión.
2. En macOS, busca cuál es tu puerto de red (`en0`, `en1`…) con la primera línea y mira su velocidad en la línea `media`; para el Wi-Fi, mantén apretada la tecla Opción y haz clic en el ícono de Wi-Fi: verás la velocidad de transmisión (*Tx Rate*).
3. En Linux, `ip -br link` lista las interfaces y si están arriba; `nmcli` muestra las redes Wi-Fi con su señal y su velocidad (la que tiene un asterisco es la tuya).
4. Si puedes, conecta un cable de red y compara.

**Qué observar:** la velocidad de enlace es un techo: si tu cable negocia a `100 Mbps`, ninguna prueba va a pasar de unos 94 Mbps aunque tengas un plan de 500; es la prueba por cable con trampa de este capítulo. Por Wi-Fi, la velocidad que negocia tu equipo cambia con la distancia y las paredes, y la que obtienes de verdad suele ser bastante menor que la que dice el enlace. Si tu computadora no tiene puerto de red, eso también explica por qué la prueba por cable a veces no se puede hacer en la llamada.

## La página de la ONT y la app del operador: lo que muestran

El cliente tiene dos ventanas para mirar su ONT por su cuenta. Las dos sirven en la llamada, siempre que se usen para **mirar** y no para tocar.

### La página de la ONT

Casi todas las ONT con router tienen una **interfaz web** (*web interface*), una página que se abre en el navegador escribiendo la dirección de la **puerta de enlace** (*default gateway*) de la casa, por lo general algo como `192.168.1.1`. Pide un usuario y una clave que vienen en la etiqueta del equipo o que el operador administra. Los nombres cambian con cada fabricante, pero casi todas muestran las mismas secciones:

- **Estado PON u óptico**: si la ONT está activada (muchas dicen «O5» o «en operación», el estado final de la activación del capítulo 4), la potencia recibida y la enviada, y a veces la temperatura del módulo.
- **Estado de Internet o WAN** (*Wide Area Network*, red de área amplia, el lado del operador): si la sesión está conectada, qué dirección recibió y desde cuándo.
- **Red local o LAN** (*Local Area Network*, red de área local, el lado de la casa): qué equipos están conectados, por cable o por Wi-Fi, y qué dirección les dio.
- **Wi-Fi**: el nombre de la red, la banda, el canal y la cantidad de equipos conectados.

En la llamada, la página sirve para confirmar lo que el agente ya ve desde los sistemas y para lo que los sistemas no ven: qué dispositivos de la casa están conectados y con qué señal. Lo que no conviene es guiar al cliente a cambiar cosas desde ahí: un canal mal elegido o una opción de seguridad desactivada por error se convierten en la próxima llamada. Si hay que cambiar algo del Wi-Fi, lo hace el operador desde el ACS.

Una regla de seguridad que atención debe tener grabada: **el agente nunca pide la clave de administración de la ONT ni la del Wi-Fi.** Si la necesita, ya la tiene en sus sistemas; si no la tiene, no debería tenerla. Muchos fraudes empiezan con una llamada que dice ser «del soporte del operador» y pide justamente esa clave.

### La app del operador

Muchos operadores dan a sus clientes una aplicación para el celular que muestra el estado del servicio y permite algunas acciones guiadas: ver si la ONT está en línea, reiniciarla a distancia, cambiar el nombre o la clave del Wi-Fi, ver qué equipos están conectados y medir la velocidad desde la propia ONT. Por debajo, casi todo lo que hace la app pasa por el ACS: la app le pide al sistema del operador, y el sistema le da la orden a la ONT. El capítulo 41 de «Cómo funciona un telco», [Autogestión del Wi-Fi y actualizaciones de firmware](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html), cuenta ese flujo.

Para el guion, la app tiene una ventaja enorme: **el cliente puede resolver solo** lo más común, y cuando llama, el agente puede guiarlo por pantallas que ya conoce. Y tiene un límite: si la ONT no tiene luz o no tiene sesión, la app no llega a ella, y lo único que puede mostrar es «tu equipo no está conectado».

### Práctica (en el navegador): Mira, sin tocar, la página de tu ONT o tu router

Vas a abrir la página de estado del equipo que te da Internet. **Solo vas a mirar**: no cambies ninguna opción ni guardes nada. Si la página pide una clave que no conoces, no intentes adivinarla: la práctica termina ahí.

1. Busca la dirección de tu puerta de enlace (en Windows, `ipconfig` en la terminal; en macOS y Linux, el primer salto de `traceroute`, como en el capítulo 1) y escríbela en la barra del navegador, por ejemplo `http://192.168.1.1`.
2. Si la clave de administración está en la etiqueta del equipo y el equipo es tuyo, entra. Si el operador administra el equipo, puede que solo veas una página de estado sin clave.
3. Busca una sección llamada *Status*, *Estado*, *PON*, *Optical* o *WAN*. Anota la potencia recibida si aparece, el estado de la conexión a Internet y desde cuándo está conectada.
4. Busca la lista de equipos conectados y cuenta cuántos están por cable y cuántos por Wi-Fi.
5. Cierra sesión con el botón *Logout* o *Salir*.

**Qué observar:** si tu equipo es una ONT router, verás la parte óptica (potencia y estado) junto a la de Internet: compara la potencia con la ventana de −8 a −27 dBm del capítulo 10. Si tu equipo es un router conectado a una ONT aparte, o tu servicio no es de fibra, no habrá sección óptica: es la frontera entre equipos del capítulo 1. La hora de conexión de la WAN te dice cuándo se abrió la sesión por última vez; si coincide con un corte que notaste, ahí quedó registrado. Cada fabricante dibuja su página distinto: lo importante es reconocer las mismas cuatro secciones.

## Lo que se ve desde los sistemas del operador sin molestar al cliente

La mejor llamada es la que empieza con el agente sabiendo ya casi todo. Para eso, la pantalla de atención junta lo que saben tres sistemas que el cliente nunca ve:

- **El gestor de la OLT** sabe si la ONT está en línea, con qué potencia recibe y emite, cuántas veces se cayó en los últimos días y con qué causa (último aliento, LOS u otra), y cómo están las vecinas de la misma caja. Es lo que vigila el curso [OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html).
- **El BNG y su servidor de autenticación** saben si hay sesión abierta, desde cuándo, con qué dirección y con qué plan, y si la cuenta está suspendida o limitada a un portal de pago. Es tema del curso [BNG](https://aaramirez.github.io/bng/temario.html).
- **El ACS** sabe cuándo llamó la ONT por última vez, con qué firmware, qué equipos tiene conectados al Wi-Fi y con qué señal, y puede pedirle a la ONT pruebas a distancia: un ping, una prueba de velocidad, un escaneo de los canales de Wi-Fi vecinos. Es el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

Y hay un cuarto sistema que se mira antes que todos: **las fallas abiertas**. Si el NOC ya sabe que se cortó la fibra de la troncal de Las Acacias, el agente no tiene que diagnosticar nada: asocia la llamada a la falla general, le dice al cliente lo que se sabe y cuelga en un minuto.

*Diagrama: **Quién ve qué.** Tres franjas. A la izquierda, la casa: el cliente ve las luces de la ONT, su página de estado y la app. En el medio, la red del operador: la OLT (en línea, potencias, causa de la última caída, vecinas), el BNG (sesión, dirección, plan, suspensión) y el ACS (última llamada, firmware, Wi-Fi, pruebas a distancia). A la derecha, los sistemas del negocio: la cuenta y la facturación, las fallas abiertas del NOC y la pantalla del agente, que junta todo en un resumen. Las flechas muestran de dónde saca cada dato la pantalla del agente. Las líneas punteadas son lo que solo el cliente puede contar: lo que pasó en la casa (un mueble movido, un corte de luz, una visita del electricista).* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-3))

En los operadores más ordenados, una sola consulta lanza las preguntas a todos esos sistemas a la vez y devuelve un resumen con la causa probable. El capítulo 42 de «Cómo funciona un telco» llama **orquestador** a ese programa. Pero aunque la pantalla no lo haga sola, el orden es el mismo: primero la falla general, después la OLT, después el BNG, después el ACS, y recién entonces el cliente.

Con eso a la mano, prueba atender la cola de Lucía. Elige qué preguntar y en qué orden: cada pregunta cuesta minutos de llamada, y cada visita innecesaria, mucho más.

> **Laboratorio interactivo: Árbol de diagnóstico**
>
> Atiende a cinco clientes de Las Acacias. En cada llamada, elige qué mirar o qué pedir, en el orden que quieras: las fallas abiertas, la OLT, la sesión, las luces, un reinicio, una prueba por cable o el Wi-Fi desde el ACS. Cada paso suma minutos y muestra lo que encontraste. Cuando creas saber qué pasa, elige la acción. Al final verás cuántos resolviste sin visita, cuántas visitas fueron necesarias y cuánto duró cada llamada.
>
> Se usa en la página: https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-lab-1

## Cuándo mandar al técnico y qué decirle

Una visita técnica es cara: el traslado, el tiempo del técnico, la espera del cliente, que tiene que estar en casa, y una ventana de horario que muchas veces es de medio día. Una visita **improductiva**, la que llega y no encuentra nada que reparar en la red, es la más cara de todas, porque además deja al cliente sin solución y genera otra llamada.

La regla es simple de decir: **se manda un técnico cuando la falla está en algo físico que el cliente no puede tocar.** En la práctica, son estos casos:

- **LOS que no se resuelve** después de revisar el latiguillo visible, con las vecinas bien: el daño está en la acometida, la roseta o la caja.
- **Potencia fuera de rango o degradándose**, aunque el cliente todavía navegue: un conector sucio o una curva que solo se arregla en sitio.
- **Caídas repetidas con LOS** en la historia de la OLT, aunque en este momento todo se vea bien.
- **ONT dañada**: no enciende con una fuente que funciona, o se cuelga una y otra vez con la luz en rango. Aquí a veces no hace falta un técnico, sino un cambio de equipo que el cliente puede retirar en una tienda; el capítulo 12 cuenta cómo se reemplaza.
- **Cableado de la casa**: el cliente necesita un punto de red en otro cuarto o un punto de acceso Wi-Fi adicional, si el operador lo ofrece.

Y estos casos, en cambio, no justifican una visita: un último aliento por un enchufe apagado, una cuenta suspendida, una sesión que no abre por una clave mal cargada, un Wi-Fi que no llega al fondo de la casa con todo lo demás en orden, o una falla masiva ya abierta.

> **Laboratorio interactivo: Reinicio o visita**
>
> Hay ocho llamadas con las luces de la ONT y la potencia que muestra la OLT. Para cada una, decide: pedir un reinicio, resolver por teléfono, mandar un técnico, derivar a cobranza o asociar a una falla abierta. Mueve el costo de una visita y el de una llamada repetida, y mira cuánto cuestan tus decisiones frente a las mejores posibles.
>
> Los costos son unidades de ejemplo, no precios reales. Una decisión equivocada cuesta lo que se hizo, más una llamada repetida, más lo que había que hacer.
>
> Se usa en la página: https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-lab-2

### Qué decirle al técnico

Cuando la visita es necesaria, la mitad del trabajo del técnico se puede hacer desde el teléfono: **decirle qué se encontró y qué ya se descartó**. Una orden que dice solo «cliente sin servicio» obliga al técnico a repetir el diagnóstico en la casa. Una buena orden lleva:

- **El síntoma en palabras del cliente** y desde cuándo: «se corta todas las tardes desde hace una semana».
- **Las luces** que describió el cliente.
- **La potencia actual y la de referencia**: «recibe −26,4 dBm; la medición de instalación fue −21,1».
- **Las vecinas**: «las otras siete casas de su media manzana están en −21».
- **Lo que ya se probó**: reinicio, prueba por cable, latiguillo revisado.
- **La sospecha**: «probable conector o curva entre la caja y la ONT».
- **Lo práctico**: horario, acceso, si hay perro, si la ONT está detrás de un mueble.

*Diagrama: **Una orden que ahorra la mitad de la visita.** A la izquierda, una orden pobre: «cliente sin servicio, revisar». A la derecha, la misma orden bien hecha, como una ficha con siete campos: síntoma y desde cuándo, luces, potencia actual y de referencia, estado de las vecinas, pruebas hechas, sospecha y datos prácticos. Debajo de cada campo, qué sistema lo llena solo (la OLT, el ACS, la cuenta) y cuál escribe el agente. Abajo, lo que lleva el técnico según la sospecha: con «conector o curva», el medidor PON, el microscopio y latiguillos de repuesto; con «ONT dañada», una ONT y una fuente nuevas.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-4))

Con esa ficha, el técnico sale con lo que necesita: si la sospecha es un conector, lleva el medidor PON, el microscopio y latiguillos, como en el capítulo [Medir la potencia](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) del curso GPON; si es la ONT, lleva una de repuesto. Y cuando cierra la orden, su lectura de potencia vuelve a la ficha de la casa y se convierte en la referencia de la próxima llamada.

> **Un caso real.** Un operador FTTH de la región medía a sus agentes por la duración de las llamadas. El resultado era previsible: llamadas cortas que terminaban en «le mandamos un técnico». Casi la mitad de las visitas de soporte encontraban la luz en rango y la sesión abierta; el técnico revisaba el Wi-Fi, explicaba dónde poner el equipo y se iba. El operador cambió dos cosas: agregó a la pantalla de atención la potencia, la causa de la última caída y el estado de la sesión, y empezó a medir a los agentes también por las visitas improductivas y las llamadas repetidas. Las llamadas se alargaron un par de minutos y las visitas bajaron mucho. La lección: el costo de una llamada no está en sus minutos, sino en lo que pasa después.

## El proceso completo de «no tengo Internet»

Este capítulo miró la falla desde la ONT: lo que muestra, lo que se le puede pedir al cliente y cuándo hace falta alguien en la casa. El proceso completo de atención, con el árbol de decisión de todos los sistemas, el orquestador que consulta a la vez la OLT, el BNG y el ACS, y lo que pasa con el caso después de la llamada, está en el capítulo 42 de «Cómo funciona un telco», [«No tengo Internet»: el diagnóstico por capas](https://aaramirez.github.io/telco/42-no-tengo-internet.html). Cómo se organiza un centro de atención para responder miles de esas llamadas es tema del curso [Call center](https://aaramirez.github.io/call-center/temario.html).

> **En la práctica.** Un guion que funciona cabe en una tarjeta: **mirar la falla general, mirar la OLT, mirar la sesión; recién entonces preguntar por las luces, pedir un reinicio bien hecho y una prueba por cable; y solo después hablar del Wi-Fi.** El agente que sigue ese orden resuelve por teléfono la mayoría de las llamadas, manda menos técnicos y, cuando los manda, les dice qué buscar.

Lucía terminó la cola antes del almuerzo. La manzana de Mateo ya estaba en una falla abierta, porque un camión había arrancado la fibra de la calle: lo asoció a la falla y le dio la hora estimada; Pedro tenía la factura vencida y pagó en la app mientras hablaban; a Sofía le explicó que su celular estaba conectado a la banda de 2,4 GHz en el cuarto del fondo y que por cable tenía los 500 Mbps completos; don Raúl encontró la regleta apagada detrás del escritorio; y a Ana, cuya ONT llevaba dos semanas bajando de potencia, le agendó una visita con una orden que decía exactamente qué buscar. Cinco llamadas, una visita.

La idea con la que cierra este capítulo es la que ordena cualquier llamada de soporte: **revisar de la fibra hacia el Wi-Fi, en orden, y no mandar un técnico a lo que se resuelve con una pregunta.**

### Pruébate

- **¿En qué orden se revisa una falla y por qué?**
  Respuesta: Energía, luz, sesión, red de la casa y Wi-Fi. Porque cada tramo depende del anterior: si falla uno, todos los de después fallan con él, y porque los primeros se responden en segundos desde los sistemas, sin molestar al cliente.
- **¿Por qué no conviene empezar la llamada pidiendo un reinicio?**
  Respuesta: Porque el reinicio borra pistas (el registro de errores y el estado de la falla) y, si la falla es intermitente, puede quedar bien durante la llamada y volver después. Primero se mira; después, si hace falta, se reinicia.
- **¿Cuál es la diferencia entre desenchufar la ONT y apretar el botón Reset?**
  Respuesta: Desenchufarla, esperar unos 30 segundos y volver a enchufarla la reinicia conservando su configuración. Apretar el botón Reset varios segundos la devuelve a valores de fábrica: borra el Wi-Fi y, en algunos equipos, la identidad con que se presenta ante la OLT o la clave de su sesión.
- **Un cliente dice que su plan de 500 Mbps anda lento. La OLT muestra −21 dBm y la sesión está abierta. ¿Qué prueba separa el problema?**
  Respuesta: Una prueba por cable, o mejor una prueba de velocidad desde la propia ONT. Si por cable llega la velocidad del plan, el problema está en el Wi-Fi o en el equipo del cliente.
- **¿Qué tres sistemas del operador responden las primeras preguntas del guion sin molestar al cliente?**
  Respuesta: El gestor de la OLT (en línea, potencia, causa de la caída), el BNG con su servidor de autenticación (sesión, suspensión) y el ACS (última llamada, Wi-Fi, pruebas a distancia). Y antes que todos, las fallas abiertas del NOC.
- **¿Qué tiene que llevar una buena orden de visita?**
  Respuesta: El síntoma y desde cuándo, las luces, la potencia actual y la de referencia, el estado de las vecinas, lo que ya se probó, la sospecha y los datos prácticos de acceso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **FCR** (*First Contact Resolution*, resolución en el primer contacto) y cómo se mide en un centro de atención?
   Pista: busca «first contact resolution métrica call center».
2. ¿Por qué un cable de red de categoría 5 negocia a 100 Mbps y uno de categoría 5e o 6 a 1 Gbps?
   Pista: busca «Cat5 vs Cat5e pares 1000BASE-T».
3. ¿Qué es una dirección `169.254.x.x` y por qué la recibe una computadora que no consiguió dirección del router?
   Pista: busca «APIPA link-local [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927)».
4. ¿Por qué distintos sitios de prueba de velocidad dan resultados distintos con la misma conexión?
   Pista: busca «speed test methodology server distance TCP».
5. ¿Cómo funcionan los fraudes de «soporte técnico» por teléfono y qué recomiendan los reguladores para evitarlos?
   Pista: busca «tech support scam vishing recomendaciones».

### Para saber más

- [«No tengo Internet»: el diagnóstico por capas, capítulo 42 de Cómo funciona un telco](https://aaramirez.github.io/telco/42-no-tengo-internet.html) · lectura
- [Diagnósticos remotos: el ACS en la llamada de soporte, en el curso Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html) · lectura
- [Fallas de planta: leer el patrón y mandar al técnico correcto, en el curso GPON](https://aaramirez.github.io/gpon/13-fallas-de-planta.html) · lectura
- [TR-143: pruebas de rendimiento desde el equipo del cliente (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-143-1-1-0.pdf) · norma
- [Prueba de velocidad de Cloudflare, con latencia y variación](https://speed.cloudflare.com/) · herramienta

---

# La vida de una ONT: instalación, reemplazo, recuperación y reúso

*Una ONT no es un regalo que se deja en la casa: es un activo del operador que entra al almacén, sale en la camioneta de un técnico, vive años en una pared, a veces se daña o se va con un cliente, y casi siempre puede volver a servir. Este capítulo la sigue de punta a punta, por su número de serie.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html.

El viernes en que Jorge instaló la ONT de Carmen, en el capítulo 1, la caja blanca no salió de la nada. Había llegado tres semanas antes al almacén de Fibra Ejemplo en un pallet de 480 equipos de la marca A. Alguien escaneó su número de serie al recibirla; un lote de muestra se probó en el banco de pruebas; el viernes, el almacén se la asignó a Jorge, que la cargó en su camioneta con otras once. Cuando Jorge la instaló, escaneó otra vez el número de serie, y desde ese momento el sistema sabe que la ONT `EJMP0002D214` vive en la casa 214 de Las Acacias.

Esa caja va a pasar años en la pared de Carmen. Puede que se queme su fuente en una tormenta, que cambie de firmware muchas veces, que se dañe y haya que reemplazarla, o que Carmen se mude y la devuelva. Y si vuelve, puede limpiarse, probarse y salir hacia otra casa. En cada uno de esos momentos actúa un sistema distinto y un área distinta del operador, y todos se ponen de acuerdo por un solo dato: **el número de serie**.

Este capítulo recorre esa vida: el almacén y el inventario, la instalación bien hecha, el reemplazo de una ONT dañada, el botón de fábrica, la baja y el reacondicionamiento. Lo que pasa con la configuración del equipo en cada evento visto desde la gestión remota está en el capítulo [Del alta a la baja](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html) del curso «Gestión remota de equipos»; aquí se mira el equipo físico, el activo.

## Del almacén a la casa: inventario y número de serie

> **Imagínalo así.** Piensa en los autos de una empresa de alquiler. Cada uno tiene una placa, y la empresa sabe en todo momento dónde está cada placa: en el estacionamiento, alquilado a tal cliente, en el taller o vendido como chatarra. Si un auto vuelve con un golpe, la placa dice quién lo tenía. Si se pierde, la placa dice cuánto valía. El auto cambia de manos muchas veces; la placa no.

La placa de una ONT es su número de serie, y la ONT tiene varios números que conviene no confundir. Todos están en la **etiqueta** (*label*) de la base del equipo, casi siempre con su código de barras o un código QR para escanearlos:

- **El número de serie GPON** (*GPON serial number*), el que la ONT usa para presentarse ante la OLT durante la activación (capítulo 4). La norma de GPON lo define con ocho bytes: los cuatro primeros son un **identificador de fabricante** (*vendor ID*) de cuatro letras, por ejemplo `HWTC` en los equipos de Huawei o `ZTEG` en los de ZTE, como ejemplos públicos del mercado; los otros cuatro los asigna el fabricante y se escriben como ocho caracteres hexadecimales. En el ejemplo de este curso, la marca A usa `EJMP`, inventado, y la ONT de Carmen es `EJMP0002D214`.
- **La dirección MAC** (*Media Access Control address*, dirección de control de acceso al medio), el identificador de la parte Ethernet del equipo. Sus primeros seis caracteres son el **OUI** (*Organizationally Unique Identifier*, identificador único de organización), el prefijo que el fabricante compró al registro mundial.
- **El número de serie del fabricante** (*manufacturer serial*), a veces distinto del GPON, que sirve para la garantía.
- **Los datos de fábrica**: el nombre y la clave del Wi-Fi que trae de origen, y el usuario y la clave de la página de administración.

*Diagrama: **La etiqueta de una ONT.** En el centro, la etiqueta de la base de una ONT de la marca A, con sus campos y sus códigos de barras. Cada campo tiene una flecha hacia quien lo usa: el número de serie GPON (`EJMP0002D214`, con el identificador de fabricante resaltado) va hacia la OLT, que lo usa para autorizar la ONT, y hacia el inventario; la MAC, con su OUI resaltado, hacia el ACS y la red de la casa; el número de serie del fabricante, hacia la garantía; el Wi-Fi y la clave de fábrica, hacia el cliente, con una advertencia: el operador suele cambiarlos al activar. Abajo, una nota: los números de la etiqueta y los que la ONT dice por la red deben coincidir; si no coinciden, el equipo no es el que dice ser.* ([ver el diagrama](https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-diagrama-1))

### Los estados del activo

El sistema que sigue esos números es el **inventario de equipos** (*equipment inventory*), que en muchos operadores vive dentro del sistema de soporte de operaciones, el **OSS** (*Operations Support System*), tema del curso [OSS](https://aaramirez.github.io/oss/temario.html). Para el inventario, cada ONT tiene un **estado** (*status*) que cambia con cada evento, y una ubicación: un almacén, la camioneta de un técnico, una casa, un taller.

| Estado | Dónde está | Quién lo cambia |
|---|---|---|
| Recibida | Almacén central | Almacén, al escanear el pallet |
| En prueba | Banco de pruebas | Ingeniería, que prueba una muestra del lote |
| Disponible | Almacén | Almacén, si el lote pasó |
| Asignada | Camioneta del técnico | Almacén, al entregarla |
| Instalada | Casa del cliente | El técnico, al escanearla en la orden |
| Por recuperar | Casa de un cliente dado de baja | El sistema de órdenes, con la baja |
| En taller | Taller de reacondicionamiento | Logística, al recibirla |
| Reacondicionada | Almacén | Taller, si pasó las pruebas |
| En garantía o descartada | Fabricante o reciclaje | Taller |

Que el inventario esté al día importa más de lo que parece. Si el técnico instala una ONT sin escanearla, el sistema cree que sigue en su camioneta y que la casa no tiene equipo; si escanea mal, la OLT espera un número de serie que no llega. El **número de serie que no coincide** es, de hecho, la falla de instalación más común, y el capítulo 5 cuenta por qué. Por eso muchos operadores **precargan** (*pre-provision*) los números de serie de cada lote en sus sistemas apenas llega el pallet: el gestor de la OLT y el ACS ya conocen la ONT antes de que salga del almacén, y la instalación se reduce a asociarla a una casa.

*Diagrama: **El ciclo de vida de una ONT.** Un círculo de ocho estaciones, en el sentido de las agujas del reloj: almacén (recibida, en prueba, disponible), camioneta del técnico (asignada), casa del cliente (instalada), por recuperar, taller (en taller), y de vuelta al almacén como reacondicionada. Dos salidas fuera del círculo: hacia el fabricante (garantía) y hacia el reciclaje (descartada). En cada estación, el área que actúa (almacén, campo, atención, logística, taller) y el sistema que registra el cambio (inventario, órdenes de trabajo, gestor de la OLT, ACS). En el centro, el número de serie, que es lo único que no cambia en toda la vuelta.* ([ver el diagrama](https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-diagrama-2))

Mira esa vida completa, evento por evento, en el laboratorio. Sigue a una ONT durante cinco años y fíjate cuántos sistemas y cuántas áreas la tocan sin que el cliente lo note.

> **Laboratorio interactivo: La vida de un equipo**
>
> Recorre los eventos de una ONT de la marca A durante cinco años: desde que llega al almacén hasta que termina en el reciclaje. En cada evento, mira qué sistemas se encienden (inventario, órdenes, gestor de la OLT, ACS, BNG, facturación), qué área actúa y en qué estado queda el equipo. Fíjate en cuáles eventos cambian el estado del equipo y en cuáles no.
>
> Los puntos con relleno azul son los eventos que cambian el estado del equipo en el inventario. La franja de color muestra cuándo la ONT está en la casa de un cliente.
>
> Se usa en la página: https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-lab-1

### Práctica (en la terminal): Encuentra la MAC de tu router y a quién pertenece

Vas a ver la dirección MAC del equipo que te da Internet y averiguar su fabricante por el OUI, el mismo dato que el inventario de un operador usa para reconocer un equipo. Solo se lee: no cambia nada.

```
# Windows
ipconfig
arp -a

# macOS
netstat -rn
arp -a

# Linux
ip route
ip neigh
```

1. Con `ipconfig`, `netstat -rn` o `ip route`, anota la dirección de tu puerta de enlace (por ejemplo `192.168.1.1`).
2. En la salida de `arp -a` o `ip neigh`, busca esa dirección y anota la dirección física que aparece al lado, algo como `a4-2b-b0-12-34-56`.
3. Copia los primeros seis caracteres (`a4-2b-b0`, el OUI) y búscalos en un buscador público de fabricantes, como el [de Wireshark](https://www.wireshark.org/tools/oui-lookup.html) o [MAC Lookup](https://maclookup.app/).
4. Compara el fabricante con la marca que dice la etiqueta de tu equipo.

**Qué observar:** el OUI suele devolver el nombre del fabricante del equipo, o el de su placa de red, que a veces es otro. Si el equipo es una ONT router, esa MAC es la de su lado de la casa; la OLT, en cambio, la conoce por su número de serie GPON, que no aparece en esta prueba. Algunos equipos usan MAC «aleatorias» o administradas localmente, y el buscador no encuentra el fabricante: es normal, sobre todo en celulares y en algunos puntos de acceso. Los dos números juntos, la serie y la MAC, son los que el inventario cruza para saber que un equipo es el que dice ser.

## Una instalación bien hecha: potencia medida, equipo bien ubicado y cliente explicado

La instalación es el momento más barato para evitar llamadas futuras. Una ONT bien instalada puede pasar años sin que el cliente llame; una mal instalada genera la primera llamada antes de un mes. Una instalación bien hecha cumple tres cosas, y la orden de trabajo no debería poder cerrarse sin ellas.

### La potencia, medida y guardada

Antes de irse, el técnico mide la luz en la roseta con su **medidor PON** (*PON power meter*), el instrumento que se intercala entre la fibra y la ONT sin cortar el servicio. No con la lectura de la propia ONT, que puede errar por un par de decibeles (capítulo 10). En Fibra Ejemplo, la instalación se acepta si la bajada llega a **−24 dBm o más** y si queda **a no más de 2 dB del valor que calculó el diseño** para esa casa: en Las Acacias, cerca de −21. Cómo se mide, cómo se inspeccionan y limpian los conectores, y cómo se registra la medición está en el capítulo [Medir la potencia](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) del curso GPON.

Esa medición es la **referencia** de toda la vida del equipo. Cuando años después Lucía mire la pantalla y vea −25 dBm, el número solo dice algo si se puede comparar con el de la instalación.

### El equipo, bien ubicado

La ONT de casi todos los hogares es también el router y el Wi-Fi, así que **dónde se instala decide cuánto Wi-Fi tiene la casa**. El capítulo 8 lo explica a fondo; en la instalación se traduce en una lista corta:

- En un lugar **central y alto** de la casa, no en un rincón ni en el piso, y no adentro de un mueble cerrado: el mueble atrapa calor y frena la señal.
- **Lejos del microondas**, de espejos grandes y de peceras.
- Con el **latiguillo sin curvas cerradas**, fijado a la pared y lejos de donde pasan personas, puertas o mascotas.
- Con la fuente en un **enchufe sin interruptor**: muchas «fallas» son una lámpara que alguien apagó con el mismo interruptor.
- Si la casa es grande o de varios pisos, con un punto de acceso adicional desde el primer día, si el operador lo ofrece.

### El cliente, explicado

Los cinco minutos que el técnico dedica a explicar ahorran más llamadas que cualquier otra cosa. Carmen tiene que salir de la instalación sabiendo:

- **Qué luces deben estar encendidas** cuando todo anda bien, y que una luz roja significa «llame, no reinicie».
- **Que no hay que tocar el cable delgado** ni desconectarlo, y que la caja no se mueve de lugar sin avisar.
- **Que el botón de atrás no es para reiniciar**: es para volver a fábrica (más abajo).
- **El nombre y la clave de su Wi-Fi**, y cómo cambiarlos desde la app.
- **Cómo hacer un reinicio bien hecho**: desenchufar, esperar treinta segundos, enchufar y esperar dos o tres minutos, como cuenta el capítulo 11.

El proceso completo de una instalación desde los sistemas del operador, con la orden que nace en la venta y la configuración que llega sola, está en el capítulo 40 de «Cómo funciona un telco», [Una instalación sin tocar nada](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html).

## Reemplazar una ONT dañada sin perder el servicio del cliente

Un día, la ONT falla de verdad. Las ONT se dañan por lo que se dañan los equipos electrónicos en una casa: **sobretensiones** (*power surges*) en una tormenta, calor, golpes, agua, y el desgaste del láser, que con los años necesita cada vez más corriente para emitir la misma luz (capítulo 10). Y a veces se pierden o las roban.

### Antes de cambiarla, confirmar que es ella

El error más caro del reemplazo es **cambiar una ONT que no estaba dañada**. Pasa más de lo que parece: el técnico llega, la ONT «anda rara», la cambia por una nueva, y la falla sigue, porque era un conector sucio o la fuente. La ONT que se llevó llega al taller, se prueba y funciona perfecto: es un **NFF** (*No Fault Found*, sin falla encontrada), y cada uno cuesta un equipo movido, una visita y una llamada que vuelve.

Antes de cambiarla, tres pruebas rápidas descartan lo que no es la ONT:

- **La luz**, con el medidor PON en la roseta: si llega mal, el problema está antes de la ONT.
- **La fuente**, con otra fuente del mismo modelo: es la pieza que más se quema y la más barata.
- **El latiguillo**, inspeccionado y, si hace falta, cambiado.

Si con luz en rango, fuente buena y latiguillo limpio la ONT no se activa, se reinicia sola o su potencia de subida está fuera de rango, entonces sí, es la ONT.

### El reemplazo, paso a paso

Cambiar la caja lleva un minuto. Lo que lleva tiempo es que **la red y los sistemas acepten a la nueva como si fuera la anterior**. Son cuatro cosas, y el orden importa:

1. **La misma familia.** La nueva tiene que ser de la misma variante (GPON con GPON) y de un modelo homologado para esa OLT; mejor aún, del mismo modelo o de su reemplazo oficial (capítulo 3). Una ONT de otra marca puede activarse «a medias», con Internet y sin teléfono.
2. **La identidad ante la OLT.** Aquí cambia todo según cómo autentica el operador, tema del capítulo 5. Si autentica **por número de serie**, el sistema tiene que reemplazar el número viejo por el nuevo en la OLT; el técnico escanea la serie nueva en su app y el gestor de la OLT hace el cambio. Si autentica **por LOID**, la identidad es de la línea y no del equipo: el técnico escribe la LOID de Carmen, `ACACIAS-0214`, en la ONT nueva, o la carga el sistema, y la OLT la acepta sin cambiar nada.
3. **La configuración.** El servicio dentro de la ONT (canales, VLAN, perfiles) lo vuelve a crear la OLT por **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU) en cuanto la ONT se activa (capítulo 6). El Wi-Fi, la clave y los ajustes del router los repone el ACS con la configuración guardada del cliente, como cuenta el capítulo [Del alta a la baja](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html) de «Gestión remota de equipos». Si sale bien, el celular de Carmen se conecta solo, porque la red se llama igual y tiene la misma clave.
4. **La comprobación y la ficha.** El técnico mide la luz otra vez, prueba Internet, teléfono y TV, y cierra la orden con las dos series: la nueva queda «instalada» en la casa 214 y la vieja pasa a «en taller», con una etiqueta que dice **por qué** se cambió. Esa nota es lo que permite al taller y al fabricante saber qué falla de verdad.

*Diagrama: **Reemplazo de una ONT dañada.** Cinco participantes: la app del técnico, el inventario, el gestor de la OLT, la ONT nueva y el ACS; el tiempo corre hacia abajo. En la confirmación (①), el técnico registra que midió la luz, cambió la fuente y la falla siguió. En las fichas (② y ③), escanea la serie vieja y la nueva, y el inventario cambia la asociación con la casa. En la identidad (④), dos caminos: con autenticación por número de serie, el gestor de la OLT reemplaza la serie en el puerto; con LOID, el técnico escribe la LOID en la ONT nueva y la OLT no cambia nada. En la activación (⑤ y ⑥), la ONT nueva se presenta, la OLT la autoriza y le crea el servicio por OMCI. En la restauración (⑦), el ACS le carga el Wi-Fi y los ajustes del cliente. En el cierre (⑧), el técnico prueba los servicios y la ONT vieja sale hacia el taller con la causa anotada.* ([ver el diagrama](https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-diagrama-3))

### Robo y pérdida

Una ONT robada o perdida tiene un riesgo extra: que alguien la conecte en otra casa y use el servicio del cliente. Lo que protege depende, otra vez, del método de autenticación del capítulo 5. Si la identidad está en el número de serie, el operador **da de baja esa serie** en sus sistemas y la ONT queda inútil en cualquier puerto. Si está en la LOID, la LOID se cambia o se asocia al equipo nuevo. En los dos casos, el inventario la marca como **robada** y no como «por recuperar», y si un día aparece en una OLT, el sistema puede avisar dónde.

## Volver a valores de fábrica: cuándo sí y cuándo no

El orificio rotulado *Reset* en la parte de atrás de la ONT es el botón más malentendido del equipo. Apretado un instante, en muchos modelos no hace nada, o reinicia. Apretado con un clip durante varios segundos (cinco, diez o más, según el modelo), **devuelve el equipo a valores de fábrica** (*factory reset*): borra todo lo que se configuró después de que salió de la caja.

Lo que se pierde y lo que no depende del fabricante y de cómo lo personalizó el operador. Muchos operadores encargan sus equipos con una **configuración de fábrica propia** (*customized defaults*): al volver a fábrica, la ONT no queda «en blanco», sino con lo mínimo que necesita para volver a encontrar la red del operador, como la dirección de su ACS.

*Diagrama: **Qué borra el botón de fábrica.** Una tabla de dos columnas. A la izquierda, lo que queda: el número de serie GPON y la MAC (grabados en el equipo), el firmware instalado, y, si el operador personalizó los valores de fábrica, la dirección del ACS. A la derecha, lo que se borra: el nombre y la clave del Wi-Fi que eligió el cliente, la clave de administración cambiada, los puertos abiertos, la LOID o la clave de la sesión si se escribieron a mano en el equipo, y el registro de errores. Debajo, lo que pasa después: la ONT se activa con la OLT si su identidad sobrevivió y llama al ACS con un `0 BOOTSTRAP`, que le repone la configuración guardada; si la LOID se borró, la ONT queda muda ante la OLT hasta que alguien la vuelva a escribir.* ([ver el diagrama](https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-diagrama-4))

De ahí salen las dos listas.

**Cuándo sí** conviene volver a fábrica:

- **En el taller**, antes de reacondicionar un equipo que vuelve de una baja. Es el borrado de los datos del cliente anterior, y se hace siempre, y se comprueba.
- **Cuando la configuración del equipo se corrompió** y ni el reinicio ni el ACS la arreglan, y soporte de segundo nivel lo indica sabiendo que el ACS va a reponer todo.
- **Cuando el cliente olvidó la clave de administración** de un equipo que es suyo, en un operador que no la gestiona.

**Cuándo no**:

- **Como primer intento en una llamada de soporte.** Borra pistas, puede borrar la LOID y convierte un problema de Wi-Fi en una visita.
- **Cuando el operador no tiene aprovisionamiento automático**, porque después alguien tiene que configurar todo a mano.
- **A distancia, antes de recuperar un equipo dado de baja.** Un equipo borrado en la casa pierde la configuración con la que llamaba al ACS, y con ella la única pista de si sigue encendido y dónde.

Por esos riesgos, algunos operadores piden a los fabricantes que **desactiven el botón** o que exijan una pulsación muy larga, y prefieren hacer el borrado desde el ACS, con una orden registrada y a una hora conocida.

## Bajas: recuperar el equipo, borrar los datos del cliente y reacondicionarlo

Cuando un cliente se da de baja, la ONT queda en una casa ajena. Sigue siendo del operador: es un activo con un valor en los libros, y si no vuelve, es una pérdida. La baja desde los sistemas (la última factura, el cierre de la sesión, la desautorización en la OLT, el último respaldo en el ACS) la recorre el capítulo [Del alta a la baja](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html) de «Gestión remota de equipos». Aquí interesa lo que pasa con la caja.

### Recuperar

Hay tres formas de que la ONT vuelva, y cada una tiene su costo y su tasa de éxito:

- **El cliente la devuelve en una tienda** o en un punto de entrega. Es la más barata, pero depende de que el cliente quiera ir. Muchos contratos fijan un **cargo por equipo no devuelto** (*unreturned equipment fee*) para animarlo.
- **Se la envía por mensajería**, con una caja prepagada que el operador manda a la casa.
- **Se la retira en una visita**, que es la más segura y la más cara: solo se justifica para modelos que valen más que la visita o cuando el técnico ya iba a la zona.

La pregunta de fondo es económica: **¿cuánto cuesta recuperar un equipo frente a lo que vale reusarlo?** Un modelo de cinco años, que ya no se instala, quizás no vale una visita; uno del año pasado, sí. Prueba la cuenta en el laboratorio, con números de ejemplo.

> **Laboratorio interactivo: Recuperar o dar por perdida**
>
> Mueve las bajas por año, la tasa de recuperación, el costo de un equipo nuevo, el costo de recuperar cada uno y el de reacondicionarlo, y la parte de los recuperados que pasa las pruebas. Mira cuántos equipos vuelven al almacén, cuánto se ahorra en un año en compras y desde qué costo de recuperación ya no conviene ir a buscarlos.
>
> Todos los valores son unidades de ejemplo, no precios reales. Se supone que cada ONT reacondicionada evita comprar una nueva.
>
> Se usa en la página: https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-lab-2

### Reacondicionar

Cuando la ONT llega al taller, pasa por una línea fija. El **reacondicionamiento** (*refurbishment*) no es «limpiarla y guardarla»: es comprobar que la ONT puede volver a una casa con la misma confianza que una nueva.

1. **Recepción.** Se escanea la serie, el inventario la pasa a «en taller» y se lee la nota de por qué volvió: baja, reemplazo por falla, devolución sin uso.
2. **Borrado.** Vuelta a valores de fábrica y comprobación de que no quedó nada del cliente anterior: ni el nombre del Wi-Fi, ni su clave, ni la lista de dispositivos, ni puertos abiertos. Es una obligación de privacidad, no un detalle.
3. **Inspección física.** Carcasa, antenas, puertos y, sobre todo, **el conector óptico**: se inspecciona con microscopio y se limpia, y se le pone una tapa guardapolvo nueva.
4. **Pruebas.** En un banco con una OLT de pruebas: que se active, que su potencia de emisión y su lectura de recepción estén en rango, que todos los puertos funcionen, que el Wi-Fi emita y que el puerto de teléfono dé tono.
5. **Firmware.** Se le instala la versión vigente que el operador aprobó para ese modelo, para que no empiece su segunda vida con una falla ya corregida. Cómo se actualiza el firmware de miles de equipos en la calle es otra historia, más abajo.
6. **Clasificación.** Según el resultado: **reúso** (vuelve al almacén como reacondicionada), **reparación** o **repuestos** (se le cambia una pieza o se aprovechan sus piezas), **garantía** (si falló dentro del plazo, vuelve al fabricante por un proceso de devolución, el **RMA**, *Return Merchandise Authorization*, autorización de devolución de mercadería) o **descarte**.
7. **Reempaque.** Con su fuente, su latiguillo y una etiqueta de «reacondicionada», listo para la próxima camioneta.

*Diagrama: **La línea del taller.** Siete estaciones de izquierda a derecha: recepción, borrado, inspección, pruebas, firmware, clasificación y reempaque. Debajo de cada una, el sistema que registra el paso (inventario, ACS o la herramienta del taller) y cuánto tarda, en minutos de ejemplo. En la clasificación, la flecha se divide en cuatro salidas: reúso (la más gruesa, de vuelta al almacén), reparación o repuestos, garantía al fabricante y descarte hacia el reciclaje de residuos electrónicos. Los porcentajes de cada salida son de ejemplo. Una flecha de retorno desde las pruebas a la clasificación muestra que un equipo que falla una prueba no sigue la línea.* ([ver el diagrama](https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html#12-diagrama-5))

Los equipos que no se pueden reusar no van a la basura común. Una ONT tiene plástico, metales y una placa electrónica, y en muchos países la ley obliga a entregarla a gestores autorizados de **RAEE** (residuos de aparatos eléctricos y electrónicos, *Waste Electrical and Electronic Equipment*, WEEE). La UIT publica, junto con otras organizaciones, un monitor mundial de esos residuos; los operadores, que mueven millones de equipos, están entre los que más pueden hacer para que vuelvan a usarse.

> **Un caso real.** Un operador FTTH de la región daba por perdidos los equipos de sus bajas: recuperarlos parecía más caro que comprar nuevos. Cuando el precio de las ONT subió, hizo la cuenta de nuevo. Empezó por los modelos recientes, con devolución en tienda y un cargo por equipo no devuelto, y montó una línea de taller con borrado, pruebas en una OLT de banco y actualización de firmware. En el primer año, una parte importante de las instalaciones nuevas salió con equipos reacondicionados, y las compras bajaron en la misma proporción. El aprendizaje inesperado vino de las notas de los técnicos: muchos equipos «dañados» que volvían de reemplazos funcionaban perfecto, y eso llevó a enseñar a los técnicos a confirmar la falla antes de cambiar la ONT.

## Actualizar el firmware de miles de ONT

Durante toda su vida en la casa, la ONT cambia de **firmware** (el programa interno del equipo) varias veces: para corregir fallas, cerrar huecos de seguridad o agregar funciones. Hacerlo en miles de equipos a la vez, sin dejar a nadie sin servicio y con un camino de vuelta si algo sale mal, es tema del capítulo [Actualizar el firmware de la flota](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html) del curso «Gestión remota de equipos».

Para la vida del equipo, el firmware deja dos tareas. En el **taller**, cada ONT reacondicionada sale con la versión vigente. Y en el **inventario**, la versión de firmware es un dato más de cada serie: cuando un modelo se queda sin actualizaciones del fabricante, su **fin de vida** (*end of life*) se planifica como el de cualquier activo, retirándolo de las instalaciones nuevas y reemplazándolo de a poco en la calle.

> **En la práctica.** Tres reglas resumen la vida de una ONT en un operador ordenado. **Ninguna ONT se mueve sin escanear su serie**: al recibirla, al entregarla, al instalarla, al recuperarla y al descartarla. **Ninguna ONT se cambia sin confirmar la falla**: luz, fuente y latiguillo primero. Y **ninguna ONT vuelve a la calle sin borrarla, probarla y actualizarla**. Con esas tres, el inventario dice la verdad, el taller recibe solo lo que de verdad falló y el cliente siguiente recibe un equipo limpio.

La ONT `EJMP0002D214` sigue en la pared de Carmen. Si un día vuelve al taller, su serie dirá de dónde viene, qué le pasó y adónde puede ir después.

La idea con la que cierra este capítulo, y el curso, es la que ordena toda la vida del equipo: **la ONT es un activo del operador: se sigue por su número de serie desde el almacén hasta que vuelve a él.**

### Pruébate

- **¿Qué diferencia hay entre el número de serie GPON y la MAC de una ONT?**
  Respuesta: El número de serie GPON es la identidad con que la ONT se presenta ante la OLT: cuatro letras del fabricante y ocho caracteres hexadecimales. La MAC identifica la parte Ethernet del equipo, y sus primeros seis caracteres (el OUI) dicen el fabricante.
- **¿Por qué muchos operadores precargan las series de cada lote apenas llega al almacén?**
  Respuesta: Para que el gestor de la OLT y el ACS conozcan cada ONT antes de instalarla: la instalación se reduce a asociar la serie a la casa y se evitan los errores de tipeo.
- **¿Qué tres cosas se revisan antes de cambiar una ONT que «anda mal»?**
  Respuesta: La luz en la roseta con el medidor PON, la fuente con otra del mismo modelo y el latiguillo. Si todo está bien y la falla sigue, recién entonces se cambia la ONT.
- **Al reemplazar una ONT, ¿qué cambia en la OLT si el operador autentica por número de serie y qué cambia si autentica por LOID?**
  Respuesta: Por número de serie, hay que reemplazar la serie vieja por la nueva en la OLT. Por LOID, la OLT no cambia nada: basta con escribir la LOID de la línea en la ONT nueva.
- **¿Por qué no conviene volver a fábrica la ONT de un cliente en una llamada de soporte?**
  Respuesta: Porque borra pistas, puede borrar la LOID o la clave de la sesión si estaban escritas en el equipo, y puede convertir un problema que se resolvía por teléfono en una visita.
- **¿Qué pasos tiene el reacondicionamiento de una ONT?**
  Respuesta: Recepción, borrado de los datos del cliente anterior, inspección física y del conector óptico, pruebas en una OLT de banco, actualización de firmware, clasificación (reúso, reparación, garantía o descarte) y reempaque.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién asigna los códigos de fabricante de cuatro letras de los números de serie GPON, y existe una lista pública?
   Pista: busca «GPON vendor ID list ONT serial number».
2. ¿Qué es la depreciación de un activo y en cuántos años suele depreciar un operador sus equipos de cliente?
   Pista: busca «depreciación CPE operador vida útil contable».
3. ¿Qué diferencia hay entre CAPEX y OPEX, y por qué comprar una ONT y alquilarla al cliente cambia cómo se ve en los estados financieros?
   Pista: busca «CAPEX OPEX CPE telecom».
4. ¿Qué metales valiosos tiene una placa electrónica y cómo se recuperan en el reciclaje de residuos electrónicos?
   Pista: busca «e-waste recuperación de metales placas de circuito».
5. ¿Cómo funcionan los sistemas de seguimiento de activos con RFID y en qué se diferencian de los códigos de barras?
   Pista: busca «RFID vs barcode asset tracking».

### Para saber más

- [Del alta a la baja: el equipo en los procesos del negocio, en el curso Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/08-ciclo-de-vida-del-equipo.html) · lectura
- [Actualizar el firmware de la flota, en el curso Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/13-firmware.html) · lectura
- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [Medir la potencia: medidor, inspección y limpieza, en el curso GPON](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) · lectura
- [Monitor mundial de residuos electrónicos 2024 (UIT, inglés)](https://www.itu.int/en/ITU-D/Environment/Pages/Spotlight/Global-Ewaste-Monitor-2024.aspx) · informe
