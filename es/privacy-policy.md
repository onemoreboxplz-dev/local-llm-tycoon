---
title: "Privacy Policy (Español) — Local LLM Tycoon"
---

> Esta es una traducción de cortesía. Si difiere de la versión en inglés, prevalece la versión en inglés. [English](../privacy-policy)

# Política de privacidad — Local LLM Tycoon

**Editor:** One More Box («nosotros»)
**Fecha de entrada en vigor:** 27 de diciembre de 2026
**Contacto:** onemoreboxplz@gmail.com · 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea

Esta política explica qué sucede con sus datos cuando usted juega a «Local LLM Tycoon», un juego en línea de tipo idle/tycoon para Android (Google Play) y iPhone (versión de prueba en Apple TestFlight). La mantenemos breve y clara.

## 1. Versión breve
- Usted inicia sesión con Google Play Games o con su cuenta de Google. Si usa su cuenta de Google, Google también envía un token de inicio de sesión con su correo electrónico, su nombre y el enlace a su foto de perfil. Solo se usa para comprobar el inicio de sesión; el juego no guarda esos datos. Nuestro servidor de juego (Unity Gaming Services) asigna un ID de jugador a su cuenta.
- También puede iniciar sesión con Apple. En iPhone es la única forma. No pedimos a Apple su nombre ni su correo electrónico. Solo recibimos un número de usuario que representa su cuenta de Apple y un token para terminar la conexión. De ese número, nuestro servidor guarda únicamente una parte de un hash irreversible.
- El juego necesita conexión a Internet. Su progreso se guarda en su dispositivo y en nuestro servidor de juego, para poder restaurarlo en un dispositivo nuevo y verificarlo para detectar trampas.
- Nuestro servidor comprueba el progreso cargado para detectar trampas. Si algo parece inusual, su progreso vuelve a la última partida comprobada y usted ve una advertencia. Ninguna cuenta se suspende automáticamente: una persona revisa primero el registro y decide. Puede apelar por correo electrónico con el número de caso que aparece en el aviso.
- Las compras las gestiona Google Play. Verificamos cada compra con Google y conservamos los registros de pedidos. Nunca vemos los datos de su tarjeta.
- Los anuncios los sirve Google AdMob, que puede recopilar datos del dispositivo (sección 5).
- No utilizamos ningún SDK de análisis y no vendemos datos personales.
- Las clasificaciones son opcionales. Si participa, los demás jugadores ven el nombre que usted eligió y su puntuación. Puede salir cuando quiera.
- Puede eliminar su cuenta en el juego: Más > Ajustes > Eliminar cuenta (More > Settings > Delete account).

## 2. Datos que tratamos

| Datos | Finalidad | Dónde se conservan |
|---|---|---|
| Identificador de la cuenta de Google Play Games o de Google, recibido al iniciar sesión, y el ID de jugador de Unity vinculado a ella | Inicio de sesión, restauración de su progreso, soporte (el ID de jugador se muestra en Ajustes) | Unity Authentication |
| Inicio de sesión con Apple, solo si lo usa: una parte del hash irreversible de su número de usuario de Apple | Abrir la misma partida con la misma cuenta de Apple | Unity Authentication |
| Inicio de sesión con Apple, solo si lo usa: un token de Apple | Terminar la conexión con Apple cuando usted elimina su cuenta | Unity Cloud Save (un área que solo nuestro servidor puede leer) |
| Inicio de sesión con Apple, solo en iPhone: su número de usuario de Apple | Comprobar al iniciar el juego que usted no ha terminado la conexión | Solo su dispositivo |
| Partida guardada: progreso, monedas del juego, objetos, derechos de compra, un registro de concesiones de fichas, tiempo de juego y comprobaciones del reloj | Guardado y restauración en la nube, detección de trampas | Su dispositivo y Unity Cloud Save (un área en la que los jugadores no pueden escribir directamente) |
| Comprobación del dispositivo: si juega en Android o en iPhone y, solo en Android, la huella digital (SHA-256) del certificado de firma de la aplicación y el nombre de la tienda de aplicaciones que instaló el juego | Detectar copias modificadas o no oficiales del juego | Dentro de la partida guardada |
| Sesión del dispositivo: un ID de instalación de la aplicación (un valor aleatorio creado al instalar el juego, no un ID de hardware) y el nombre del modelo del dispositivo | Que una cuenta juegue en un solo dispositivo a la vez e indicarle en qué dispositivo se está jugando (funcionalidad de la aplicación, seguridad) | Su dispositivo (solo el ID de instalación) y Unity Cloud Save (un área en la que los jugadores no pueden escribir directamente) |
| Registros de comprobación de trampas: tipo y momento de las infracciones detectadas, número de advertencias, estado de suspensión, mayor tasa de ingresos observada, cifras principales de sus últimas 20 cargas (dinero, fichas, tiempo de juego) | Juego limpio, suspensión de cuentas | Unity Cloud Save |
| Caso de comprobación de trampas, solo cuando una partida parece inusual: ID de jugador, cifras principales de unas 20 cargas anteriores y hasta 10 posteriores, los movimientos de fichas de esa carga, las compras y recompensas reclamadas en las 48 horas anteriores (producto y hora), versión de la app, instalador, inicio del certificado de firma, modelo del dispositivo y parte del ID de sesión, nuestra decisión y una nota | Para que una persona pueda comprobar lo ocurrido antes de decidir y corregir errores | Unity Cloud Save (un área que solo nuestro servidor puede leer) |
| Registros de compra: producto, ID de pedido, momento de la compra, un hash unidireccional del token de compra, resultado de la verificación | Entregar las compras una sola vez, prevenir el fraude, gestionar reembolsos | Unity Cloud Save y Cloud Code. El token de compra se envía a Google Play únicamente para verificar la compra; solo conservamos su hash. |
| Registros de operaciones en vivo: cupones canjeados, correo y recompensas de eventos que usted reclamó | Entregar las recompensas una sola vez | Unity Cloud Save |
| Clasificaciones, solo si participa: el nombre que elija (no tiene que ser el real), sus puntuaciones diarias y semanales, sus puestos y premios | Mostrar las clasificaciones, entregar los premios, comprobar si hay trampas en las puntuaciones. **Los demás jugadores ven su nombre y su puntuación.** No ven su cuenta ni su ID de jugador | Unity Cloud Save (un área en la que solo puede escribir nuestro servidor) |
| Ajustes: idioma, volumen, vibración, velocidad de fotogramas | Recordar sus ajustes | Solo su dispositivo |
| Versión de prueba para iPhone (TestFlight): registros de fallos, con qué frecuencia usa la versión de prueba, modelo del dispositivo y versión de iOS, y los comentarios y capturas de pantalla que envíe | Encontrar y corregir problemas | Apple recopila estos datos y nos los muestra en App Store Connect |

**Lo que no recopilamos:** su número de teléfono, contactos, ubicación precisa, fotos, ni datos del micrófono o de la cámara. Su nombre y su dirección de correo electrónico no se guardan en el juego ni en su partida; solo se transmiten dentro del token de inicio de sesión cuando usa su cuenta de Google (sección 1). A Apple no se los pedimos. Si se une a la prueba en iPhone mediante el enlace público de TestFlight, no vemos su nombre ni su correo electrónico, salvo que escriba su correo electrónico al enviar comentarios.

Las imágenes que toma con el botón de foto del juego se crean en su dispositivo y se guardan en su galería (la app Fotos en iPhone). Solo salen del dispositivo cuando pulsa Compartir, y van a la aplicación que usted elija; nosotros no las recibimos.

## 3. Proveedores de servicios
- **Unity Technologies** (Unity Gaming Services: Authentication, Cloud Save, Cloud Code) opera nuestro servidor de juego y almacena en nuestro nombre los datos de la sección 2.
- **Google** proporciona el inicio de sesión de Google Play Games y de la cuenta de Google, Google Play Billing y la verificación de compras (Google Play Developer API), y los anuncios de AdMob.
- **Apple** proporciona el inicio de sesión con Apple y, para la versión de prueba en iPhone, TestFlight. En TestFlight, Apple recopila registros de fallos, información de uso y sus comentarios, y nos los transmite. Detalles: [TestFlight y privacidad (en inglés)](https://www.apple.com/legal/privacy/data/en/test-flight/).
- **GitHub** (GitHub Pages) aloja nuestras páginas web. Una de ellas le lleva de vuelta al juego después de iniciar sesión con Apple en Android. Como cualquier solicitud web, esto muestra su dirección IP a GitHub. El código de inicio de sesión de Apple no se envía a GitHub, y la página no guarda nada.
- **Google Firebase Cloud Messaging** (solo Android) entrega avisos del desarrollador, solo si usted activó las notificaciones de noticias. Su teléfono recibe un token de registro de Firebase y se une a un tema de su idioma; Google guarda este token para entregar los avisos. Nosotros no lo recibimos y no se envía nada más sobre usted. Al desactivar las notificaciones, el teléfono sale del tema.
- **Comprobación de la hora:** para evitar las trampas con el reloj, el juego lee la hora actual en el encabezado de respuesta de una dirección web de Google o de Cloudflare. Como cualquier solicitud web, esto les muestra su dirección IP; no se envían datos del juego y nosotros no recibimos nada de ello.

Cada proveedor trata los datos conforme a su propia política de privacidad y sus propios términos. Solo compartimos datos con ellos en la medida necesaria para los fines indicados.

## 4. Pagos
Las compras dentro de la aplicación las procesa Google Play Billing conforme a la política de privacidad de Google. Nunca recibimos los datos de su tarjeta ni de pago. La versión para iPhone no tiene compras por el momento. La moneda virtual («Fichas») y el dinero del juego no tienen valor en el mundo real y no pueden canjearse por dinero. Si una compra se reembolsa o se cancela, los objetos que entregó pueden retirarse del juego.

## 5. Anuncios
**Por ahora los anuncios están cerrados:** desde la versión 1.1.0 (compilación 17) el juego no inicia el servicio de anuncios, así que esta sección solo se aplica a versiones anteriores y cuando volvamos a abrirlos. Antes lo diremos en el juego o en la página de la tienda.

Mostramos anuncios con recompensa a través de Google AdMob. Google puede recopilar, conforme a sus propias políticas: el ID de publicidad de su dispositivo, información del dispositivo y del sistema operativo, la dirección IP, la ubicación aproximada y datos de interacción con los anuncios. Las compras «sin anuncios» le permiten obtener las recompensas de los anuncios sin verlos.

**Sus opciones:**
- **Android:** Ajustes > Google > Anuncios (o Ajustes > Privacidad > Anuncios): restablezca o elimine su ID de publicidad y desactive la personalización de anuncios.
- **EEE/Reino Unido:** mostramos un formulario de consentimiento (Google UMP) donde sea necesario. Puede cambiar su elección en cualquier momento en Más > Ajustes > «Privacidad / consentimiento de anuncios» (More > Settings > "Privacy / Ad consent"), o poniéndose en contacto con nosotros.

## 6. Conservación y eliminación
- **Cuenta, partida guardada y registros de comprobación de trampas:** se conservan mientras exista su cuenta. Cuando usted elimina su cuenta (Más > Ajustes > Eliminar cuenta (More > Settings > Delete account), o por correo electrónico), su cuenta de Unity se elimina y Unity elimina los datos vinculados a ella, incluida su partida guardada en la nube, conforme al proceso de eliminación de Unity. El juego también elimina su copia de su dispositivo. La eliminación es permanente: las fichas, las mascotas y otros objetos de esa cuenta no pueden restaurarse.
- **Inicio de sesión con Apple:** el hash y el token se conservan mientras exista su cuenta. Cuando usted elimina su cuenta en el juego, pedimos a Apple que termine la conexión y eliminamos el token. Si no funciona, o si pidió la eliminación por correo electrónico, termínela usted mismo: account.apple.com > Inicio de sesión y seguridad > Iniciar sesión con Apple. Allí también puede terminarla en cualquier momento.
- **TestFlight (versión de prueba para iPhone):** Apple conserva sus comentarios durante un año, y los registros de fallos y la información de uso hasta que se resuelvan los problemas, según sus propias condiciones de privacidad.
- **Clasificaciones:** si sale de la clasificación o elimina su cuenta, su nombre y sus puntuaciones se retiran de las tablas de los días y semanas aún abiertos. Sus propios registros se limpian la próxima vez que se abra o actualice su clasificación: puntuaciones diarias tras unas 3 semanas, resultados tras 30 días, totales semanales tras unas 5 semanas. Las tablas de una semana se eliminan unas 4 semanas después. Podemos retirar los nombres que incumplan nuestras normas.
- **Casos de comprobación de trampas:** una vez transcurridos 90 días desde la última entrada, se eliminan la próxima vez que se abra o actualice nuestra lista de casos. Se guardan aparte de su cuenta, por lo que eliminar la cuenta no los borra de inmediato; puede pedirnos que los eliminemos.
- **Registros de compra** (ID de pedido, producto, fecha y hora, estado del reembolso): se conservan durante 5 años, incluso después de eliminar la cuenta, según lo exige la Ley de Protección del Consumidor en el Comercio Electrónico de Corea (Act on Consumer Protection in Electronic Commerce) para los registros de contratos, pagos y suministro. Los registros de reclamaciones o disputas de consumidores se conservan durante 3 años. Transcurrido ese plazo, se eliminan.
- **Ajustes en su dispositivo:** se eliminan cuando usted desinstala el juego.

## 7. Sus derechos
Según el lugar donde viva, puede tener derechos de acceso, rectificación, supresión, limitación o portabilidad de sus datos personales, de oposición al tratamiento y de retirada del consentimiento:
- **UE/Reino Unido (RGPD/GDPR):** los derechos anteriores, además del derecho a presentar una reclamación ante su autoridad de protección de datos. Tratamos los datos del juego y de la cuenta para prestar el juego que usted solicitó (contrato), y los registros de comprobación de trampas y de compra para el juego limpio, la prevención del fraude y la conservación de registros legales (intereses legítimos y obligación legal).
- **California (CCPA/CPRA):** el derecho a saber, eliminar, corregir y excluirse de la «venta» o el «uso compartido» de información personal. No vendemos datos personales; nuestro proveedor de anuncios puede «compartir» datos publicitarios, y usted puede excluirse como se describe en la sección 5.
- **Corea (PIPA):** el derecho a acceder, corregir, eliminar y suspender el tratamiento de su información personal.

Puede eliminar su cuenta usted mismo en Ajustes. Para cualquier otra cuestión, póngase en contacto con nosotros en onemoreboxplz@gmail.com e incluya el ID de jugador que se muestra en Ajustes. Responderemos dentro del plazo exigido por la ley.

## 8. Transferencias internacionales
Unity, Google, Apple y GitHub pueden tratar datos en países distintos del suyo (por ejemplo, Estados Unidos o países de la UE). Ofrecen garantías conforme a sus propios términos, como las cláusulas contractuales tipo.

## 9. Seguridad
Los datos viajan a los servidores de Unity mediante conexiones cifradas. Las partidas guardadas están selladas contra manipulaciones, y el servidor conserva la copia de referencia en un área en la que los jugadores no pueden escribir. Ningún método es 100 % seguro, por lo que no podemos garantizar una seguridad absoluta.

## 10. Menores
Este juego está dirigido a un público general y no está destinado a niños menores de 13 años (COPPA) ni menores de 14 años en Corea. No recopilamos a sabiendas datos personales de ellos. Si cree que los datos de un menor han llegado a nosotros, póngase en contacto con onemoreboxplz@gmail.com y los eliminaremos.

## 11. Cambios en esta política
Podemos actualizar esta política. Cambiaremos la fecha de entrada en vigor y, en caso de cambios significativos, publicaremos un aviso en el juego o en la página de la tienda.

## 12. Contacto
One More Box — onemoreboxplz@gmail.com — 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea
