# Librería de Satoshi publica su primer plugin en el Moodle Marketplace: login con Nostr

En Librería de Satoshi enseñamos Bitcoin desde la soberanía: claves propias, identidad propia. Ahora nuestra plataforma educativa también funciona así. Hemos desarrollado y publicado **auth_nostr (Nostr Authentication)**, un plugin de código abierto que permite iniciar sesión en Moodle sin contraseña, usando tu identidad Nostr.

## ¿Qué hace y qué problema resuelve?

Cualquier estudiante con una identidad Nostr (una npub) puede entrar al campus con un clic, firmando un desafío criptográfico con su extensión de navegador favorita (Alby, nos2x u otra compatible con NIP-07). Sin contraseñas que olvidar ni recuperar, sin depender del email.

Bajo el capó, el plugin genera un desafío de un solo uso y tiempo limitado, y verifica la firma Schnorr (BIP340) en el servidor. La clave privada nunca sale del navegador del estudiante: el servidor solo conoce la clave pública. Por ese diseño, el listado del plugin luce la insignia **Privacy Friendly** del Moodle Marketplace.

Para nuestra comunidad es un encaje natural: muchos de nuestros estudiantes ya viven en Nostr, y su identidad allí pasa a ser también su identidad en el aula.

## Desarrollo propio y open source

La idea venía rondando desde hacía tiempo, pero terminó de tomar forma en Oslo, durante [Convergence](https://convergence.andotherstuff.org/), el encuentro que [And Other Stuff (AOS)](https://andotherstuff.org/) celebra justo antes del Oslo Freedom Forum de la Human Rights Foundation: días de compartir con gente genial y de perfiles muy variados del ecosistema Nostr, que nos permitieron entender a fondo tanto la parte técnica como la humana del protocolo. Volvimos sabiendo exactamente cómo hacerlo. Gracias a AOS por crear ese espacio, y a la **Human Rights Foundation (HRF)** por el ecosistema de libertad y tecnología que lo rodea.

La segunda pieza que lo hizo posible fue la propia comunidad Moodle: [**MoMoPDA**](https://github.com/wilenius/momopda) (*Modular Moodle Plugin Development Assistant*), una colección de guías y prompts para desarrollar plugins de Moodle con asistentes de IA, que conocimos gracias al MoodleMoot de la mano de [Sara Arjona](https://github.com/sarjona/momopda), de Moodle HQ. Nos sirvió de guía para construir el plugin siguiendo las buenas prácticas de la plataforma desde el primer día. Open source ayudando a crear más open source.

auth_nostr es desarrollo 100 % propio de Librería de Satoshi, publicado como software libre (GPL v3 o posterior) en nuestro GitHub:

- **Código:** https://github.com/LibreriadeSatoshi/moodle-auth_nostr
- **Listado oficial:** https://marketplace.moodle.com/plugins/3880

El desarrollo tomó unas ocho semanas de trabajo iterativo (mayo–julio de 2026): del prototipo con verificación Schnorr en PHP puro —sin dependencias externas— a la batería de tests de seguridad, la revisión del equipo de Moodle y la publicación. Es la **primera contribución pública de Librería de Satoshi al ecosistema Moodle**, la plataforma de aprendizaje de código abierto más usada del mundo.

## Ya disponible en el Moodle Marketplace

El plugin fue aprobado por el equipo de revisión de Moodle y está publicado en el **Moodle Marketplace** (la nueva tienda oficial que sustituye al antiguo directorio de plugins), listo para que cualquier institución educativa del mundo lo instale gratis en Moodle 5.1 y 5.2.

Cualquier escuela, universidad o proyecto educativo que quiera ofrecer login soberano y sin contraseñas a su comunidad puede instalarlo hoy — y, como todo lo que hacemos, mejorarlo con nosotros: issues y pull requests son bienvenidos.

## Lo que viene

El login es solo el primer paso. En el propio repositorio ya está trazado el trabajo futuro del plugin:

- **Firma remota con NIP-46 (bunker):** iniciar sesión sin extensión de navegador, delegando la firma en un signer remoto.
- **Login con nsec:** como alternativa para quien no usa extensión, firmando en el navegador sin que la clave privada se envíe nunca al servidor.
- **Vinculación de cuentas:** asociar cuentas Moodle existentes a una identidad Nostr (el campo de perfil ya existe; la lógica completa llegará en una próxima versión).

Y nuestra apuesta más ambiciosa: **mensajería sobre Nostr**. Queremos que los estudiantes que prefieran no usar email puedan recibir los comunicados del campus, sus avances en los cursos, recordatorios y notificaciones directamente en su identidad Nostr. Estamos evaluando el mejor transporte para ello: desde los mensajes directos privados de **NIP-17** —compatibles hoy con la mayoría de clientes Nostr— hasta el [**protocolo Marmot**](https://github.com/marmot-protocol/marmot) (MLS sobre Nostr, la base de la app White Noise), recientemente auditado y con las garantías de cifrado más avanzadas del ecosistema. Identidad soberana no solo para entrar al aula, sino también para comunicarse con ella.

---

*Librería de Satoshi es una comunidad hispanohablante de educación técnica en Bitcoin. Formamos desarrolladores que construyen sobre la red más resistente del mundo.*
