---
titulo: "Tabla de contenido"
curso: "ONT: el equipo en casa del cliente"
url: https://aaramirez.github.io/ont/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/temario.html.

## Parte 1 · El equipo

Qué es una ONT, qué formas tiene y qué hay detrás de sus puertos y sus luces.

### 01. Qué es una ONT: donde termina la fibra

El equipo que convierte la luz en Internet, voz y TV, por qué a veces se llama ONU y en qué se diferencia del router.

- El mapa en un minuto: la ONT al final de la PON (resumen de «Cómo funciona un telco», capítulo 19)
- La analogía del traductor en la puerta: habla luz hacia la calle y cable o Wi-Fi hacia la casa
- ONT y ONU: dos nombres para casi lo mismo
- Solo puente o también router: la ONT simple y la que hace todo
- Otras formas: ONT con TV por cable, ONT para edificios y la ONT en un módulo SFP
- Lo que hace la ONT y lo que no: la luz viene de la OLT, la sesión del BNG y la configuración remota del ACS

**Laboratorios**

- Elige la ONT: marca qué necesita la casa (Wi-Fi, teléfono, TV, varios pisos, un router propio) y mira qué tipo de ONT conviene

**Lo que te llevas:** La ONT es la frontera entre la red del operador y la casa del cliente: de la puerta para afuera habla luz, para adentro habla Ethernet y Wi-Fi.

### 02. La ONT por dentro: puertos, luces y piezas

El puerto de fibra, los puertos de red y de teléfono, la fuente y las luces que cuentan qué está pasando.

- El puerto óptico y su conector verde (APC)
- Puertos LAN, puerto de teléfono, USB y salida de TV
- La fuente de energía y por qué sin luz en casa no hay servicio
- Las luces: encendido, PON, LOS, Internet, Wi-Fi y teléfono
- El chip óptico, el procesador y la radio Wi-Fi
- Lo que nunca hay que hacer: doblar la acometida o desconectar la fibra

**Laboratorios**

- Las luces de la ONT: enciende y apaga cada luz y mira qué significa cada combinación y qué tramo apunta

**Lo que te llevas:** Las luces de la ONT son el primer diagnóstico: dicen si el problema está en la fibra, en la sesión o en la casa.

### 03. Una ONT para cada red: variantes, marcas e interoperabilidad

Por qué una ONT GPON no sirve en un puerto XGS-PON, y por qué dos equipos del mismo estándar y distinta marca no siempre se entienden.

- La variante tiene que coincidir: GPON, XGS-PON y combo (el estándar a fondo está en «GPON»)
- Mismo estándar, distinta marca: dónde aparecen las diferencias
- Interoperabilidad: la ONT de una marca en la OLT de otra
- Homologar un modelo antes de comprar miles
- Comprar una marca o varias: precio, riesgo y soporte

**Laboratorios**

- ¿Se entienden?: combina ONT y OLT de distintas variantes y marcas y mira cuáles se activan, cuáles se activan a medias y cuáles no

**Lo que te llevas:** Que dos equipos digan el mismo estándar no basta: se prueba la pareja antes de instalar miles.

## Parte 2 · Activación y autenticación

Cómo una ONT nueva se presenta ante la red, demuestra quién es y recibe su configuración desde la OLT.

### 04. La activación: de la caja cerrada al equipo en línea

Los estados por los que pasa una ONT desde que se enciende hasta que queda lista, y en cuál se queda cuando algo falla.

- La analogía del primer día de trabajo: llegar, presentarse, recibir el carné y el escritorio
- Los estados de la ONT, de O1 a O5, en palabras simples
- Escuchar la luz y sincronizarse
- Presentarse con el número de serie
- Recibir su identificador; la medición de la distancia (ranging) está en «GPON»
- Dónde se queda atascada: sin luz, sin respuesta o sin autorización

**Laboratorios**

- Activa la ONT paso a paso: enciende una ONT nueva y avanza estado por estado, mirando los mensajes con la OLT; luego quítale la luz o la autorización y mira dónde se detiene

**Lo que te llevas:** Una ONT pasa por estados fijos antes de dar servicio; saber en cuál se quedó dice qué está fallando.

### 05. La autenticación: número de serie, contraseña y LOID

Cómo demuestra la ONT que es la que se vendió para esa casa, y qué método conviene según cómo trabaja el operador.

- Por qué autenticar: que nadie conecte un equipo ajeno a la red
- Por número de serie: simple, pero atado al equipo
- Por contraseña de la ONT
- Por LOID: una identidad de la línea que el técnico escribe en el equipo
- Métodos combinados y cuál elegir
- El número de serie que no coincide: la falla de instalación más común
- Clonación y robo de equipos: qué protege cada método

**Laboratorios**

- Elige el método: autentica con número de serie, contraseña o LOID, y luego reemplaza la ONT por una dañada y mira qué hay que cambiar en cada caso
- El serial equivocado: carga mal un número de serie en la orden y mira qué ven el técnico, la OLT y el cliente

**Lo que te llevas:** Autenticar por equipo es simple; autenticar por línea hace que cambiar el equipo no obligue a cambiar el sistema.

### 06. OMCI: cómo la OLT configura la ONT por dentro de la fibra

El canal de gestión que viaja por la misma fibra, sin IP, y el catálogo de piezas con el que la OLT arma los servicios dentro de la ONT.

- La analogía del manual de armado: la OLT le dice a la ONT qué piezas crear y cómo unirlas
- Un canal de gestión dentro de la PON, sin dirección IP
- Las entidades gestionadas (G.988): el catálogo de piezas de la ONT
- Armar un servicio: puerto, canal, VLAN y perfil unidos por OMCI
- Lo que pasa cuando la ONT no entiende una pieza: el origen de los problemas entre marcas
- OMCI frente a TR-069: la parte óptica y la VLAN aquí, el Wi-Fi y el firmware en «Gestión remota de equipos»

**Laboratorios**

- Árbol OMCI: recorre las entidades de una ONT de ejemplo y mira cómo se unen el puerto LAN, el canal y la VLAN del servicio de Internet
- La pieza que falta: borra una entidad del servicio y mira qué deja de funcionar

**Lo que te llevas:** La OLT no le manda a la ONT una configuración de texto: le manda piezas y conexiones de un catálogo que los dos conocen.

## Parte 3 · Los servicios en la casa

Internet, voz, TV, Wi-Fi y la red local: lo que la ONT entrega dentro de la casa.

### 07. Internet, voz y TV: los servicios que entrega la ONT

Cómo la ONT separa en canales cada servicio y qué conexión abre para cada uno.

- Una conexión por servicio dentro de la ONT: Internet, voz, TV y gestión
- Internet: la ONT abre la sesión PPPoE o pide dirección por IPoE (lo que pasa del otro lado está en «BNG»)
- Voz: el puerto de teléfono y el cliente SIP de la ONT
- TV: el decodificador, la VLAN de TV y la salida de RF
- Puente o router: qué cambia para cada servicio
- Cuando un servicio anda y otro no

**Laboratorios**

- Dentro de la ONT: sigue el tráfico de Internet, voz y TV desde la fibra hasta cada puerto y apaga un canal para ver qué servicio cae

**Lo que te llevas:** Cada servicio tiene su propia conexión dentro de la ONT; por eso puede fallar el teléfono y seguir andando Internet.

### 08. El Wi-Fi de la ONT: bandas, canales y por qué no llegan los megas

La radio de la ONT, lo que limita su velocidad real y cómo ubicarla y configurarla para que el plan se note.

- Wi-Fi 5, 6, 6E y 7: qué cambia en la práctica
- 2,4 GHz, 5 GHz y 6 GHz: alcance frente a velocidad
- Canales, ancho de canal e interferencia de los vecinos
- Paredes, pisos y dónde se instala la ONT
- El plan de 500 Mbps y el celular de hace cinco años
- Repetidores y mallas
- Gestionar el Wi-Fi a distancia es tema de «Gestión remota de equipos»

**Laboratorios**

- Plano de la casa: ubica la ONT, agrega paredes y un repetidor, y mira la señal y la velocidad real en cada habitación
- ¿Por qué no llegan los 500?: combina banda, ancho de canal, distancia y equipo del cliente, y mira la velocidad que obtiene

**Lo que te llevas:** El plan llega a la ONT; lo que se pierde después casi siempre se pierde en el aire de la casa.

### 09. La red de la casa: direcciones, NAT, puertos e IPv6

Lo que la ONT hace como router: reparte direcciones, traduce hacia afuera y decide qué puede entrar desde Internet.

- DHCP de la casa: la ONT reparte direcciones a cada equipo
- NAT en la ONT (lo básico está en «Cómo funciona un telco», capítulo 5)
- Abrir puertos, DMZ y UPnP: cámaras, juegos y acceso remoto
- Doble NAT: la ONT y un router propio del cliente
- IPv6 en la casa
- El CGNAT del operador está en «BNG»

**Laboratorios**

- Abre la puerta: configura un reenvío de puertos para una cámara y mira si llega una conexión desde afuera con NAT simple, doble NAT y CGNAT

**Lo que te llevas:** La ONT router es la puerta de la casa: reparte direcciones adentro y decide qué entra desde afuera.

## Parte 4 · Diagnóstico desde la casa

Luces, potencias y preguntas bien hechas: resolver por teléfono lo que no necesita visita y mandar al técnico correcto cuando sí.

### 10. La luz que llega: potencia óptica y alarmas de la ONT

Leer la potencia que recibe la ONT, saber si está en rango y entender las alarmas que manda cuando se queda sin luz o sin energía.

- Potencia recibida y potencia enviada: los dos números que importan
- El rango de una ONT GPON clase B+: de −8 a −27 dBm (UIT-T G.984.2)
- Muy poca luz, demasiada luz y luz que sube y baja
- La luz LOS roja: sin señal en la fibra
- El último aviso: la ONT avisa que se queda sin energía antes de apagarse
- De la ONT hacia la calle: cuándo el problema es de planta (en «GPON»)

**Laboratorios**

- Semáforo de potencia: mueve la potencia recibida y mira cuándo la ONT anda bien, anda con errores o se cae
- ¿Luz o fibra?: mira las alarmas de varias ONT y decide si se cortó la fibra o se fue la electricidad en la zona

**Lo que te llevas:** Si la potencia está en rango, el problema no es la fibra; si no lo está, ningún reinicio lo arregla.

### 11. Diagnosticar desde la casa: el guion de la llamada

El orden en que se revisa una falla con el cliente al teléfono, de la fibra al Wi-Fi, y qué se resuelve sin visita.

- El orden: energía, luz, sesión, red de la casa y Wi-Fi
- Qué pedirle al cliente: las luces, un reinicio bien hecho y una prueba por cable
- La página de la ONT y la app del operador: lo que muestran
- Lo que se ve desde los sistemas del operador sin molestar al cliente
- Cuándo mandar al técnico y qué decirle
- El proceso completo de «no tengo Internet» está en «Cómo funciona un telco», capítulo 42

**Laboratorios**

- Árbol de diagnóstico: atiende a cinco clientes, haz las preguntas en el orden que elijas y mira cuántos resuelves sin visita y cuánto dura cada llamada
- Reinicio o visita: con las luces y la potencia de cada caso, decide qué hacer y mira el costo de cada decisión

**Lo que te llevas:** Revisar de la fibra hacia el Wi-Fi, en orden, y no mandar un técnico a lo que se resuelve con una pregunta.

### 12. La vida de una ONT: instalación, reemplazo, recuperación y reúso

Qué pasa con el equipo desde que sale del almacén hasta que vuelve: instalación, cambios, robos, bajas y reacondicionamiento.

- Del almacén a la casa: inventario y número de serie
- Una instalación bien hecha: potencia medida, equipo bien ubicado y cliente explicado
- Reemplazar una ONT dañada sin perder el servicio del cliente
- Volver a valores de fábrica: cuándo sí y cuándo no
- Bajas: recuperar el equipo, borrar los datos del cliente y reacondicionarlo
- Actualizar el firmware de miles de ONT es tema de «Gestión remota de equipos»

**Laboratorios**

- La vida de un equipo: recorre los eventos de una ONT durante cinco años y mira qué sistema y qué área actúa en cada uno
- Recuperar o dar por perdida: mueve la tasa de recuperación y el costo del equipo, y mira cuánto se ahorra en un año

**Lo que te llevas:** La ONT es un activo del operador: se sigue por su número de serie desde el almacén hasta que vuelve a él.
