---
titulo: "La red de la casa: direcciones, NAT, puertos e IPv6"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/ont/09-la-red-de-la-casa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
