---
titulo: "Diagnosticar desde la casa: el guion de la llamada"
curso: "ONT: el equipo en casa del cliente"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diagnosticar desde la casa: el guion de la llamada

*La mayoría de las fallas que el cliente reporta se resuelven sin que nadie vaya a su casa, si se pregunta en el orden correcto. Este capítulo arma el guion de la llamada desde la ONT: de la energía a la luz, de la luz a la sesión, de la sesión a la red de la casa y al Wi-Fi, y cuándo, por fin, mandar al técnico.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html.

Es lunes, y Lucía, la agente de atención de Fibra Ejemplo que en el capítulo 2 resolvió la luz roja de Carmen, tiene una cola de cinco llamadas que empiezan casi igual. «No tengo Internet.» «El Internet anda pésimo.» «Se me corta.» «El módem está muerto.» «Desde ayer no me anda nada.» Cinco frases parecidas que esconden cinco causas distintas: un cable de la calle arrancado por un camión, una factura vencida, un Wi-Fi que no llega al cuarto del fondo, un enchufe apagado y un conector que se ensucia de a poco.

Lucía podría mandar un técnico a las cinco casas. Sería lo más rápido para ella y lo más caro para todos: cinco visitas, cinco clientes esperando un día entero, y al menos tres técnicos que llegarían a una casa donde no hay nada que reparar en la fibra. O podría pedirle a todos que reinicien el equipo, que es lo que el cliente ya hizo antes de llamar.

Hay un camino mejor: **preguntar en orden**. Este capítulo arma ese orden desde la ONT: qué se revisa primero, qué se le pide al cliente, qué se mira en los sistemas sin molestarlo y cuándo, por fin, vale la pena una visita. El proceso completo de atención, con todos los sistemas del operador, está en el capítulo 42 de «Cómo funciona un telco»; aquí se ve desde la cajita de la pared.

## El orden: energía, luz, sesión, red de la casa y Wi-Fi

> **Imagínalo así.** Piensa en la ducha que no da agua. El plomero con oficio no desarma la ducha primero: pregunta si hay agua en la cocina, después si la llave de paso de la casa está abierta, después si el calentador funciona, y recién al final mira la regadera. Cada pregunta descarta media casa. Empezar por la regadera puede ser lo más vistoso, pero si el problema era la llave de paso, todo ese trabajo fue en vano.

La falla de una conexión de fibra se busca igual, siguiendo el camino del servicio desde la calle hacia adentro. Cada tramo depende del anterior: si un tramo falla, todos los que vienen después fallan con él, y revisarlos es perder tiempo.

1. **Energía.** ¿La ONT está encendida? Sin energía no hay nada más que revisar.
2. **Luz.** ¿Le llega la luz de la OLT, en rango y sin alarmas? Es el capítulo 10.
3. **Sesión.** ¿La ONT abrió su conexión a Internet con el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo del operador que reconoce al cliente y le da su dirección? ¿La cuenta está al día?
4. **Red de la casa.** ¿Los equipos de la casa reciben dirección de la ONT y navegan por cable?
5. **Wi-Fi.** ¿La señal inalámbrica llega bien a donde está el cliente, con la banda y la velocidad que su equipo puede usar?

*Diagrama: **El guion de la llamada.** Cinco preguntas en fila, de arriba abajo, cada una con su color de capa: energía y luz en naranja (capa física), sesión en azul (capa de red), red de la casa en verde azulado y Wi-Fi en rosa. Cada pregunta tiene dos salidas: si la respuesta es «sí», la flecha baja a la siguiente pregunta; si es «no», sale hacia la derecha a una acción concreta: revisar el enchufe y la fuente, mirar la fibra o mandar al técnico, derivar a cobranza o reiniciar la sesión, revisar la configuración o el cable, o ubicar mejor la ONT y cambiar de banda. A la izquierda, quién responde cada pregunta: el cliente con las luces, la OLT, el BNG, la ONT y el ACS. Debajo, el tiempo típico de cada paso: los primeros tres se responden en menos de un minuto desde los sistemas.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-1))

¿Por qué ese orden y no otro? Por tres razones que se refuerzan.

**Va de lo que más cosas tumba a lo que menos.** Un corte de energía o de luz deja a la casa sin nada; un problema de Wi-Fi deja sin servicio a un cuarto. Si la luz falla, el Wi-Fi puede tener todas las rayitas y no servir de nada.

**Va de lo que no se arregla por teléfono a lo que sí.** Una fibra cortada necesita un técnico; un Wi-Fi mal ubicado, una buena explicación. Saber pronto que hace falta un técnico ahorra veinte minutos de pruebas inútiles con el cliente.

**Las primeras preguntas se responden sin el cliente.** La energía, la luz y la sesión se ven en los sistemas del operador en segundos: la OLT sabe si la ONT está en línea, con qué potencia y por qué cayó la última vez; el BNG sabe si hay sesión. Las últimas, en cambio, necesitan al cliente frente a sus equipos. Por eso un buen guion empieza mirando la pantalla, no pidiendo cosas.

Hay un error frecuente que este orden evita: **empezar por el reinicio**. Reiniciar es lo que todos hacen, y a veces funciona, pero borra pistas. Una ONT que se reinicia pierde su registro de errores reciente, vuelve a activarse y, si la falla era intermitente, puede quedar bien justo durante la llamada y volver a fallar a la noche. Mirar primero y reiniciar después, si hace falta, cuesta un minuto más y ahorra una segunda llamada.

| Paso | Qué se pregunta | Quién lo sabe | Si falla, ¿se resuelve sin visita? |
|---|---|---|---|
| Energía | ¿Está encendida? | La OLT (último aliento) y el cliente | Casi siempre: enchufe, regleta o fuente de repuesto |
| Luz | ¿Llega en rango? | La OLT y la ONT | Rara vez: salvo un latiguillo pisado, hace falta un técnico |
| Sesión | ¿Hay conexión con el BNG? | El BNG y la cuenta del cliente | Casi siempre: pago, clave de la sesión o reinicio |
| Red de la casa | ¿Navega por cable? | La ONT y el cliente | Casi siempre: configuración, cable o equipo del cliente |
| Wi-Fi | ¿Llega bien la señal? | El ACS y el cliente | Casi siempre: ubicación, banda, canal o un punto de acceso más |

## Qué pedirle al cliente: las luces, un reinicio bien hecho y una prueba por cable

Cuando los sistemas no alcanzan, hay que pedirle algo al cliente. El cliente no es técnico, está molesto y casi siempre ya hizo algo por su cuenta. Lo que se le pide tiene que ser poco, claro y en el orden correcto. Son tres cosas.

### Las luces, dichas en su idioma

La pregunta «¿cómo está la luz PON?» no sirve: el cliente no sabe cuál es, y muchas ONT ni siquiera la rotulan igual. Funciona mejor pedirle que describa lo que ve, luz por luz, con lo que dice al lado: «¿qué luces están prendidas y de qué color?, ¿alguna parpadea?, ¿hay alguna roja?». El agente traduce. El capítulo 2 tiene la tabla de las luces y su significado; para el guion basta con tres lecturas:

- **Ninguna luz**: no hay energía. Se revisan el enchufe, la regleta y la fuente, en ese orden. Si la ONT se enchufa en otro tomacorriente que sí funciona y sigue apagada, la fuente o la ONT están dañadas.
- **Una luz roja (LOS)**: no llega la luz de la fibra. Se pregunta si se movió algo, se le pide al cliente que mire el cable delgado de la pared a la ONT, sin desconectarlo, y si no se ve nada raro, es una visita (capítulo 10).
- **Las luces de la fibra bien, pero la de Internet apagada**: el problema está en la sesión. Se mira la cuenta y el BNG antes de pedir nada más.

### Un reinicio bien hecho

Si después de mirar la pantalla el reinicio tiene sentido (por ejemplo, la ONT está en línea pero no abre la sesión, o la página de la ONT no responde), hay que pedirlo bien, porque **hay un reinicio que arregla y otro que rompe**.

El que arregla es **desenchufar la ONT de la corriente**, esperar unos treinta segundos para que se descarguen sus condensadores y vuelva a arrancar desde cero, y enchufarla otra vez. Después hay que esperar, y aquí es donde más se falla: la ONT necesita **dos o tres minutos** para arrancar su programa interno, escuchar la luz, activarse con la OLT, recibir su configuración, abrir la sesión con el BNG y encender el Wi-Fi. Si el cliente prueba el celular a los cuarenta segundos, va a decir que «sigue igual».

El que rompe es **el botón de atrás**. Casi todas las ONT tienen un orificio rotulado *Reset* que, apretado con un clip durante varios segundos, devuelve el equipo a **valores de fábrica** (*factory defaults*): borra el nombre y la clave del Wi-Fi, y en algunos equipos también la identidad con que la ONT se presenta ante la OLT o la clave de su sesión. El cliente cree que «reinició más fuerte» y lo que hizo fue dejar el equipo como salió de la caja. El capítulo 12 explica cuándo conviene volver a fábrica; en una llamada de soporte, casi nunca.

Y hay un tercer reinicio que no hay que pedir nunca: **desconectar la fibra**. No acelera nada, ensucia el conector y es la forma más rápida de convertir una falla de sesión en una falla de luz.

*Diagrama: **Qué pasa durante un reinicio bien hecho.** Cinco participantes: el cliente, la ONT, la OLT, el BNG y el ACS; el tiempo corre hacia abajo con una escala en segundos a la izquierda. En 0 s el cliente desenchufa la ONT y espera unos 30. Al enchufarla, la ONT arranca su programa interno (unos 30 a 60 s más), escucha la luz y se activa con la OLT, que le manda su configuración por OMCI (verde). Luego abre la sesión con el BNG (azul) y, con la sesión abierta, llama al ACS con el evento de arranque (rosa) y enciende el Wi-Fi. A la derecha, una barra con el reloj acumulado: el servicio vuelve recién a los dos o tres minutos. Abajo, en gris, los dos reinicios que no hay que pedir: el botón Reset, que vuelve a fábrica, y desconectar la fibra.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-2))

### Una prueba por cable

Cuando la luz y la sesión están bien y el cliente igual dice que «anda lento», la pregunta que separa todo es: **¿y por cable?** Si una computadora conectada con un cable de red a la ONT navega a la velocidad del plan, el servicio del operador está entregando lo que vende, y el problema está en el aire de la casa: el Wi-Fi, la distancia, las paredes, el celular viejo. El capítulo 8 explica por qué un plan de 500 Mbps casi nunca llega entero por Wi-Fi.

La prueba por cable tiene sus trampas, y conviene conocerlas antes de sacar conclusiones:

- **El puerto y el cable importan.** Un cable viejo o un puerto que negocia a 100 Mbps, en vez de a 1 Gbps, limita la prueba a menos de 100 Mbps aunque todo lo demás esté perfecto.
- **La computadora importa.** Una laptop con un adaptador lento o con muchos programas descargando cosas en segundo plano mide menos.
- **El sitio de la prueba importa.** Una medición contra un servidor lejano o saturado da menos que la capacidad real.

Por eso la prueba que más vale es la que hace **la propia ONT**: muchas ONT pueden medir la velocidad hacia un servidor del operador por orden del ACS, sin pasar por el Wi-Fi ni por la computadora del cliente. Ese diagnóstico remoto es tema del capítulo [Diagnósticos remotos](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html) del curso «Gestión remota de equipos».

### Práctica (en la terminal): ¿A qué velocidad está conectada tu computadora?

Antes de culpar al plan, mira a qué velocidad negocia tu computadora con la ONT o el router, por cable y por Wi-Fi. Solo se lee: no cambia nada.

```
# Windows (PowerShell)
Get-NetAdapter | Format-Table Name, Status, LinkSpeed
netsh wlan show interfaces

# macOS
networksetup -listallhardwareports
ifconfig en0 | grep media

# Linux
ip -br link
nmcli device wifi list
```

1. En Windows, la primera línea muestra cada adaptador con su velocidad de enlace (`LinkSpeed`): un adaptador cableado conectado debería decir `1 Gbps`. La segunda, si estás por Wi-Fi, muestra la banda, el canal, la señal en porcentaje y la velocidad de recepción y transmisión.
2. En macOS, busca cuál es tu puerto de red (`en0`, `en1`…) con la primera línea y mira su velocidad en la línea `media`; para el Wi-Fi, mantén apretada la tecla Opción y haz clic en el ícono de Wi-Fi: verás la velocidad de transmisión (*Tx Rate*).
3. En Linux, `ip -br link` lista las interfaces y si están arriba; `nmcli` muestra las redes Wi-Fi con su señal y su velocidad (la que tiene un asterisco es la tuya).
4. Si puedes, conecta un cable de red y compara.

**Qué observar:** la velocidad de enlace es un techo: si tu cable negocia a `100 Mbps`, ninguna prueba va a pasar de unos 94 Mbps aunque tengas un plan de 500; es la prueba por cable con trampa de este capítulo. Por Wi-Fi, la velocidad que negocia tu equipo cambia con la distancia y las paredes, y la que obtienes de verdad suele ser bastante menor que la que dice el enlace. Si tu computadora no tiene puerto de red, eso también explica por qué la prueba por cable a veces no se puede hacer en la llamada.

## La página de la ONT y la app del operador: lo que muestran

El cliente tiene dos ventanas para mirar su ONT por su cuenta. Las dos sirven en la llamada, siempre que se usen para **mirar** y no para tocar.

### La página de la ONT

Casi todas las ONT con router tienen una **interfaz web** (*web interface*), una página que se abre en el navegador escribiendo la dirección de la **puerta de enlace** (*default gateway*) de la casa, por lo general algo como `192.168.1.1`. Pide un usuario y una clave que vienen en la etiqueta del equipo o que el operador administra. Los nombres cambian con cada fabricante, pero casi todas muestran las mismas secciones:

- **Estado PON u óptico**: si la ONT está activada (muchas dicen «O5» o «en operación», el estado final de la activación del capítulo 4), la potencia recibida y la enviada, y a veces la temperatura del módulo.
- **Estado de Internet o WAN** (*Wide Area Network*, red de área amplia, el lado del operador): si la sesión está conectada, qué dirección recibió y desde cuándo.
- **Red local o LAN** (*Local Area Network*, red de área local, el lado de la casa): qué equipos están conectados, por cable o por Wi-Fi, y qué dirección les dio.
- **Wi-Fi**: el nombre de la red, la banda, el canal y la cantidad de equipos conectados.

En la llamada, la página sirve para confirmar lo que el agente ya ve desde los sistemas y para lo que los sistemas no ven: qué dispositivos de la casa están conectados y con qué señal. Lo que no conviene es guiar al cliente a cambiar cosas desde ahí: un canal mal elegido o una opción de seguridad desactivada por error se convierten en la próxima llamada. Si hay que cambiar algo del Wi-Fi, lo hace el operador desde el ACS.

Una regla de seguridad que atención debe tener grabada: **el agente nunca pide la clave de administración de la ONT ni la del Wi-Fi.** Si la necesita, ya la tiene en sus sistemas; si no la tiene, no debería tenerla. Muchos fraudes empiezan con una llamada que dice ser «del soporte del operador» y pide justamente esa clave.

### La app del operador

Muchos operadores dan a sus clientes una aplicación para el celular que muestra el estado del servicio y permite algunas acciones guiadas: ver si la ONT está en línea, reiniciarla a distancia, cambiar el nombre o la clave del Wi-Fi, ver qué equipos están conectados y medir la velocidad desde la propia ONT. Por debajo, casi todo lo que hace la app pasa por el ACS: la app le pide al sistema del operador, y el sistema le da la orden a la ONT. El capítulo 41 de «Cómo funciona un telco», [Autogestión del Wi-Fi y actualizaciones de firmware](https://aaramirez.github.io/telco/41-autogestion-del-wi-fi-y-actualizaciones-de-firmware.html), cuenta ese flujo.

Para el guion, la app tiene una ventaja enorme: **el cliente puede resolver solo** lo más común, y cuando llama, el agente puede guiarlo por pantallas que ya conoce. Y tiene un límite: si la ONT no tiene luz o no tiene sesión, la app no llega a ella, y lo único que puede mostrar es «tu equipo no está conectado».

### Práctica (en el navegador): Mira, sin tocar, la página de tu ONT o tu router

Vas a abrir la página de estado del equipo que te da Internet. **Solo vas a mirar**: no cambies ninguna opción ni guardes nada. Si la página pide una clave que no conoces, no intentes adivinarla: la práctica termina ahí.

1. Busca la dirección de tu puerta de enlace (en Windows, `ipconfig` en la terminal; en macOS y Linux, el primer salto de `traceroute`, como en el capítulo 1) y escríbela en la barra del navegador, por ejemplo `http://192.168.1.1`.
2. Si la clave de administración está en la etiqueta del equipo y el equipo es tuyo, entra. Si el operador administra el equipo, puede que solo veas una página de estado sin clave.
3. Busca una sección llamada *Status*, *Estado*, *PON*, *Optical* o *WAN*. Anota la potencia recibida si aparece, el estado de la conexión a Internet y desde cuándo está conectada.
4. Busca la lista de equipos conectados y cuenta cuántos están por cable y cuántos por Wi-Fi.
5. Cierra sesión con el botón *Logout* o *Salir*.

**Qué observar:** si tu equipo es una ONT router, verás la parte óptica (potencia y estado) junto a la de Internet: compara la potencia con la ventana de −8 a −27 dBm del capítulo 10. Si tu equipo es un router conectado a una ONT aparte, o tu servicio no es de fibra, no habrá sección óptica: es la frontera entre equipos del capítulo 1. La hora de conexión de la WAN te dice cuándo se abrió la sesión por última vez; si coincide con un corte que notaste, ahí quedó registrado. Cada fabricante dibuja su página distinto: lo importante es reconocer las mismas cuatro secciones.

## Lo que se ve desde los sistemas del operador sin molestar al cliente

La mejor llamada es la que empieza con el agente sabiendo ya casi todo. Para eso, la pantalla de atención junta lo que saben tres sistemas que el cliente nunca ve:

- **El gestor de la OLT** sabe si la ONT está en línea, con qué potencia recibe y emite, cuántas veces se cayó en los últimos días y con qué causa (último aliento, LOS u otra), y cómo están las vecinas de la misma caja. Es lo que vigila el curso [OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html).
- **El BNG y su servidor de autenticación** saben si hay sesión abierta, desde cuándo, con qué dirección y con qué plan, y si la cuenta está suspendida o limitada a un portal de pago. Es tema del curso [BNG](https://aaramirez.github.io/bng/temario.html).
- **El ACS** sabe cuándo llamó la ONT por última vez, con qué firmware, qué equipos tiene conectados al Wi-Fi y con qué señal, y puede pedirle a la ONT pruebas a distancia: un ping, una prueba de velocidad, un escaneo de los canales de Wi-Fi vecinos. Es el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

Y hay un cuarto sistema que se mira antes que todos: **las fallas abiertas**. Si el NOC ya sabe que se cortó la fibra de la troncal de Las Acacias, el agente no tiene que diagnosticar nada: asocia la llamada a la falla general, le dice al cliente lo que se sabe y cuelga en un minuto.

*Diagrama: **Quién ve qué.** Tres franjas. A la izquierda, la casa: el cliente ve las luces de la ONT, su página de estado y la app. En el medio, la red del operador: la OLT (en línea, potencias, causa de la última caída, vecinas), el BNG (sesión, dirección, plan, suspensión) y el ACS (última llamada, firmware, Wi-Fi, pruebas a distancia). A la derecha, los sistemas del negocio: la cuenta y la facturación, las fallas abiertas del NOC y la pantalla del agente, que junta todo en un resumen. Las flechas muestran de dónde saca cada dato la pantalla del agente. Las líneas punteadas son lo que solo el cliente puede contar: lo que pasó en la casa (un mueble movido, un corte de luz, una visita del electricista).* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-3))

En los operadores más ordenados, una sola consulta lanza las preguntas a todos esos sistemas a la vez y devuelve un resumen con la causa probable. El capítulo 42 de «Cómo funciona un telco» llama **orquestador** a ese programa. Pero aunque la pantalla no lo haga sola, el orden es el mismo: primero la falla general, después la OLT, después el BNG, después el ACS, y recién entonces el cliente.

Con eso a la mano, prueba atender la cola de Lucía. Elige qué preguntar y en qué orden: cada pregunta cuesta minutos de llamada, y cada visita innecesaria, mucho más.

> **Laboratorio interactivo: Árbol de diagnóstico**
>
> Atiende a cinco clientes de Las Acacias. En cada llamada, elige qué mirar o qué pedir, en el orden que quieras: las fallas abiertas, la OLT, la sesión, las luces, un reinicio, una prueba por cable o el Wi-Fi desde el ACS. Cada paso suma minutos y muestra lo que encontraste. Cuando creas saber qué pasa, elige la acción. Al final verás cuántos resolviste sin visita, cuántas visitas fueron necesarias y cuánto duró cada llamada.
>
> Se usa en la página: https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-lab-1

## Cuándo mandar al técnico y qué decirle

Una visita técnica es cara: el traslado, el tiempo del técnico, la espera del cliente, que tiene que estar en casa, y una ventana de horario que muchas veces es de medio día. Una visita **improductiva**, la que llega y no encuentra nada que reparar en la red, es la más cara de todas, porque además deja al cliente sin solución y genera otra llamada.

La regla es simple de decir: **se manda un técnico cuando la falla está en algo físico que el cliente no puede tocar.** En la práctica, son estos casos:

- **LOS que no se resuelve** después de revisar el latiguillo visible, con las vecinas bien: el daño está en la acometida, la roseta o la caja.
- **Potencia fuera de rango o degradándose**, aunque el cliente todavía navegue: un conector sucio o una curva que solo se arregla en sitio.
- **Caídas repetidas con LOS** en la historia de la OLT, aunque en este momento todo se vea bien.
- **ONT dañada**: no enciende con una fuente que funciona, o se cuelga una y otra vez con la luz en rango. Aquí a veces no hace falta un técnico, sino un cambio de equipo que el cliente puede retirar en una tienda; el capítulo 12 cuenta cómo se reemplaza.
- **Cableado de la casa**: el cliente necesita un punto de red en otro cuarto o un punto de acceso Wi-Fi adicional, si el operador lo ofrece.

Y estos casos, en cambio, no justifican una visita: un último aliento por un enchufe apagado, una cuenta suspendida, una sesión que no abre por una clave mal cargada, un Wi-Fi que no llega al fondo de la casa con todo lo demás en orden, o una falla masiva ya abierta.

> **Laboratorio interactivo: Reinicio o visita**
>
> Hay ocho llamadas con las luces de la ONT y la potencia que muestra la OLT. Para cada una, decide: pedir un reinicio, resolver por teléfono, mandar un técnico, derivar a cobranza o asociar a una falla abierta. Mueve el costo de una visita y el de una llamada repetida, y mira cuánto cuestan tus decisiones frente a las mejores posibles.
>
> Los costos son unidades de ejemplo, no precios reales. Una decisión equivocada cuesta lo que se hizo, más una llamada repetida, más lo que había que hacer.
>
> Se usa en la página: https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-lab-2

### Qué decirle al técnico

Cuando la visita es necesaria, la mitad del trabajo del técnico se puede hacer desde el teléfono: **decirle qué se encontró y qué ya se descartó**. Una orden que dice solo «cliente sin servicio» obliga al técnico a repetir el diagnóstico en la casa. Una buena orden lleva:

- **El síntoma en palabras del cliente** y desde cuándo: «se corta todas las tardes desde hace una semana».
- **Las luces** que describió el cliente.
- **La potencia actual y la de referencia**: «recibe −26,4 dBm; la medición de instalación fue −21,1».
- **Las vecinas**: «las otras siete casas de su media manzana están en −21».
- **Lo que ya se probó**: reinicio, prueba por cable, latiguillo revisado.
- **La sospecha**: «probable conector o curva entre la caja y la ONT».
- **Lo práctico**: horario, acceso, si hay perro, si la ONT está detrás de un mueble.

*Diagrama: **Una orden que ahorra la mitad de la visita.** A la izquierda, una orden pobre: «cliente sin servicio, revisar». A la derecha, la misma orden bien hecha, como una ficha con siete campos: síntoma y desde cuándo, luces, potencia actual y de referencia, estado de las vecinas, pruebas hechas, sospecha y datos prácticos. Debajo de cada campo, qué sistema lo llena solo (la OLT, el ACS, la cuenta) y cuál escribe el agente. Abajo, lo que lleva el técnico según la sospecha: con «conector o curva», el medidor PON, el microscopio y latiguillos de repuesto; con «ONT dañada», una ONT y una fuente nuevas.* ([ver el diagrama](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html#11-diagrama-4))

Con esa ficha, el técnico sale con lo que necesita: si la sospecha es un conector, lleva el medidor PON, el microscopio y latiguillos, como en el capítulo [Medir la potencia](https://aaramirez.github.io/gpon/11-medir-la-potencia.html) del curso GPON; si es la ONT, lleva una de repuesto. Y cuando cierra la orden, su lectura de potencia vuelve a la ficha de la casa y se convierte en la referencia de la próxima llamada.

> **Un caso real.** Un operador FTTH de la región medía a sus agentes por la duración de las llamadas. El resultado era previsible: llamadas cortas que terminaban en «le mandamos un técnico». Casi la mitad de las visitas de soporte encontraban la luz en rango y la sesión abierta; el técnico revisaba el Wi-Fi, explicaba dónde poner el equipo y se iba. El operador cambió dos cosas: agregó a la pantalla de atención la potencia, la causa de la última caída y el estado de la sesión, y empezó a medir a los agentes también por las visitas improductivas y las llamadas repetidas. Las llamadas se alargaron un par de minutos y las visitas bajaron mucho. La lección: el costo de una llamada no está en sus minutos, sino en lo que pasa después.

## El proceso completo de «no tengo Internet»

Este capítulo miró la falla desde la ONT: lo que muestra, lo que se le puede pedir al cliente y cuándo hace falta alguien en la casa. El proceso completo de atención, con el árbol de decisión de todos los sistemas, el orquestador que consulta a la vez la OLT, el BNG y el ACS, y lo que pasa con el caso después de la llamada, está en el capítulo 42 de «Cómo funciona un telco», [«No tengo Internet»: el diagnóstico por capas](https://aaramirez.github.io/telco/42-no-tengo-internet.html). Cómo se organiza un centro de atención para responder miles de esas llamadas es tema del curso [Call center](https://aaramirez.github.io/call-center/temario.html).

> **En la práctica.** Un guion que funciona cabe en una tarjeta: **mirar la falla general, mirar la OLT, mirar la sesión; recién entonces preguntar por las luces, pedir un reinicio bien hecho y una prueba por cable; y solo después hablar del Wi-Fi.** El agente que sigue ese orden resuelve por teléfono la mayoría de las llamadas, manda menos técnicos y, cuando los manda, les dice qué buscar.

Lucía terminó la cola antes del almuerzo. La manzana de Mateo ya estaba en una falla abierta, porque un camión había arrancado la fibra de la calle: lo asoció a la falla y le dio la hora estimada; Pedro tenía la factura vencida y pagó en la app mientras hablaban; a Sofía le explicó que su celular estaba conectado a la banda de 2,4 GHz en el cuarto del fondo y que por cable tenía los 500 Mbps completos; don Raúl encontró la regleta apagada detrás del escritorio; y a Ana, cuya ONT llevaba dos semanas bajando de potencia, le agendó una visita con una orden que decía exactamente qué buscar. Cinco llamadas, una visita.

La idea con la que cierra este capítulo es la que ordena cualquier llamada de soporte: **revisar de la fibra hacia el Wi-Fi, en orden, y no mandar un técnico a lo que se resuelve con una pregunta.**

### Pruébate

- **¿En qué orden se revisa una falla y por qué?**
  Respuesta: Energía, luz, sesión, red de la casa y Wi-Fi. Porque cada tramo depende del anterior: si falla uno, todos los de después fallan con él, y porque los primeros se responden en segundos desde los sistemas, sin molestar al cliente.
- **¿Por qué no conviene empezar la llamada pidiendo un reinicio?**
  Respuesta: Porque el reinicio borra pistas (el registro de errores y el estado de la falla) y, si la falla es intermitente, puede quedar bien durante la llamada y volver después. Primero se mira; después, si hace falta, se reinicia.
- **¿Cuál es la diferencia entre desenchufar la ONT y apretar el botón Reset?**
  Respuesta: Desenchufarla, esperar unos 30 segundos y volver a enchufarla la reinicia conservando su configuración. Apretar el botón Reset varios segundos la devuelve a valores de fábrica: borra el Wi-Fi y, en algunos equipos, la identidad con que se presenta ante la OLT o la clave de su sesión.
- **Un cliente dice que su plan de 500 Mbps anda lento. La OLT muestra −21 dBm y la sesión está abierta. ¿Qué prueba separa el problema?**
  Respuesta: Una prueba por cable, o mejor una prueba de velocidad desde la propia ONT. Si por cable llega la velocidad del plan, el problema está en el Wi-Fi o en el equipo del cliente.
- **¿Qué tres sistemas del operador responden las primeras preguntas del guion sin molestar al cliente?**
  Respuesta: El gestor de la OLT (en línea, potencia, causa de la caída), el BNG con su servidor de autenticación (sesión, suspensión) y el ACS (última llamada, Wi-Fi, pruebas a distancia). Y antes que todos, las fallas abiertas del NOC.
- **¿Qué tiene que llevar una buena orden de visita?**
  Respuesta: El síntoma y desde cuándo, las luces, la potencia actual y la de referencia, el estado de las vecinas, lo que ya se probó, la sospecha y los datos prácticos de acceso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **FCR** (*First Contact Resolution*, resolución en el primer contacto) y cómo se mide en un centro de atención?
   Pista: busca «first contact resolution métrica call center».
2. ¿Por qué un cable de red de categoría 5 negocia a 100 Mbps y uno de categoría 5e o 6 a 1 Gbps?
   Pista: busca «Cat5 vs Cat5e pares 1000BASE-T».
3. ¿Qué es una dirección `169.254.x.x` y por qué la recibe una computadora que no consiguió dirección del router?
   Pista: busca «APIPA link-local [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927)».
4. ¿Por qué distintos sitios de prueba de velocidad dan resultados distintos con la misma conexión?
   Pista: busca «speed test methodology server distance TCP».
5. ¿Cómo funcionan los fraudes de «soporte técnico» por teléfono y qué recomiendan los reguladores para evitarlos?
   Pista: busca «tech support scam vishing recomendaciones».

### Para saber más

- [«No tengo Internet»: el diagnóstico por capas, capítulo 42 de Cómo funciona un telco](https://aaramirez.github.io/telco/42-no-tengo-internet.html) · lectura
- [Diagnósticos remotos: el ACS en la llamada de soporte, en el curso Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/09-diagnosticos-remotos.html) · lectura
- [Fallas de planta: leer el patrón y mandar al técnico correcto, en el curso GPON](https://aaramirez.github.io/gpon/13-fallas-de-planta.html) · lectura
- [TR-143: pruebas de rendimiento desde el equipo del cliente (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-143-1-1-0.pdf) · norma
- [Prueba de velocidad de Cloudflare, con latencia y variación](https://speed.cloudflare.com/) · herramienta
