---
titulo: "La vida de una ONT: instalación, reemplazo, recuperación y reúso"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/ont/12-ciclo-de-vida-de-la-ont.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
