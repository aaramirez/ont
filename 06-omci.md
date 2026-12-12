---
titulo: "OMCI: cómo la OLT configura la ONT por dentro de la fibra"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/ont/06-omci.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
