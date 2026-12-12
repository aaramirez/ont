---
titulo: "Qué es una ONT: donde termina la fibra"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/ont/01-que-es-una-ont.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
