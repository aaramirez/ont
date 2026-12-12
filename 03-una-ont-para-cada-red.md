---
titulo: "Una ONT para cada red: variantes, marcas e interoperabilidad"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una ONT para cada red: variantes, marcas e interoperabilidad

*Dos cajas que dicen «GPON» en la etiqueta no siempre se entienden con la misma OLT. Este capítulo explica por qué la variante tiene que coincidir, dónde se esconden las diferencias entre marcas y cómo un operador prueba una ONT antes de comprar miles.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html.

En Fibra Ejemplo hay una reunión de compras. Para la segunda etapa de Las Acacias hacen falta unas 300 ONT más, y llegaron tres ofertas. La de la marca que ya funciona en toda la red, la de siempre. La de una segunda marca conocida, un 15 % más barata. Y la de un fabricante nuevo, casi a mitad de precio, con una hoja de datos que dice, en letras grandes, «GPON, compatible con UIT-T G.984 y G.988».

El área de finanzas pregunta lo obvio: si las tres cumplen la misma norma, ¿por qué no comprar la más barata? Del otro lado de la mesa, el jefe de la red de acceso cuenta que el año pasado una ONT «compatible» se activaba bien, daba Internet y dejaba sin teléfono a todos los clientes que la tenían. Nadie había mentido: la ONT cumplía la norma. Pero cumplir la norma no alcanzó.

Este capítulo explica esa paradoja. Primero, la condición mínima: que la ONT sea de la misma variante que el puerto de la central. Después, dónde aparecen las diferencias entre marcas que cumplen el mismo estándar, qué pasa cuando una ONT de una marca se conecta a la OLT de otra, cómo se prueba un modelo antes de comprar miles y si conviene tener una marca o varias.

## La variante tiene que coincidir: GPON, XGS-PON y combo

La **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibras y divisores que reparte una fibra de la central entre muchas casas, no es una sola tecnología: es una familia. Las dos variantes que más se instalan en la región las escribe la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones):

- **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), la norma G.984: unos 2,5 Gbps (gigabits por segundo) de bajada y 1,25 de subida por puerto, compartidos. Baja con luz de 1490 nm (nanómetros) y sube con luz de 1310 nm.
- **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica con capacidad de 10 gigabits), la norma G.9807.1: 10 Gbps en cada sentido. Baja en 1577 nm y sube en 1270 nm.

Cada variante tiene su par de colores de luz, su velocidad y su forma de armar las tramas. Una **ONT** (*Optical Network Terminal*, terminal de red óptica) GPON tiene un receptor que escucha 1490 nm y un láser que emite en 1310: si se conecta a un puerto XGS-PON, no oye nada que entienda y nadie la oye a ella. Al revés pasa lo mismo. **La variante de la ONT tiene que coincidir con la del puerto de la OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central.

Hay tres casos que conviene conocer, porque son los que generan llamadas:

- **El puerto combo** (*combo PON*). Algunos puertos de OLT traen en el mismo módulo un láser GPON y uno XGS-PON, con un pequeño combinador que junta los cuatro colores en la misma fibra. A un puerto combo se le pueden conectar ONT de las dos variantes a la vez, y cada una habla con la mitad del puerto que le corresponde. Es la forma más común de pasar un barrio a XGS-PON sin cambiar todas las ONT de golpe. Cómo se configura es del curso [OLT](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html).
- **XG-PON en un puerto XGS-PON.** XG-PON, la G.987, es la versión asimétrica de 10 Gbps que la precedió. Usa los mismos colores que XGS-PON, y muchos puertos XGS-PON la atienden, cada una a su velocidad.
- **EPON en un puerto GPON.** **EPON** (*Ethernet PON*, PON Ethernet) es la familia del **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), muy usada en Asia. Usa los mismos colores que GPON, pero arma las tramas y reparte los turnos de otra manera. La ONT oye la luz, pero no entiende lo que dice: nunca se activa. Es el error típico del cliente que compra una ONT «de fibra» en una tienda en línea.

*Diagrama: **¿Qué ONT funciona en qué puerto?** Una tabla con las ONT en las filas (GPON, XG-PON, XGS-PON y EPON) y los puertos de la OLT en las columnas (GPON, XGS-PON y combo). Cada celda dice si se activa (verde), si funciona a menor velocidad (naranja) o si no se activa nunca (rojo), y por qué: otros colores de luz o el mismo color con otro idioma. A la derecha, la regla que resume todo: primero la variante, después la marca.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-1))

Qué fija cada norma, por qué tienen esos colores y cómo conviven en la misma fibra lo explica a fondo el curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/02-los-estandares.html), que además tiene un laboratorio para combinar variantes. Para este capítulo basta con la regla: **la variante es la primera condición, pero no la única.** Dos equipos de la misma variante pueden no entenderse, y eso ya no depende de la luz.

## Mismo estándar, distinta marca: dónde aparecen las diferencias

Una ONT GPON cumple, en realidad, tres capas de normas, y cada capa deja un margen distinto al fabricante.

**La capa física**, la G.984.2: los colores de luz, las potencias, la sensibilidad del receptor y las clases ópticas, como la **B+**, que pide que la ONT funcione con entre −8 y −27 dBm de luz recibida. Aquí casi no hay margen: los números son números, y una ONT que no los cumple no funciona con ninguna OLT. En la práctica, todas las marcas serias los cumplen.

**La capa de convergencia**, la G.984.3, define cómo se arman las tramas, cómo se reparten los turnos de subida, cómo se mide la distancia y cómo se presenta la ONT la primera vez, con su **número de serie** (*serial number*). Ese número tiene ocho bytes: los cuatro primeros son el **identificador del fabricante** (*Vendor ID*), cuatro letras, y los otros cuatro, el número del equipo. Esta capa también está muy cerrada, y por eso **casi cualquier ONT GPON llega a presentarse ante cualquier OLT GPON**: la OLT la ve aparecer en su lista de equipos nuevos, con su número de serie y su marca. Ese momento, que el capítulo 4 recorre paso a paso, rara vez falla entre marcas.

**La capa de gestión** es donde empiezan las diferencias. Una vez que la ONT está activada, la OLT tiene que configurarla por dentro: decirle qué canales crear para cada servicio, qué etiqueta de **VLAN** (*Virtual Local Area Network*, red de área local virtual) poner al tráfico de cada uno y qué hacer con la voz y la TV. Lo hace con **OMCI** (*ONU Management and Control Interface*, interfaz de gestión y control de la ONU), la norma G.988, que el capítulo 6 abre por dentro. Para entender el problema entre marcas basta con su idea central: OMCI es un **catálogo de piezas**. La norma define cientos de tipos de pieza, las **entidades gestionadas** (*managed entities*), y la OLT arma cada servicio pidiéndole a la ONT que cree ciertas piezas y las una entre sí.

El catálogo es enorme, y ahí se abre el margen:

- **Muchas piezas son opcionales.** Una ONT puede cumplir la norma sin tener todas, y una OLT puede armar el mismo servicio con distintas combinaciones de piezas. Si la OLT usa justo la combinación que la ONT no tiene, el servicio no se arma.
- **La norma deja lugar para piezas propias.** El catálogo reserva números para que cada fabricante defina piezas que solo entienden sus equipos. Una OLT que configura la voz con una pieza propia de su marca no puede hacer lo mismo con la ONT de otra marca.
- **Hay más de una forma de hacer algunas cosas.** La voz, por ejemplo, se puede configurar por OMCI o dejar que la ONT la reciba por otro camino, como el ACS. Si la OLT y la ONT eligen caminos distintos, ninguno de los dos la configura.
- **La norma cambia.** La G.988 se publicó en 2010 y desde entonces suma enmiendas que agregan piezas. Una ONT con firmware viejo puede no conocer piezas que una OLT nueva da por sentadas.

Y por encima de OMCI hay todavía más margen, porque hay partes que ninguna norma PON toca: la página de configuración de la ONT, el Wi-Fi, el modelo de datos que la ONT expone al **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) por **TR-069**, la norma del **Broadband Forum** para gestionar equipos a distancia, y la calidad del firmware en general. Cómo un ACS maneja modelos de varias marcas con un solo modelo de datos es tema del capítulo [Varias marcas, un modelo](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html) de «Gestión remota de equipos».

*Diagrama: **Lo que fija la norma y lo que elige el fabricante.** Cinco capas apiladas, de abajo hacia arriba: la física (G.984.2), la de convergencia (G.984.3), el núcleo de OMCI (G.988), las piezas opcionales y propias de OMCI, y los servicios de la casa (Wi-Fi, voz, página de configuración, TR-069). A la izquierda, una barra muestra cuánto margen deja cada capa al fabricante: casi nada abajo, mucho arriba. A la derecha, qué falla cuando las dos marcas no coinciden en esa capa: abajo, nada se activa; en el medio, el servicio queda a medias; arriba, el operador no puede gestionar la ONT a distancia.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-2))

Hay un detalle más que ayuda a entender por qué el precio no lo dice todo. Por dentro, la mayoría de las ONT usan chips de unos pocos fabricantes de semiconductores, como contó el capítulo 2, y cada chip viene con un firmware de referencia. Dos marcas distintas que usan el mismo chip y no tocaron mucho ese firmware se comportan casi igual. Una marca que reescribió su firmware puede ser mucho mejor o mucho peor. **La etiqueta de la caja no dice cuál es el caso: solo la prueba lo dice.**

## Interoperabilidad: la ONT de una marca en la OLT de otra

La **interoperabilidad** (*interoperability*) es la capacidad de dos equipos de distinto fabricante de trabajar juntos sin que nadie tenga que hacer nada especial. En PON se dice que una ONT «interopera» con una OLT cuando se activa, recibe toda su configuración y entrega todos los servicios del plan. Cuando una ONT de la marca C llega a una OLT de la marca A, pueden pasar tres cosas.

**No se activa.** La variante no coincide, o la OLT está configurada para aceptar solo ONT de su propia marca. Muchas OLT pueden filtrar por el identificador del fabricante del número de serie, y algunas traen ese filtro activado de fábrica o exigen un modo especial para equipos de terceros. La ONT aparece en la lista de equipos nuevos, pero la OLT se niega a autorizarla.

**Se activa a medias.** Es el caso más engañoso, porque desde la central todo parece bien: la ONT está en línea, con buena potencia y su número asignado. Pero algunos servicios no funcionan. La OLT le pidió por OMCI una pieza que la ONT no conoce, o una combinación que la ONT no admite, y la ONT contestó con un error. Según la marca de la OLT, ese error aparece como una alarma clara, como un aviso perdido entre cientos o no aparece. El cliente navega, pero no tiene teléfono, o no ve la TV, o el ACS nunca la encuentra porque nadie le configuró su canal de gestión.

**Se activa completa.** La ONT conoce todas las piezas que usa esa OLT, en la versión de firmware que tiene, para los servicios que ese operador vende. Fíjate en cuántas condiciones tiene esa frase: es una combinación concreta, no una propiedad de la ONT.

*Diagrama: **Una activación a medias.** Dos participantes: la OLT de la marca A en la central y una ONT de la marca C en la casa; el tiempo corre hacia abajo. En la activación (① a ③), todo sale bien porque lo fija la norma: la ONT se presenta con su número de serie, la OLT la autoriza y le asigna su número. En la configuración (④ a ⑨), la OLT le pide por OMCI la lista de piezas que tiene, la ONT la manda, y la OLT empieza a crear: el canal y la VLAN de Internet salen bien, pero cuando pide la pieza de voz propia de su marca, la ONT contesta «no conozco esa pieza». Al final (⑩), la ONT queda en línea con Internet y sin teléfono. A la derecha, las fases; abajo, lo que ve cada área: para la central, la ONT está activa; para el cliente, el teléfono no anda.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-3))

Pruébalo. Combina puertos, variantes y marcas, y mira hasta dónde llega cada pareja.

> **Laboratorio interactivo: ¿Se entienden?**
>
> Elige el puerto de la OLT y su marca, y una ONT con su variante y su marca. Mira hasta qué paso llega: la luz, la activación, la autorización, la configuración y cada servicio. Empieza con la pareja de siempre (marca A con marca A). Después cambia la ONT a la marca B y luego a la C, la del fabricante nuevo. Marca «Firmware homologado con esta OLT» y mira qué cambia. La tabla de abajo resume todas las combinaciones con la OLT que elegiste.
>
> Se usa en la página: https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-lab-1

Para no depender solo de la palabra de cada fabricante, la industria tiene pruebas comunes. El **Broadband Forum**, el consorcio de operadores y fabricantes de banda ancha, publica planes de prueba públicos: el **TR-255** describe cómo probar la interoperabilidad entre una OLT y una ONT GPON, y el **TR-247**, cómo comprobar que una ONT cumple lo que la norma le pide. Sobre ese último funciona el programa de certificación **BBF.247**: laboratorios independientes prueban cada modelo, con una versión de firmware dada, y el Broadband Forum publica la lista de los que pasaron. Una ONT certificada tiene mucho camino recorrido, pero la certificación prueba un conjunto común de funciones; las combinaciones exactas que usa cada operador se prueban en casa.

### Práctica (en el navegador): Mira cuánto ha crecido el catálogo de OMCI

Vas a ver en el sitio de la UIT cuántas versiones y enmiendas tiene la norma de OMCI. Abre la página de la [Recomendación G.988](https://www.itu.int/rec/T-REC-G.988), que se consulta gratis y sin registro.

1. Mira la lista de versiones: cuáles dicen «en vigor» (*In force*) y cuáles «reemplazada» (*Superseded*). La fecha va entre paréntesis como mes y año: (10/10) es octubre de 2010.
2. Cuenta cuántas enmiendas (*Amendment*) y correcciones (*Corrigendum*) aparecen, y anota la fecha de la primera versión y la de la última.
3. Abre el resumen (*Summary*) de la versión en vigor y busca las palabras *managed entity* y *vendor-specific*.

**Qué observar:** la norma se publicó hace más de quince años y sigue recibiendo enmiendas, cada una con piezas nuevas o cambios en las viejas. Una ONT fabricada hace cinco años conoce el catálogo de entonces; una OLT actualizada este año puede usar piezas que esa ONT nunca vio. Esa es una de las razones por las que la interoperabilidad se prueba por **versión de firmware**, no por modelo. Si la página de la UIT cambió de diseño, busca «G.988» en su buscador: el número no cambia.

## Homologar un modelo antes de comprar miles

> **Imagínalo así.** Piensa en un restaurante que quiere cambiar de proveedor de harina. La harina nueva dice «tipo 000», igual que la de siempre, y cuesta menos. Ningún cocinero sensato cambia los cien kilos de golpe: primero hace una tanda de pan, después prueba las pizzas, las tortas y las empanadas, porque cada receta exige algo distinto de la harina. Si las pizzas salen bien y las tortas no, la etiqueta «tipo 000» no le sirve de nada. Recién cuando todo el menú sale bien, compra la bolsa grande, y anota la marca y el lote.

**Homologar** (*to qualify* o *to certify*, en la jerga de compras) un modelo de ONT es comprobar, antes de comprarlo en cantidad, que funciona con la red, los sistemas y los servicios de ese operador. No reemplaza a la norma ni a la certificación BBF.247: las completa con las recetas propias. Un proceso típico tiene cinco pasos:

1. **Los requisitos.** El operador escribe qué necesita: la variante y la clase óptica, los puertos, la radio Wi-Fi, la voz, la TV, los métodos de autenticación que usa (capítulo 5), el modelo de datos para el ACS, la seguridad mínima del firmware y el soporte en el idioma y el país.
2. **Las muestras.** El fabricante entrega unas pocas unidades con una versión de firmware identificada.
3. **El laboratorio.** Las muestras se conectan a una OLT de cada marca y versión que tiene la red, con los mismos perfiles que usan los clientes, y se prueba todo: la activación con cada método de autenticación, cada servicio de cada plan, el cambio de plan de 200 a 500 Mbps, la llamada de voz, el cambio de canal de TV, el registro en el ACS, la actualización de firmware y su vuelta atrás, el reinicio a valores de fábrica, las alarmas (sin luz, sin energía) y la velocidad real del Wi-Fi. Cada falla vuelve al fabricante, que corrige y entrega otra versión de firmware, y la prueba se repite.
4. **El piloto.** Unas decenas o un par de cientos de ONT se instalan en casas reales, en una zona elegida, durante algunas semanas. Ahí aparece lo que el laboratorio no ve: temperaturas, cortes de luz, clientes reales, técnicos que la instalan por primera vez.
5. **La aprobación.** El modelo queda aprobado **con una versión de firmware concreta**, que se congela en el inventario y en el ACS. Desde ese momento, cada ONT nueva de ese modelo se actualiza a esa versión.

*Diagrama: **La homologación de un modelo.** Cuatro participantes: compras, el fabricante, el laboratorio del operador y la red real (el piloto); el tiempo corre hacia abajo, a lo largo de semanas o meses. En los requisitos (①), compras manda la lista de lo que el operador necesita. En las muestras (②), el fabricante entrega unidades con una versión de firmware identificada. En el laboratorio (③ a ⑤), las muestras se prueban contra cada OLT y cada servicio, las fallas vuelven al fabricante y llega una versión corregida; ese ciclo se repite hasta que todo pasa. En el piloto (⑥ y ⑦), unas pocas ONT van a casas reales y se miden. En la aprobación (⑧), el modelo queda aprobado con su versión de firmware congelada y compras puede pedir en cantidad. A la derecha, cuánto suele durar cada fase.* ([ver el diagrama](https://aaramirez.github.io/ont/03-una-ont-para-cada-red.html#03-diagrama-4))

La homologación no termina nunca del todo. **Cada cambio en una de las dos puntas reabre la pregunta**: una versión de firmware nueva de la ONT, una actualización de software de la OLT, un perfil nuevo para un plan nuevo o un servicio nuevo, como la TV. Por eso los operadores medianos tienen una **matriz de compatibilidad**: una tabla con cada modelo de ONT, cada versión de firmware aprobada y cada OLT con su versión, y una marca en cada cruce probado. Antes de actualizar una OLT, se mira la matriz; antes de actualizar miles de ONT, también.

## Comprar una marca o varias: precio, riesgo y soporte

Con todo lo anterior, la pregunta de la reunión tiene una respuesta menos obvia que «la más barata». Conviene ponerla en una tabla:

|  | Una sola marca | Dos o tres marcas homologadas |
|---|---|---|
| **Precio por equipo** | El proveedor sabe que no hay alternativa: negocia desde arriba | La competencia baja el precio, a veces mucho |
| **Riesgo de abastecimiento** | Si el proveedor no entrega (falta de chips, problemas de importación), se detienen las altas | Si uno falla, se compra al otro |
| **Riesgo técnico** | Una falla de firmware o una vulnerabilidad afecta a toda la red a la vez | Una falla afecta a una parte de la red |
| **Interoperabilidad** | Casi nula como problema, si la OLT es de la misma marca | Hay que homologar cada modelo y mantener la matriz |
| **Soporte y operación** | Un solo manual, un solo menú, un solo repuesto | Más capacitación, más repuestos, más perfiles en el ACS |
| **Atención al cliente** | Un solo guion de luces y de pasos | Un guion por marca, porque las luces y las páginas cambian |

En la región, la mayoría de los operadores que superan cierto tamaño terminan con **dos o tres marcas de ONT**: la que viene con la OLT, que casi siempre funciona mejor con ella, y una o dos homologadas que bajan el precio y el riesgo. Las marcas que se ven en las licitaciones de la región van desde los grandes fabricantes que también hacen OLT, como Huawei, ZTE, Nokia o FiberHome, hasta fabricantes que solo hacen equipos para la casa, como TP-Link, Zyxel o Sagemcom, entre muchos otros; se nombran solo como ejemplos públicos del mercado, y ninguno es una recomendación.

El costo que más se olvida es el de **la operación**, no el del equipo. Una ONT 30 % más barata que genera, por un problema de firmware, una llamada más por cada diez clientes al año puede salir mucho más cara que la de siempre: cada llamada cuesta minutos de un agente, y cada visita, horas de un técnico y una camioneta. Por eso las áreas que deberían estar en la reunión de compras no son solo compras y finanzas: también atención, campo y la gente que administra el ACS.

> **Un caso real.** Un operador FTTH de la región compró un lote grande de ONT de una marca nueva, más barata, que había pasado las pruebas de laboratorio con Internet y Wi-Fi. La voz no se había probado a fondo, porque en ese momento pocos clientes la tenían. Meses después, una campaña comercial sumó teléfono fijo a miles de planes, y las ONT nuevas empezaron a perder el registro de la línea cada pocas horas. El fabricante corrigió el firmware, pero hubo que actualizar todas las ONT a distancia y atender miles de llamadas mientras tanto. Desde entonces, ese operador no aprueba un modelo sin probar **todos** los servicios que vende, aunque hoy los usen pocos clientes, y vuelve a homologar cada vez que lanza un servicio nuevo.

> **En la práctica.** Cuando un técnico o un agente ve una ONT «activa» que no entrega un servicio, la primera pregunta útil es **qué modelo y qué versión de firmware tiene**, y si esa combinación está en la matriz de compatibilidad con esa OLT. Si no está, el problema no se resuelve reiniciando: se resuelve cambiando la ONT por un modelo aprobado o actualizando el firmware a la versión aprobada. Y un consejo para ventas: si un cliente quiere usar su propia ONT, comprada por su cuenta, la respuesta honesta es que puede funcionar a medias o no funcionar, aunque diga GPON en la caja.

Volvamos a la reunión de Fibra Ejemplo. La decisión fue mandar a homologar la segunda marca, con todos los servicios del catálogo, y pedirle al fabricante nuevo una certificación BBF.247 y una versión de firmware probada contra la OLT de la central Norte antes de seguir hablando de precio. Las primeras 300 ONT de la segunda etapa serán de la marca de siempre; las siguientes, si la prueba sale bien, de las dos.

La idea con la que cierra este capítulo es la que debería estar en cada licitación: **que dos equipos digan el mismo estándar no basta: se prueba la pareja antes de instalar miles.**

### Pruébate

- **¿Por qué una ONT GPON no funciona en un puerto XGS-PON?**
  Respuesta: Porque usan colores de luz distintos (GPON baja en 1490 y sube en 1310 nm; XGS-PON, en 1577 y 1270 nm), otra velocidad y otra norma: la ONT no oye la luz del puerto ni el puerto la oye a ella.
- **¿Qué es un puerto combo y para qué lo usa un operador?**
  Respuesta: Un puerto de OLT con un láser GPON y uno XGS-PON en el mismo módulo, que atiende a las ONT de las dos variantes en la misma fibra. Sirve para pasar un barrio a XGS-PON sin cambiar todas las ONT a la vez.
- **Una ONT de otra marca aparece en la lista de equipos nuevos de la OLT. ¿Qué capas de la norma ya funcionaron y cuál falta probar?**
  Respuesta: Funcionaron la física y la de convergencia: la ONT oyó la luz y se presentó con su número de serie. Falta la de gestión: que la OLT pueda configurarla por OMCI con las piezas que usa para cada servicio.
- **¿Por qué una ONT puede quedar «activa» y sin teléfono?**
  Respuesta: Porque la activación la fija la norma, pero la configuración de la voz puede usar piezas opcionales o propias de la marca de la OLT que la ONT no conoce. La ONT rechaza esa parte y el resto funciona.
- **¿Por qué se homologa un modelo con una versión de firmware concreta y no solo el modelo?**
  Respuesta: Porque el comportamiento de la ONT, incluidas las piezas de OMCI que conoce, depende de su firmware. Otra versión del mismo modelo puede comportarse distinto.
- **Da una ventaja y un costo de tener dos marcas de ONT.**
  Respuesta: Ventaja: mejor precio por competencia y menos riesgo de abastecimiento o de una falla que afecte a toda la red. Costo: hay que homologar cada modelo, mantener la matriz de compatibilidad y capacitar a atención y campo en las dos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un MIB y por qué la OLT le pide a la ONT que se lo «suba» antes de configurarla?
   Pista: busca «OMCI MIB upload».
2. ¿Qué es OpenOMCI y qué intenta resolver el proyecto VOLTHA con las ONT de distintas marcas?
   Pista: busca «VOLTHA OpenOMCI».
3. ¿Qué es una «ONU de terceros» (*third-party ONU*) y cómo la tratan los modos de interoperabilidad de algunas OLT?
   Pista: busca «OLT interoperability mode third party ONU».
4. ¿Qué es un *plugfest* y quién los organiza en la industria de banda ancha?
   Pista: busca «Broadband Forum plugfest».
5. ¿Qué diferencia hay entre la conformidad (*conformance*) y la interoperabilidad (*interoperability*) en una prueba de equipos?
   Pista: busca «conformance testing vs interoperability testing».

### Para saber más

- [GPON, XGS-PON y la familia PON, capítulo 2 del curso GPON](https://aaramirez.github.io/gpon/02-los-estandares.html) · lectura
- [Recomendación UIT-T G.988: OMCI (inglés)](https://www.itu.int/rec/T-REC-G.988) · norma
- [Programa de certificación BBF.247 de ONT (Broadband Forum, inglés)](https://www.broadband-forum.org/testing-and-certification-programs/bbf-247-gpon-onu-certification) · referencia
- [TR-255: plan de pruebas de interoperabilidad GPON (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-255-1-0-0.pdf) · norma
- [Varias marcas, un modelo, capítulo 6 de Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/06-varias-marcas-un-modelo.html) · lectura
