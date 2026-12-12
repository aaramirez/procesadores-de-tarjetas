# Procesadores de tarjetas

> La plataforma que hay detrás de cada tarjeta, contada para cualquier área: los programas y productos, la emisión y el ciclo de vida de la tarjeta, la cuenta de crédito, la autorización y el mensaje ISO 8583 a fondo, el *stand-in*, la compensación y la liquidación, los contracargos, y la decisión de tener un procesador propio o contratarlo.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/procesadores-de-tarjetas/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/procesadores-de-tarjetas/temario.html.

## Parte 1 · La tarjeta y su plataforma

Qué hace un procesador de tarjetas, cómo se diseña un producto, cómo nace una tarjeta y qué pasa con ella mientras vive.

### 01. El mapa: qué hace un procesador de tarjetas

Las tarjetas en una página y, sobre ese mapa, los módulos de la plataforma que procesa por cuenta del emisor o del adquirente.

- La analogía del contador que lleva las cuentas de muchas tiendas: procesar por cuenta de otro
- Las tarjetas en una sección: emisor, adquirente, red y comercio (el modelo de cuatro partes a fondo está en Cómo funciona un banco, cap. 12)
- Procesador emisor y procesador adquirente: dos negocios distintos con el mismo nombre
- Los módulos de una plataforma de tarjetas: productos, cuentas, tarjetas, autorización, compensación, disputas, facturación y reportes
- En línea y en lote: lo que contesta en milisegundos y lo que corre de noche
- Con quién se conecta: el *core* bancario, las redes, la fábrica de tarjetas, el motor antifraude, la app y la contabilidad
- La clienta del curso y el viaje de su tarjeta por la plataforma

**Laboratorios**

- Mapa de la plataforma: haz clic en cada módulo y mira qué datos guarda y a quién se los pasa; luego apaga uno y mira qué deja de funcionar para la clienta
- ¿En línea o en lote?: arrastra veinte tareas (aprobar una compra, cobrar intereses, recibir el archivo de la red…) a su momento del día y mira cuáles acertaste

**Lo que te llevas:** Un procesador de tarjetas es una plataforma de módulos con dos ritmos: el que contesta en milisegundos y el que cuadra todo de noche.

### 02. Programas y productos: BIN, marca, reglas y parámetros

Antes de la primera tarjeta hay un programa con la red, un rango de números y un producto con sus límites, cargos y beneficios.

- La licencia con la red y el rango de BIN: el prefijo que dice quién emite
- El patrocinio de BIN (*BIN sponsorship*): emitir con la licencia de otro banco
- Cómo llega cada compra al emisor correcto: las tablas de BIN de la red y del *switch*, y por qué un BIN mal cargado deja tarjetas sin ruta
- Débito, crédito, prepago y empresarial: de dónde sale el dinero y qué cambia en la plataforma
- El producto parametrizado: límites, tasas, cargos, cuotas, beneficios y niveles (clásica, oro, *platinum*)
- Las reglas de la red: lo que el emisor debe cumplir para usar la marca
- Lanzar un producto nuevo: de la idea del área comercial a la primera tarjeta en producción

**Laboratorios**

- Diseña un producto: elige tipo, límites, tasa, cargo anual y beneficios, y mira cómo se comporta un año con tres clientes de distinto perfil
- Árbol de BIN: asigna rangos de BIN a cinco productos y mira cómo la plataforma decide el producto a partir de los primeros dígitos de cada tarjeta

**Lo que te llevas:** Cada tarjeta hereda todo de su producto: el producto se parametriza una vez y la plataforma lo aplica igual a miles de tarjetas.

### 03. Emisión: de la solicitud a la tarjeta en la mano

Cómo se crea la cuenta, se genera el número, se graba el chip, se fabrica el plástico y se entrega el PIN sin que nadie lo vea.

- Del crédito aprobado a la cuenta de tarjeta: lo que se crea en la plataforma (la evaluación del crédito está en Cómo funciona un banco, cap. 4)
- El número, el vencimiento y el código de seguridad: cómo se generan y por qué el código no se guarda
- La personalización: el archivo que viaja a la fábrica de tarjetas, el grabado del chip y el embozado
- El perfil del chip: qué datos y qué reglas lleva grabados la tarjeta
- El PIN: sobre ciego, PIN por la app o elegido en el cajero (las claves y el HSM están en Cómo funciona un banco, cap. 21)
- Entrega, acuse y activación: el riesgo de la tarjeta que viaja
- La tarjeta virtual instantánea: usarla en la app antes de que llegue el plástico

**Laboratorios**

- La fábrica: sigue la tarjeta de la clienta por cada etapa (alta, archivo de personalización, grabado, sobre, envío, activación) y mira qué dato se crea en cada una y quién lo puede ver
- Tarjeta interceptada: un ladrón roba el sobre en el camino; prueba qué puede hacer con la tarjeta antes y después de la activación

**Lo que te llevas:** Una tarjeta nace en la plataforma antes que en la fábrica: el plástico es solo el último paso de una cadena de datos protegidos.

### 04. La tarjeta viva: estados, bloqueos, reemplazos y renovación

Una tarjeta pasa por muchos estados y cada uno cambia lo que la autorización responde: activa, bloqueada un rato, robada, reemplazada, vencida.

- La analogía del semáforo: cada estado de la tarjeta dice qué se puede y qué no
- Bloqueo temporal y bloqueo definitivo: la clienta que no encuentra su billetera
- Pérdida, robo y reemplazo: número nuevo o el mismo, y qué pasa con los pagos guardados (la actualización en los comercios está en Pasarelas de pago)
- La renovación masiva: miles de tarjetas que vencen el mismo mes
- Controles en manos de la clienta: encender y apagar, límites por canal, por país y por tipo de comercio
- Tarjetas adicionales y empresariales: varios plásticos, una sola cuenta

**Laboratorios**

- Máquina de estados: mueve la tarjeta de la clienta entre activa, bloqueada, robada y vencida, y mira qué responde la autorización en cada estado a una compra, un retiro y un pago recurrente
- Controles de la app: apaga las compras en el exterior y en línea, y mira qué transacciones de un mes se habrían rechazado

**Lo que te llevas:** El estado de la tarjeta es la primera pregunta de cada autorización: cambiarlo bien y a tiempo es la defensa más barata.

### 05. La cuenta de crédito: límite, ciclo y estado de cuenta

Cómo lleva la plataforma el disponible, cierra el ciclo, calcula intereses y pago mínimo, y arma el estado de cuenta que recibe la clienta.

- Límite, saldo y disponible: por qué cambian con cada compra, cada pago y cada retención
- El ciclo de facturación: fecha de corte, fecha de pago y período de gracia
- Pago mínimo, pago total e intereses (la fórmula está en Finanzas)
- Compras en cuotas, diferidos y avances de efectivo: tres saldos con reglas distintas
- El estado de cuenta: de dónde sale cada línea
- Débito y prepago: la cuenta vive en el *core* o en la plataforma (el *core* a fondo está en Core bancario)
- Mora y cobranza en una línea (el proceso completo está en Cómo funciona un banco, cap. 4)

**Laboratorios**

- Un mes de la clienta: compra, paga, difiere y retira efectivo, y mira cómo se mueven el saldo, el disponible y los intereses hasta el corte
- Pago mínimo para siempre: mueve el monto que paga cada mes y mira cuánto tarda en saldar la deuda y cuánto paga de intereses

**Prácticas**

- Toma un estado de cuenta tuyo o uno de ejemplo publicado por un banco y ubica fecha de corte, fecha de pago, pago mínimo, intereses y cargos. Qué observar: qué parte del pago mínimo es capital y qué parte intereses

**Lo que te llevas:** La cuenta de crédito tiene un calendario: cada compra cae en un ciclo y cada ciclo termina en un estado de cuenta que la clienta tiene que entender.

## Parte 2 · La autorización

Los milisegundos en que el emisor decide: el mensaje que llega, las preguntas que se hace, los casos que no son un simple sí o no, y quién contesta cuando el emisor no está.

### 06. ISO 8583 a fondo: armar y leer el mensaje byte por byte

Más allá del formulario con casillas: tipos de dato, longitudes, codificaciones, el campo del chip y los dialectos de cada red.

- Repaso en una sección: MTI, mapa de bits y campos (lo básico está en Cómo funciona un banco, cap. 13)
- Tipos y longitudes: numérico, alfanumérico, binario, fijo y variable (LLVAR y LLLVAR)
- Codificaciones: ASCII, EBCDIC y BCD, y por qué el mismo mensaje se ve distinto en dos sistemas
- El campo 55: los datos del chip en formato TLV
- Campos privados y dialectos: la especificación de interfaz de cada red y de cada procesador
- El encabezado, la longitud y la conexión TCP: cómo viaja el mensaje por la red
- La certificación con la red: casos de prueba, simuladores y la fecha de salida a producción

**Laboratorios**

- Arma el mensaje byte por byte: elige MTI y campos, cambia la codificación y el tipo de longitud, y mira cómo cambian el mapa de bits y el mensaje en hexadecimal
- Decodificador: pega un mensaje en hexadecimal de ejemplo y mira cada campo resaltado; luego corrompe un byte de longitud y mira dónde se rompe la lectura
- Dos dialectos: el mismo pago en el formato de dos redes ficticias, campo contra campo; encuentra qué dato cambia de lugar

**Prácticas**

- Con una biblioteca de código abierto de ISO 8583 en Python, define una especificación con un campo variable y otro binario, arma una solicitud 0100 con datos de prueba y decodifícala. Qué observar: cómo cambia el mensaje si cambias la codificación de la longitud

**Lo que te llevas:** Un mensaje ISO 8583 solo se lee con su especificación al lado: el estándar dice las casillas, el dialecto dice cómo se llenan.

### 07. La autorización paso a paso: lo que decide el emisor en milisegundos

Las preguntas que se hace la plataforma, en orden, desde que llega la solicitud hasta que sale el código de respuesta.

- La analogía del portero con una lista de preguntas: si una falla, nadie pasa
- ¿Existe la tarjeta y en qué estado está? Vencimiento, bloqueos y tarjetas reemplazadas
- ¿Es auténtica? Código de seguridad, criptograma del chip y PIN, verificados en el HSM (en una línea: a fondo en Cómo funciona un banco, cap. 21)
- ¿Puede pagar? Disponible, límites por día y por canal, y controles de la clienta
- ¿Es la clienta? La consulta al motor antifraude dentro del tiempo de respuesta (a fondo en Motores antifraude)
- La retención del monto y el código de respuesta: aprobada, fondos insuficientes, PIN errado, retenga la tarjeta
- El reloj: cuánto tiempo da la red y qué pasa si el emisor no contesta a tiempo

**Laboratorios**

- El portero: manda diez solicitudes de la clienta (una con PIN errado, una en el exterior, una que supera el límite…) y mira en qué pregunta se detiene cada una y qué código de respuesta sale
- El presupuesto de milisegundos: mueve el tiempo de cada paso (HSM, base de datos, antifraude) y mira cuándo la respuesta llega tarde y la red contesta por el emisor

**Lo que te llevas:** Autorizar es responder un cuestionario en orden y contra el reloj: la primera pregunta que falla decide el código de respuesta.

### 08. Más allá del sí o no: preautorizaciones, reversos, avisos y devoluciones

El hotel que retiene más de lo que cobra, la gasolinera que no sabe cuánto vas a cargar, el reverso que llega solo y la devolución que tarda.

- Preautorización y cierre: el hotel, el alquiler de autos y la gasolinera
- Autorizaciones incrementales y parciales: cuando el monto cambia o no alcanza
- Reversos: el mensaje que deshace una autorización cuando la respuesta se perdió
- Avisos (*advices*): lo que el emisor se entera después y tiene que aceptar
- Devoluciones y anulaciones: por qué una anulación es inmediata y una devolución no
- Retenciones que vencen: cuánto dura un monto retenido y por qué la clienta lo ve como cobrado

**Laboratorios**

- La estadía en el hotel: preautoriza, incrementa, cierra con otro monto y deja vencer una retención; mira el disponible de la clienta en cada paso
- El reverso que se cruzó: corta la respuesta en distintos momentos y mira cuándo el reverso evita un doble cobro y cuándo llega tarde

**Lo que te llevas:** Una autorización no es el cobro: es una promesa que se ajusta, se deshace o vence, y la plataforma tiene que llevar la cuenta de cada una.

### 09. *Stand-in*: quién contesta cuando el emisor no está

Si el emisor se cae, alguien tiene que decidir por él: con qué reglas, con qué riesgo y cómo se cuadra todo cuando vuelve.

- La analogía del vecino que recibe tus paquetes cuando no estás
- Procesamiento por delegación en la red y en el procesador: dos niveles de respaldo
- Los parámetros: montos máximos, tipos de transacción, países y tarjetas permitidas
- Guardar y reenviar: los avisos que esperan al emisor y el disponible que se actualiza al volver
- El riesgo: lo que se aprueba a ciegas y quién paga si era fraude
- Alta disponibilidad del emisor: centros alternos y conmutación (la red de interconexión a fondo está en Switch transaccional y pagos inmediatos)

**Laboratorios**

- Se cae el emisor: apaga la plataforma durante una hora de compras, ajusta los parámetros de *stand-in* y mira cuántas compras se aprueban, cuántas se rechazan y cuánto fraude pasa
- La vuelta: enciende el emisor y mira cómo llegan los avisos guardados y cómo se recalcula el disponible de cinco clientes

**Lo que te llevas:** El *stand-in* cambia rechazos por riesgo: los parámetros dicen cuánto riesgo acepta el banco para no dejar a la clienta sin pagar.

## Parte 3 · Después de la compra

Lo que pasa cuando la clienta ya salió del supermercado: el archivo de compensación, el dinero que se liquida entre bancos y el reclamo que puede llegar meses después.

### 10. Compensación: el archivo del día siguiente

El comercio presenta lo que vendió, la red arma los archivos y el emisor los cruza con sus autorizaciones y cobra o paga el intercambio.

- Autorizar no es cobrar: la presentación del comercio y el archivo de la red
- Los archivos de compensación de las redes: registros, lotes y formatos publicados como ejemplos
- El cruce con la autorización: montos distintos, presentaciones sin autorización y autorizaciones que nunca se presentan
- El intercambio y las tarifas de la red: lo que viaja en cada registro
- Compras en otra moneda: la conversión y el cargo por transacción internacional
- Rechazos de compensación: el registro que la plataforma no puede aceptar

**Laboratorios**

- Cruce de archivos: carga el archivo de compensación de un día y empareja cada registro con su autorización; encuentra los que no cuadran y decide qué hacer con cada uno
- La compra en el exterior: mueve el tipo de cambio entre la autorización y la compensación y mira cuánto termina pagando la clienta

**Lo que te llevas:** La autorización reserva y la compensación cobra: cuadrar las dos es el trabajo diario de la plataforma.

### 11. Liquidación: quién le paga a quién y cuándo

Las posiciones netas con cada red, el banco liquidador, los ciclos del día y la conciliación que demuestra que no se perdió un centavo.

- La analogía de la cuenta del grupo de amigos: anotar todo y al final pagar solo la diferencia
- La posición neta del emisor y del adquirente con cada red
- El banco liquidador, los ciclos y la moneda de liquidación
- Del archivo al asiento: lo que recibe el motor contable (la contabilidad del banco está en Cómo funciona un banco, cap. 5)
- Cuentas puente y partidas abiertas: la conciliación del emisor
- Lo que pasa cuando un participante no puede pagar

**Laboratorios**

- Compensación neta: cinco bancos y una red se deben cientos de compras; mira cuánto se mueve pagando una por una y cuánto con la posición neta
- Cuadre del día: autorizaciones, presentaciones y liquidación de la red no dan lo mismo; encuentra las tres partidas que explican la diferencia

**Lo que te llevas:** El dinero entre bancos se mueve en neto y una vez por ciclo: lo que no se concilia se convierte en una partida abierta que alguien tiene que explicar.

### 12. Contracargos y disputas: cuando la clienta desconoce una compra

El reclamo, los códigos de motivo, los plazos, la respuesta del comercio y el arbitraje: el proceso de punta a punta.

- Reclamo, contracargo y fraude: tres palabras que no son lo mismo
- Los códigos de motivo por familia: fraude, autorización, procesamiento y disputa del consumidor
- El crédito provisional a la clienta y los plazos de cada etapa
- La respuesta del comercio: evidencia y representación
- Pre-arbitraje y arbitraje: cuando la red decide
- El fraude amigable: la clienta que sí compró
- El sistema de gestión de disputas: casos, documentos, plazos y contabilidad

**Laboratorios**

- El reclamo de la clienta: elige el código de motivo, adjunta la evidencia y juega el caso como emisor, como comercio y como red hasta que alguien gana
- Reloj de disputas: mueve las fechas de cada etapa y mira qué casos se pierden solo por vencer el plazo

**Lo que te llevas:** Un contracargo se gana con el código de motivo correcto, la evidencia correcta y a tiempo: es un proceso con reloj, no una discusión.

## Parte 4 · Operar y decidir

Tener la plataforma en pie todos los días y decidir si conviene construirla, comprarla o contratarla.

### 13. Operar la plataforma: monitoreo, mandatos de la red y certificaciones

Los indicadores que se miran cada minuto, los cambios que la red exige dos veces al año y los estándares que hay que demostrar.

- Los indicadores: transacciones por segundo, tasa de aprobación, tiempo de respuesta y códigos de rechazo
- Las alertas que importan: una caída de la tasa de aprobación casi siempre es un problema técnico
- El cierre del día de la plataforma: corte, intereses, cargos y archivos de salida
- Los mandatos de la red: cambios obligatorios con fecha y cómo se planifican
- Certificaciones y auditorías: PCI DSS en una línea (a fondo en Cómo funciona un banco, cap. 22)
- Incidentes con tarjetas: el día que todas las compras se rechazaron

**Laboratorios**

- Tablero en vivo: mira la tasa de aprobación y los códigos de rechazo de una hora simulada, encuentra el minuto en que algo se rompió y decide qué sistema revisar
- Calendario de mandatos: ordena seis cambios exigidos por la red con su fecha y su esfuerzo, y mira cuáles no llegan a tiempo con tu equipo

**Lo que te llevas:** La tasa de aprobación es el pulso de la plataforma: cuando cae, primero se busca la falla técnica y después el fraude.

### 14. Procesador propio o tercerizado: construir, comprar o contratar

Los modelos posibles, lo que cuesta cada uno, lo que se gana y se pierde en control, y cómo se migra una cartera de tarjetas sin que la clienta lo note.

- Tres caminos: plataforma propia, licencia instalada en casa o procesador como servicio
- Las plataformas de emisión por API: lanzar una tarjeta en semanas (ejemplos públicos del mercado)
- El costo real: por transacción, por tarjeta, licencias, certificaciones y equipo
- Lo que se delega y lo que no: la responsabilidad frente a la red y al regulador sigue siendo del banco
- El contrato: niveles de servicio, *stand-in*, datos, auditoría y la salida
- Migrar una cartera: conversión de datos, tarjetas que no cambian de número y el fin de semana del corte

**Laboratorios**

- Construir, comprar o contratar: mueve el número de tarjetas, las transacciones, la necesidad de productos propios y el plazo, y mira el costo de cinco años y el riesgo de cada camino
- La migración: planifica el corte de cartera de un procesador a otro y mira qué pasa con las autorizaciones en vuelo, los pagos recurrentes y las disputas abiertas

**Lo que te llevas:** Se puede contratar el procesamiento, no la responsabilidad: el banco sigue respondiendo por cada tarjeta que lleva su nombre.
