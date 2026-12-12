---
titulo: "La activación: de la caja cerrada al equipo en línea"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/ont/04-activacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
