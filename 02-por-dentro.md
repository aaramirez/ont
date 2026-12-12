---
titulo: "La ONT por dentro: puertos, luces y piezas"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/ont/02-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
