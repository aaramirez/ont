---
titulo: "La autenticación: número de serie, contraseña y LOID"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/ont/05-autenticacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
