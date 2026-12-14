# Glosario de términos

| **Versión:** | 1.1 (Diciembre-2026) |
|---|---|
| **Autores:** | Marcos Sánchez García |
| **Fecha:** | 30/11/2026 |

Términos del dominio del problema obtenidos por análisis textual de las fuentes del proyecto. Cada término indica de dónde sale. Los términos marcados como ambiguos («Administrador», «Ruta» y «Técnico») no deben usarse sueltos en el resto de la ERS: se sustituyen por el término concreto que indica su descripción.

## Fuentes

| Clave | Fuente |
|---|---|
| **ENT** | Respuestas de la obtención de requisitos (entrevista con el cliente). |
| **ACL x.y** | Aclaraciones del cliente, apartado x.y. |
| **NOT** | Notas tomadas en clase durante la entrevista: recogen indicaciones del cliente/profesor, no decisiones internas del grupo. Citar por apartado o tema. |
| **PLI** | Pliego de condiciones técnicas (enunciado del proyecto). |
| **GRU** | Supuesto adoptado por el grupo donde las fuentes no concretan; se justifica en la lista de supuestos (S1–S11) del README. |
| **Cx / Sx** | Contradicción resuelta o supuesto adoptado: ver la lista al final del README del proyecto. |

## Términos

| Término | Descripción | Fuente |
|---|---|---|
| **Administrador** | Término genérico de las fuentes para el personal que gestiona el portal. En las aclaraciones 2.3 y 2.4 se refiere al superadministrador. En la especificación se usará siempre el rol concreto: gestor de contenidos, gestor de líneas, Rol C o superadministrador. | ENT; ACL 2.3, 2.4; NOT |
| **Afluencia** | Nivel de ocupación de un vehículo, que se consulta en el mapa en tiempo real al seleccionarlo. Se estima con los billetes vendidos en el vehículo durante la expedición y se muestra como baja, media o alta (S6). | ENT; GRU (S6) |
| **Alarma** | Condición definida sobre los datos de la explotación (por ejemplo, un retraso en el paso por una parada) que, al cumplirse, genera un aviso. Solo la crean los gestores de líneas. | ACL 2.2; PLI (SMET) |
| **Autoridad Única del Transporte de Gran Canaria (AUTGC)** | Organismo público responsable del transporte regular de viajeros de la isla y cliente del proyecto. También aparece como «AUT» y, en la entrevista, como «la agencia». | PLI; ENT |
| **Aviso** | Comunicación sobre el estado del servicio (incidencias, cancelaciones, cambios de horario) que se publica en el portal y puede enviarse por SMS a los titulares de tarjeta. La publica el superadministrador o se genera a partir de una alarma. | ENT; ACL 2.3, 4.2, 8.1 |
| **Billete** | Título que da derecho a un viaje en una línea. Se vende de forma física (lo vende el conductor) o telemática. En las fuentes también se llama «ticket». | ENT; ACL 4.4, 9.1 |
| **Blog** | Sección del portal donde se publican las noticias y donde los visitantes pueden comentarlas. | ENT; ACL 6.1 (ver C5) |
| **Bono o descuento** | Bono o descuento aplicable al transporte público que el portal debe informar junto con las tarifas. | PLI, «Información general», p. 18 |
| **Buscador** | Función del portal que localiza contenidos a partir de palabras clave, sin distinguir mayúsculas ni acentos. Busca entradas del blog, incluidas las noticias, y contenidos de los foros. | ENT; ACL 6.4; (C2 resuelta) |
| **Camión de combustible** | Vehículo que Repsol envía a la cochera para repostar los autobuses que lo necesitan. Las fuentes no especifican el tipo de camión. | ACL 10.2; NOT, punto 2.º |
| **Cochera** | Instalación donde se guardan los vehículos al acabar la jornada y donde se hace su revisión diaria. | ENT; ACL 10.1 |
| **Comentario** | Texto que un visitante publica de forma anónima, sin registrarse, en una noticia del blog o en un tema del foro. Se publica al momento, sin moderación previa; el gestor de contenidos puede retirar los inapropiados (S3). | ENT; ACL 6.1, 6.2; GRU (S3) |
| **Condición parametrizable** | Condición del servicio definida mediante variables configurables que el SMET evalúa para conocer el cumplimiento y generar avisos. | PLI, «SMET», pp. 3 y 12 |
| **Conductor** | Persona que conduce un vehículo; pertenece a una empresa operadora. Comunica las incidencias del día, cuya información se considera verídica, y recopila los billetes vendidos de forma física. | ENT; ACL 7.1, 7.2 |
| **Consulta origen-destino** | Petición de un visitante para ir de un origen a un destino. El sistema responde con los itinerarios recomendados y guarda la consulta para las estadísticas. | ENT; ACL 5; PLI |
| **Controlador** | Persona del Dpto. de Control de la Explotación que recibe cada día el resumen de billetes vendidos y decide el ajuste de frecuencia de las líneas; el gestor de líneas aplica el cambio en el sistema (S7). NOT los llama «controladores de las Islas Canarias». | NOT; GRU (S7) |
| **Coste (de un itinerario)** | Precio total de un itinerario recomendado según la tarifa aplicable. Es el criterio de ordenación por defecto de los resultados del planificador de rutas. | ENT; ACL 5.3; NOT |
| **Director del trabajo** | Persona de la AUTGC que supervisa la ejecución del contrato del portal y transmite las instrucciones a la empresa adjudicataria. | PLI |
| **Edición en otro idioma** | Versión del portal en otro idioma, con las mismas funcionalidades y gestión que la edición en español; el sistema debe permitir crear y adaptar ediciones adicionales. | PLI, «Idiomas», p. 17 |
| **Empresa operadora** | Empresa que presta el servicio de transporte regular de viajeros y a la que pertenecen los conductores; en la entrevista, «transportista». El SMET vigila el cumplimiento de sus servicios. | PLI; ENT |
| **Estadísticas (módulo de)** | Parte del sistema, accesible solo para el superadministrador, que muestra cómo se usa el portal: orígenes y destinos más consultados, líneas y paradas más consultadas, contenidos más vistos y número de consultas, por periodo (S8). | ENT; PLI; GRU (S8) |
| **Estado del servicio** | Situación de una expedición respecto a lo planificado: cumplido (en tiempo y forma), con retraso (más de 4 minutos de desfase) o cancelado (una incidencia impide prestarlo). | ENT; ACL 4.2 (ver C1) |
| **Expedición** | Cada viaje concreto que hace un vehículo por el itinerario de una línea, con una hora de inicio planificada. | PLI |
| **Foro** | Sección del portal organizada en temas que crea la AUTGC; los visitantes solo pueden comentar en ellos. | ENT; ACL 6.2 |
| **Frecuencia** | Número de autobuses diarios asignados a una línea. ACL 4.4 indica que se reduce si las ventas quedan por debajo de x y se aumenta si superan y; el aumento puede incluir ampliar el horario de la línea, como indica NOT (C6). | ACL 4.4; NOT (C6 resuelta) |
| **Gestor de contenidos (Rol A)** | Rol de administración que crea, modifica y retira las noticias del blog, los temas del foro y los comentarios inapropiados. En ACL 2.1, «fotos» se interpreta como errata de «foros» (C3). | ENT; ACL 2.1 (C3 resuelta) |
| **Gestor de líneas (Rol B)** | Rol de administración que crea y modifica líneas, paradas, horarios y tarifas, y el único que puede crear alarmas. En las fuentes también se llama «técnico de líneas». | ENT; ACL 2.1, 2.2, 2.4; NOT |
| **GPS** | Dispositivo físico instalado en cada vehículo que envía su posición para actualizar el mapa en tiempo real y las horas estimadas. | ENT; ACL 3.5 |
| **Guagua** | Nombre que se da en Canarias al autobús; es el término que usa el pliego. En la especificación se usará «vehículo». | PLI |
| **Histórico de ventas** | Registro permanente de todas las ventas, físicas y telemáticas, y de las demás operaciones, que se conserva por motivos fiscales. | ENT; ACL 9.1 |
| **Información turística, cultural y de ocio** | Información sobre municipios, playas, naturaleza, fiestas, gastronomía, patrimonio, rutas turísticas y agenda cultural y de ocio de Gran Canaria. | PLI, pp. 20–21 |
| **Hora estimada de llegada** | Hora prevista calculada a partir del GPS. La información del mapa en tiempo real y la estimación hasta el destino descrita por ACL 3.4 se tratan como precisiones complementarias; cada vista debe identificar el punto de llegada. | ENT; ACL 3.4, 4.3 (C4 resuelta) |
| **Hora planificada** | Hora de paso por una parada fijada en el horario de la línea. Es la única que se muestra en la información de la parada. | ENT; ACL 4.3 |
| **Horario** | Conjunto de expediciones de una línea con sus horas planificadas de paso por cada parada. | ENT; PLI |
| **Incidencia** | Suceso que afecta al servicio (accidente, problema en la ruta, pelea…) y que comunica un conductor. Si impide prestar el servicio, se marca la línea como cancelada y se emite un aviso. | ENT; ACL 4.2, 7.1 (C1 resuelta) |
| **Itinerario de línea** | Secuencia ordenada de paradas que recorre una línea, desde la parada inicial hasta la final. | PLI |
| **Itinerario recomendado** | Cada solución que devuelve el planificador de rutas para una consulta origen-destino. Se compone de uno o varios tramos e indica su coste y su tiempo total. | PLI; ENT; ACL 5 |
| **Línea** | Servicio de transporte ordinario identificado por un número y un nombre, con un recorrido, un itinerario de paradas y un horario. | ENT; PLI |
| **Lugar de interés general** | Lugar de la isla —por ejemplo, sanitario, de seguridad, administrativo, cultural o de ocio— para el que se informa de los servicios de transporte público disponibles. | PLI, p. 20 |
| **Mapa en tiempo real** | Mapa interactivo del portal que muestra la posición de todos los vehículos activos de la isla. Permite hacer zoom, desplazarse, seleccionar vehículos y paradas y filtrar por línea. | ENT; ACL 3; NOT |
| **Mecánico** | Persona que cambia los neumáticos en mal estado; acude a la cochera cuando se le avisa. | ENT; ACL 10.3 |
| **Nivel mínimo de combustible** | Porcentaje del depósito, configurable por la AUTGC, por debajo del cual se avisa al proveedor de combustible (S11). | ENT; ACL 10.2; GRU (S11) |
| **Noticia** | Información sobre el transporte, establecida por la comisión de transporte de Canarias, que un gestor de contenidos publica en el blog. Se publica al momento, sin proceso de aprobación. | ENT; ACL 6.3 |
| **Parada** | Punto de la red donde los vehículos recogen y dejan viajeros. Al pulsarla en el mapa se ven sus líneas (con enlace), su detalle, fotos y comentarios. | ENT; ACL 3.3; PLI |
| **Pasarela de pago** | Servicio externo que cobra la recarga online de la tarjeta. | ENT; PLI |
| **Planificador de rutas** | Función del portal que resuelve consultas origen-destino «al estilo Maps», combinando líneas, paradas cercanas y tramos a pie o en taxi. | ENT; ACL 5.1, 5.2; NOT |
| **Portal** | Única aplicación web responsive desde la que se accede a todos los servicios del SIIT y a las herramientas de administración. NOT resuelve C7 a favor de una aplicación. | ACL 1.1; NOT (C7 resuelta); PLI |
| **Proveedor de combustible** | Empresa externa (Repsol) a la que se avisa cuando un vehículo tiene menos combustible del nivel mínimo. Envía un camión, recarga y avisa al técnico de cocheras. | ENT; ACL 10.2 |
| **Proveedor de neumáticos** | Empresa externa (Michelin) que envía a la cochera un neumático con las características necesarias cuando uno está en mal estado. | ENT; ACL 10.3 |
| **Proveedor de SMS** | Servicio externo que envía los avisos por SMS al teléfono asociado a una tarjeta. | GRU (a partir de ACL 8.1) |
| **Punto de venta** | Lugar físico donde se dan de alta las tarjetas y se registran el teléfono y el tipo de perfil del titular. | GRU (a partir de ENT y ACL 8) |
| **Recarga** | Operación por la que se añade saldo a una tarjeta. Por internet se hace indicando el número de tarjeta y pagando en la pasarela de pago, sin registrarse. | ENT; ACL 1.2; PLI |
| **Recorrido** | Trazado sobre el mapa que sigue una línea entre su parada inicial y la final. | ENT; PLI |
| **Retraso** | Desfase de más de 4 minutos entre la hora real de paso y la hora planificada. | ENT; ACL 4.2 |
| **Revisión diaria** | Inspección ocular de neumáticos y combustible que hace el técnico de cocheras a cada vehículo al llegar a la cochera. | ENT; ACL 10.1; NOT |
| **Rol C** | Rol de administración que reúne los permisos del gestor de contenidos (Rol A) y del gestor de líneas (Rol B). | ENT; ACL 2.1 |
| **Ruta** | Término ambiguo en las fuentes: en el mapa se refiere al recorrido de una línea y en el planificador, a un itinerario recomendado. En la especificación se usarán esos dos términos. | ENT; ACL 3.2, 5.1; NOT |
| **SIIT** | Sistema Interactivo de Información del Transporte: la parte del sistema orientada al viajero (portal, mapa, líneas y paradas, planificador de rutas, recarga, blog y foro). | PLI |
| **SMET** | Sistema de Monitorización de la Explotación del Transporte: la parte del sistema orientada a la AUTGC, que registra y vigila el cumplimiento del servicio (retrasos, incidencias, alarmas y avisos). | PLI |
| **Superadministrador** | Rol de administración de nivel superior: puede cambiar horarios y tarifas, poner avisos y publicar o retirar noticias y foros, y es el único con acceso al módulo de estadísticas. En las aclaraciones aparece como «administrador». | ENT; ACL 2.3, 2.4 |
| **Tarifa** | Precio de un billete según el tipo de perfil de la tarjeta: normal (nominal), estudiante o senior. La modifican los gestores de líneas y el superadministrador. | ENT; ACL 2.4 |
| **Tarjeta de transporte** | Tarjeta física y personal que solo se da de alta de forma presencial. Tiene asociados un teléfono para avisos por SMS y el tipo de perfil del titular. En el pliego, «tarjeta única de pago» o «título único». | ENT; ACL 8.1, 8.2; PLI |
| **Técnico** | Término ambiguo en las fuentes: según el contexto se refiere al gestor de contenidos (escribe las noticias), al gestor de líneas («técnico de líneas») o al técnico de cocheras. En la especificación se usará el rol concreto. | ENT; ACL 2.4, 6.3, 10.1; NOT |
| **Técnico de cocheras** | Persona especializada que hace la revisión diaria de los vehículos y comprueba la recarga de combustible. | ENT; ACL 10.1, 10.2 |
| **Tema (del foro)** | Hilo de discusión que crea la AUTGC en el foro y en el que los visitantes pueden comentar. En la entrevista, «topic». | ENT; ACL 6.2 |
| **Tiempo a pie** | Tiempo que tarda el viajero en ir andando hasta una parada o desde ella hasta el destino. Se suma al tiempo total del itinerario recomendado. | ENT; ACL 5.2 |
| **Tipo de perfil** | Categoría del titular de la tarjeta que determina su tarifa: normal, estudiante o senior. Se registra al dar de alta la tarjeta y queda asociada a cada venta. | ENT; ACL 8.2 |
| **Tramo** | Parte de un itinerario recomendado que se hace con un solo medio (una línea, a pie o en taxi), con un punto de inicio y uno de fin. El pliego también lo llama «etapa». | PLI; ACL 5.2 |
| **Transbordo** | Cambio de línea que puede formar parte de un itinerario; cada cambio exige comprar un billete nuevo, pues no existe transbordo integrado. El resultado debe informar del número de transbordos. | ACL 5.4; NOT, punto 1.º; PLI, pp. 18–19 |
| **Transporte no ordinario** | Medio sin itinerario fijo que el planificador de rutas combina con las líneas: a pie, taxi y tren (S2). | ENT; ACL 4.1, 5.3; GRU (S2) |
| **Transporte ordinario** | Servicio regular con itinerario: líneas, paradas, horarios planificados y posición en tiempo real. | ENT; ACL 4.1 |
| **Umbrales de ventas (x, y)** | Valores con los que se compara cada día el número de billetes vendidos de una línea: por debajo de x se reducen los autobuses y por encima de y se amplía el servicio (C6). Son parámetros configurables por línea (S1). | ACL 4.4; NOT; GRU (S1) |
| **Vehículo** | Unidad de transporte ordinario (guagua) equipada con GPS. Aparece en el mapa en tiempo real y se revisa cada día en la cochera. | ENT; ACL 3.5, 10.1 |
| **Venta** | Operación de venta de billetes o de recarga de una tarjeta, física o telemática. Queda asociada al tipo de perfil de la tarjeta y se guarda en el histórico de ventas. | ENT; ACL 4.4, 8.2, 9.1 |
| **Visitante** | Cualquier persona que usa el portal sin registrarse: consulta la información, usa el planificador de rutas, comenta en el blog y el foro y recarga su tarjeta. | ENT; ACL 1.2 |
