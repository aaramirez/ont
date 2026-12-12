---
titulo: "La luz que llega: potencia óptica y alarmas de la ONT"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/ont/10-diagnostico-optico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
