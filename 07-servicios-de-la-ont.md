---
titulo: "Internet, voz y TV: los servicios que entrega la ONT"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/ont/07-servicios-de-la-ont.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
