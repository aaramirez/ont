---
titulo: "El Wi-Fi de la ONT: bandas, canales y por qué no llegan los megas"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/ont/08-wifi.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
