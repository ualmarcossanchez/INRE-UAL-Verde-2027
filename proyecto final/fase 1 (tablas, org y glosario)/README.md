# Especificación de requisitos del software: Portal web y sistema de información del transporte público de Gran Canaria (SIIT + SMET)

Proyecto final de la asignatura *Ingeniería de Requisitos* (Universidad de Almería), realizado por el grupo **INRE-UAL-Verde-2027**. Todos los archivos del proyecto (diagramas, tablas y fuentes) están en la carpeta [`Archivos_Proyecto`](Archivos_Proyecto).

## Equipo

| Integrante | Contacto |
|---|---|
| Fernando Sastre Guil | fsg399@inlumine.ual.es |
| Emilio Murillo Cortés | emc737@inlumine.ual.es |
| Marcos Sánchez García | msg802@inlumine.ual.es |
| Javier Zúñiga Carmona | javiizc05@gmail.com |

---

## Hoja de revisión

| Fecha | Versión | Descripción | Autor |
|---|---|---|---|
| 30/11/2026 | 1.0 | Dominio del problema: organigrama y glosario | Marcos Sánchez García |
| 07/12/2026 | 2.0 | Objetivos del negocio, requisitos no funcionales y casos de uso | Grupo INRE-UAL-Verde-2027 |
| 14/12/2026 | 3.0 | Modelos de procesos de negocio (BPMN, incluida la gestión de incidencias), requisitos funcionales, requisitos de información y versión final de la ERS | Grupo INRE-UAL-Verde-2027 |

---

## Contenidos

1. [Introducción](#1-introducción)
2. [Información del dominio del problema](#2-información-del-dominio-del-problema)
   1. [Organigrama](#21-organigrama)
   2. [Glosario de términos](#22-glosario-de-términos)
3. [Necesidades del negocio](#3-necesidades-del-negocio)
   1. [Objetivos del negocio](#31-objetivos-del-negocio)
   2. [Modelos de procesos de negocio](#32-modelos-de-procesos-de-negocio)
      1. [Diagramas BPMN](#321-diagramas-bpmn)
      2. [Sub-procesos](#322-sub-procesos)
      3. [Tareas](#323-tareas)
4. [Requisitos del sistema a desarrollar](#4-requisitos-del-sistema-a-desarrollar)
   1. [Requisitos](#41-requisitos)
   2. [Casos de uso](#42-casos-de-uso)
      1. [Lista de diagramas de casos de uso del modelo](#421-lista-de-diagramas-de-casos-de-uso-del-modelo)
      2. [Diagramas de casos de uso](#422-diagramas-de-casos-de-uso)
      3. [Lista general de casos de uso y actores del proyecto](#423-lista-general-de-casos-de-uso-y-actores-del-proyecto)
      4. [Detalle de los casos de uso](#424-detalle-de-los-casos-de-uso)
   3. [Diagramas de clases asociados a los requisitos de información](#43-diagramas-de-clases-asociados-a-los-requisitos-de-información)
5. [Apéndices](#5-apéndices)

---

## 1. Introducción

Este documento especifica los requisitos del software que la Autoridad Única del Transporte de Gran Canaria (AUTGC) contrata para informar al viajero del transporte público regular de la isla y para supervisar su explotación. El sistema se compone de dos partes:

- **SIIT (Sistema Interactivo de Información del Transporte):** la parte orientada al viajero. Es un portal web único y *responsive* desde el que se consulta el mapa en tiempo real, las líneas, las paradas, los horarios y las tarifas, se usa el planificador de rutas, se recarga la tarjeta de transporte y se participa en el blog y en el foro.
- **SMET (Sistema de Monitorización de la Explotación del Transporte):** la parte orientada a la AUTGC. Registra y vigila el cumplimiento del servicio (retrasos, incidencias, alarmas y avisos), ajusta la frecuencia de las líneas según las ventas y da soporte al mantenimiento diario de los vehículos en las cocheras.

Los requisitos se han obtenido del pliego de condiciones técnicas, de la entrevista con el cliente, de sus aclaraciones y de las notas tomadas en clase. Las claves con las que se citan son:

| Clave | Fuente |
|---|---|
| **ENT** | Respuestas de la obtención de requisitos (entrevista con el cliente). |
| **ACL x.y** | Aclaraciones del cliente, apartado x.y. |
| **NOT** | Notas tomadas en clase durante la entrevista: recogen indicaciones del cliente/profesor, no decisiones internas del grupo. Citar por apartado o tema. |
| **PLI** | Pliego de condiciones técnicas (enunciado del proyecto). |
| **GRU** | Supuesto adoptado por el grupo donde las fuentes no concretan; se justifica en la lista de supuestos (S1–S11) del README. |
| **Cx / Sx** | Contradicción resuelta o supuesto adoptado: ver la lista al final del README del proyecto. |

---

## 2. Información del dominio del problema

### 2.1. Organigrama

<img width="2339" height="1008" alt="image" src="https://github.com/user-attachments/assets/aed34875-f8c6-4961-881f-5afa5a60d2ee" />

El profesor indicó que no tenemos datos reales de la empresa, así que el organigrama es **ficticio**. Supuestos tomados:

- Solo la AUTGC y el director del trabajo salen del pliego; las áreas y departamentos son inventados.
- Los roles del sistema (Rol A, Rol B, Rol C y superadministrador) se han situado de forma provisional según sus funciones. El diagrama no atribuye jefatura al Rol C.
- Los conductores pertenecen a las empresas operadoras, porque ENT habla de «los conductores de los transportistas».
- Debajo del organigrama se muestran las entidades externas que colaboran con la AUTGC: las empresas operadoras (con sus conductores), el proveedor de combustible (Repsol), el proveedor de neumáticos (Michelin), la pasarela de pago y el proveedor de SMS.
- Los controladores se sitúan en el Dpto. de Control de la Explotación y los mecánicos en el taller del Dpto. de Flota y Cocheras (supuesto S7). NOT confirma la intervención de los controladores de las Islas Canarias en el ajuste de frecuencias.

### 2.2. Glosario de términos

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

El glosario también está en [`glosario.md`](Archivos_Proyecto/glosario.md).

---

## 3. Necesidades del negocio

### 3.1. Objetivos del negocio

| ID | Objetivo | Importancia | Estado |
|---|---|---|---|
| OBJ-01 | Informar al viajero sobre el servicio de transporte | Vital | Aceptado |
| OBJ-02 | Facilitar la planificación de viajes origen-destino | Vital | Aceptado |
| OBJ-03 | Facilitar la recarga de la tarjeta y registrar las ventas | Muy importante | Aceptado |
| OBJ-04 | Monitorizar el cumplimiento del servicio | Muy importante | Aceptado |
| OBJ-05 | Ajustar la oferta de servicio a la demanda | Importante | Aceptado |
| OBJ-06 | Mantener la flota operativa | Muy importante | Aceptado |
| OBJ-07 | Analizar el uso del portal | Importante | Aceptado |

#### OBJ-01 — Informar al viajero sobre el servicio de transporte

| **OBJ-01** | **Informar al viajero sobre el servicio de transporte** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • PLI: objeto del concurso, A. SIIT e «Información a suministrar», pp. 18–21<br>• ENT<br>• ACL 1.2, 3, 4.3, 6, 8.1 |
| **Referencias:** | • Actores: visitante, gestor de contenidos, gestor de líneas, superadministrador<br>• Mapa en tiempo real, línea, parada, horario, noticia, foro, aviso, bono o descuento, información turística y lugar de interés |
| **Descripción:** | El sistema deberá permitir a cualquier visitante, sin registrarse, consultar información actualizada sobre el transporte público regular de Gran Canaria —operadores, líneas, recorridos, paradas, horarios planificados, tarifas, bonos y descuentos, y posición en tiempo real de los vehículos—, además de información turística, cultural y de ocio sobre la isla y sus lugares de interés, así como noticias, foros y avisos sobre el estado del servicio. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Incluye el mapa en tiempo real (GPS) y la comunicación con el viajero (blog, foro y avisos por SMS). El personal de administración mantiene la información actualizada según su rol. |

#### OBJ-02 — Facilitar la planificación de viajes origen-destino

| **OBJ-02** | **Facilitar la planificación de viajes origen-destino** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • PLI: «Consultas origen-destino», pp. 18–19<br>• ENT<br>• ACL 5.1–5.4<br>• NOT, punto 1.º |
| **Referencias:** | • Actor: visitante<br>• Consulta origen-destino, itinerario recomendado, tramo, tiempo a pie, coste, transbordo |
| **Descripción:** | El sistema deberá calcular, para un origen y un destino, los itinerarios recomendados que combinen líneas de transporte ordinario y medios no ordinarios (a pie, taxi), teniendo en cuenta el tiempo a pie hasta las paradas. Deberá mostrar las condiciones asociadas a cada itinerario y el número de transbordos. Los resultados se ordenarán por defecto por coste y el visitante podrá cambiar el criterio, por ejemplo, para ordenarlos por hora estimada de llegada al destino. Un itinerario puede cambiar de línea, pero cada cambio exige comprar un billete nuevo. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Alcance exclusivo recogido en NOT, punto 1.º. PLI solicita informar el número de transbordos; ACL 5.4 y NOT indican que cada cambio de línea exige un billete nuevo. Supuestos adoptados: S2 (transportes no ordinarios), S4 (horarios planificados y hora estimada) y S5 (contenido de las «condiciones» de un itinerario). |

#### OBJ-03 — Facilitar la recarga de la tarjeta y registrar las ventas

| **OBJ-03** | **Facilitar la recarga de la tarjeta y registrar las ventas** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • PLI: «Comercio electrónico» y «Pagos de servicios de transporte»<br>• ENT<br>• ACL 1.2, 8 y 9 |
| **Referencias:** | • Actores: visitante, conductor, pasarela de pago<br>• Tarjeta de transporte, recarga, tarifa, tipo de perfil, venta, histórico de ventas |
| **Descripción:** | El sistema deberá permitir recargar la tarjeta de transporte por internet indicando su número y pagando a través de una pasarela de pago, sin registrarse, y registrar todas las ventas, físicas y telemáticas, asociadas al tipo de perfil de la tarjeta (normal, estudiante o senior). |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | El histórico se conserva por motivos fiscales. La tarjeta solo se da de alta de forma presencial, donde se registra el teléfono para los avisos por SMS; su tratamiento sigue la LOPD (S9). |

#### OBJ-04 — Monitorizar el cumplimiento del servicio

| **OBJ-04** | **Monitorizar el cumplimiento del servicio** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • PLI: B. SMET<br>• ENT<br>• ACL 2.2, 4.2 y 7 |
| **Referencias:** | • Actores: conductor, gestor de líneas, superadministrador<br>• Estado del servicio, retraso, incidencia, alarma, aviso |
| **Descripción:** | El sistema deberá permitir a la AUTGC conocer, en tiempo real y de forma histórica, el grado de cumplimiento de lo planificado: servicios cumplidos, retrasos de más de 4 minutos e incidencias comunicadas por los conductores, generando alarmas y avisos cuando sea necesario. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Corresponde al SMET del pliego. C1 está resuelta: si un problema detiene la línea, se registra la cancelación y se emite un aviso (ENT; ACL 4.2). |

#### OBJ-05 — Ajustar la oferta de servicio a la demanda

| **OBJ-05** | **Ajustar la oferta de servicio a la demanda** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • ENT<br>• ACL 4.4<br>• NOT, bloque «Reordenación diaria» |
| **Referencias:** | • Proceso de negocio «Ajuste diario de frecuencias»<br>• Actores: controladores, conductor<br>• Frecuencia y umbrales de ventas |
| **Descripción:** | El sistema deberá recopilar al cierre de cada día los billetes vendidos de forma física y telemática y enviar el resumen a los controladores de las Islas Canarias para que ajusten la frecuencia de cada línea según los umbrales de ventas. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Los umbrales x e y son parámetros configurables por línea (S1). Los controladores deciden el ajuste y el gestor de líneas lo aplica en el sistema (S7). Superar y amplía el servicio: más autobuses diarios y, si hace falta, un horario más amplio (C6). Las estadísticas se especifican en OBJ-07. |

#### OBJ-06 — Mantener la flota operativa

| **OBJ-06** | **Mantener la flota operativa** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • ENT<br>• ACL 10.1–10.3<br>• NOT, punto 2.º |
| **Referencias:** | • Proceso de negocio «Mantenimiento diario en cocheras»<br>• Actores: técnico de cocheras, mecánico, proveedor de combustible (Repsol), proveedor de neumáticos (Michelin)<br>• Revisión diaria, nivel mínimo de combustible |
| **Descripción:** | El sistema deberá dar soporte a la revisión diaria de los vehículos en la cochera, registrando el estado de los neumáticos y del combustible y coordinando los avisos al proveedor de combustible, al proveedor de neumáticos y al mecánico, para que todos los vehículos estén en condiciones de prestar servicio. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Alcance exclusivo recogido en NOT, punto 2.º. El técnico registra la revisión en el sistema, que envía automáticamente los avisos a Repsol, a Michelin y al mecánico (S10). El nivel mínimo de combustible es configurable (S11). |

#### OBJ-07 — Analizar el uso del portal

| **OBJ-07** | **Analizar el uso del portal** |
|---|---|
| **Versión:** | 1.1 (Diciembre-2026) |
| **Autores:** | Marcos Sánchez García |
| **Fuentes:** | • PLI: «Consultas estadísticas», p. 21<br>• ENT, apartado final sobre estadísticas |
| **Referencias:** | • Actor: superadministrador (único perfil con acceso)<br>• Consultas origen-destino, información solicitada, módulo de estadísticas |
| **Descripción:** | El sistema deberá permitir exclusivamente al superadministrador consultar estadísticas sobre el uso del portal, como los orígenes y destinos más solicitados y la información más consultada, para orientar la mejora continua de los servicios ofrecidos. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Se separa el análisis del portal del ajuste diario de frecuencias de OBJ-05. Las estadísticas concretas se recogen en S8. |

### 3.2. Modelos de procesos de negocio

#### 3.2.1. Diagramas BPMN

Los tres procesos de negocio se han modelado con **diagrams.net** y se han exportado como `.svg`.

##### Mantenimiento diario en cocheras

Cada día, al llegar a la cochera, el técnico de cocheras revisa los neumáticos y el combustible de cada vehículo y anota el resultado. Si algún vehículo tiene menos combustible del nivel mínimo, se avisa a Repsol, que lleva el camión de combustible, recarga los vehículos y avisa al técnico para que vuelva a revisarlos. Si algún neumático está en mal estado, se avisa a Michelin para que envíe los neumáticos necesarios y al mecánico para que acuda a la cochera; cuando han llegado los neumáticos, el mecánico los cambia y el técnico revisa el cambio.

<img width="1474" height="1814" alt="image" src="https://github.com/user-attachments/assets/761c5738-204a-4192-97c9-3e3db9cb21ba" />

##### Ajuste diario de frecuencia de líneas

Al final del día, los conductores cuentan los billetes físicos vendidos y los suben al sistema. El sistema los registra, obtiene las ventas online del día, calcula el total por línea y envía el resumen a los controladores. Para cada línea, si vende menos de x billetes, se reduce su frecuencia; si vende más de y billetes, se amplía su servicio (más autobuses y, si hace falta, más horario). El gestor de líneas recibe la decisión y actualiza los horarios.

<img width="1023" height="1282" alt="image" src="https://github.com/user-attachments/assets/397a48c0-07ab-43e4-aba4-02d4e6db658a" />

##### Gestión de incidencias

Cuando un conductor identifica una incidencia o un accidente durante el servicio, anota la línea, el vehículo, el lugar y el tipo de incidencia y se lo comunica al sistema. El sistema la registra en la línea y el vehículo del día, la muestra en el mapa en tiempo real y se la notifica al gestor de líneas. El gestor la revisa: si impide prestar el servicio, marca la línea como cancelada y crea el aviso de cancelación; si no lo impide pero el retraso es de más de 4 minutos, crea un aviso de retraso; en otro caso, la incidencia solo queda registrada. El aviso se envía al sistema, que lo publica en el portal, marca la línea en el mapa y pide al proveedor de SMS que lo envíe a los teléfonos de las tarjetas de la línea.

<img width="2803" height="1053" alt="image" src="https://github.com/user-attachments/assets/52ce5d12-bddc-4682-a240-af01b15f120a" />

#### 3.2.2. Sub-procesos

| Nombre | Descripción |
|---|---|
| Mantenimiento diario en cocheras | Revisión diaria de neumáticos y combustible de cada vehículo y coordinación con el proveedor de combustible (Repsol), el proveedor de neumáticos (Michelin) y el mecánico para que todos los vehículos estén en condiciones de prestar servicio (OBJ-06). Participantes: técnico de cocheras, Repsol, Michelin y mecánico. |
| Ajuste diario de frecuencia de líneas | Recopilación al cierre del día de los billetes vendidos de forma física y telemática, comparación con los umbrales x e y de cada línea y ajuste de su frecuencia (OBJ-05). Participantes: conductores, sistema, controladores y gestor de líneas. |
| Gestión de incidencias | Comunicación de las incidencias y accidentes del servicio por parte del conductor, registro y publicación en el mapa, decisión del gestor de líneas sobre cancelación o retraso y envío del aviso por el portal y por SMS (OBJ-04). Participantes: conductor, sistema, gestor de líneas y proveedor de SMS. |

#### 3.2.3. Tareas

##### Mantenimiento diario en cocheras

| Tarea | Participante | Descripción |
|---|---|---|
| Revisar neumáticos | Técnico cochera | Inspección ocular del estado de los neumáticos de cada vehículo al llegar a la cochera. |
| Revisar Gasolina | Técnico cochera | Comprobación del nivel de combustible de cada vehículo respecto al nivel mínimo configurado. |
| Anotar en incidencias de cada vehículo | Técnico cochera | Registro en el sistema del resultado de la revisión de cada vehículo. |
| Volver a revisar el combustible de los vehículos | Técnico cochera | Nueva comprobación del combustible después de que Repsol avise de que ha recargado. |
| Revisión superficial del cambio de neumáticos | Técnico cochera | Comprobación de que el mecánico ha cambiado correctamente los neumáticos. |
| Llevar camión cisterna con el combustible al taller | REPSOL | Repsol envía el camión de combustible a la cochera. |
| Recargar vehículos a los que les falta combustible | REPSOL | Repsol reposta los vehículos que están por debajo del nivel mínimo. |
| Prepara neumáticos | MICHELIN | Michelin prepara los neumáticos con las características indicadas en el aviso. |
| Enviar neumáticos | MICHELIN | Michelin envía los neumáticos a la cochera. |
| Desplazarse a la cochera | Mecánico | El mecánico acude a la cochera tras recibir el aviso. |
| Cambiar neumáticos | Mecánico | El mecánico cambia los neumáticos en mal estado cuando han llegado los nuevos. |

##### Ajuste diario de frecuencia de líneas

| Tarea | Participante | Descripción |
|---|---|---|
| Contar billetes físicos vendidos | Conductores | Cada conductor cuenta al final de la jornada los billetes vendidos de forma física. |
| Registrar los billetes físicos vendidos en el sistema | Sistema | El sistema guarda las ventas físicas comunicadas por los conductores. |
| Calcular el total de billetes vendidos por línea | Sistema | El sistema suma las ventas físicas y las telemáticas de cada línea. |
| Obtener las ventas online del día | Sistema | El sistema recupera las ventas telemáticas (recargas y billetes por internet) del día. |
| Revisar el resumen de venta de cada línea | Controladores | Los controladores comparan las ventas de cada línea con los umbrales x e y. |
| Reducir el número de frecuencia de autobuses en esa línea | Controladores | Si la línea vende menos de x billetes, se reduce el número de autobuses diarios. |
| Ampliar el servicio de la línea (más autobuses y, si hace falta, más horario) | Controladores | Si la línea vende más de y billetes, se amplía su servicio. |
| Actualizar los horarios de las líneas de autobuses | Gestor de líneas | El gestor de líneas aplica en el sistema el ajuste decidido por los controladores. |

##### Gestión de incidencias

| Tarea | Participante | Descripción |
|---|---|---|
| Identificar la incidencia o el accidente en la ruta | Conductor | El conductor detecta la incidencia durante el servicio. |
| Anotar línea, vehículo, lugar y tipo de incidencia | Conductor | El conductor recoge los datos de la incidencia antes de comunicarla. |
| Registrar la incidencia en la línea y el vehículo del día | Sistema | El sistema guarda la incidencia asociada a la línea y al vehículo del día. |
| Mostrar la incidencia en el mapa en tiempo real | Sistema | El sistema publica la incidencia en el mapa del portal. |
| Revisar la incidencia comunicada | Gestor de líneas | El gestor de líneas valora la incidencia recibida. |
| Marcar la línea como cancelada | Gestor de líneas | Si la incidencia impide prestar el servicio, el gestor cancela la línea. |
| Crear aviso de cancelación de la línea | Gestor de líneas | El gestor crea el aviso que informa de la cancelación. |
| Crear aviso de retraso de la línea | Gestor de líneas | Si el retraso es de más de 4 minutos, el gestor crea el aviso de retraso. |
| Publicar el aviso en el portal y marcar la línea en el mapa | Sistema | El sistema publica el aviso recibido del gestor y señala la línea en el mapa. |
| Enviar SMS a los teléfonos de las tarjetas de la línea | Proveedor de SMS | El proveedor envía el aviso por SMS a los teléfonos asociados a las tarjetas de la línea. |

---

## 4. Requisitos del sistema a desarrollar

### 4.1. Requisitos

#### Requisitos funcionales

Requisitos funcionales del sistema, obtenidos de los objetivos del negocio y de los casos de uso. Cada requisito indica los objetivos, los casos de uso y los requisitos de información con los que está relacionado. Entre todos cubren los 103 casos de uso.

| ID | Requisito funcional | Grupo | Importancia |
|---|---|---|---|
| [RF-01](#rf-01--mapa-en-tiempo-real) | Mapa en tiempo real | Información al viajero | Vital |
| [RF-02](#rf-02--afluencia-de-los-vehículos) | Afluencia de los vehículos | Información al viajero | Importante |
| [RF-03](#rf-03--información-de-las-líneas) | Información de las líneas | Información al viajero | Vital |
| [RF-04](#rf-04--información-de-las-paradas) | Información de las paradas | Información al viajero | Vital |
| [RF-05](#rf-05--consulta-de-tarifas-y-bonos) | Consulta de tarifas y bonos | Información al viajero | Muy importante |
| [RF-06](#rf-06--consulta-de-avisos) | Consulta de avisos | Información al viajero | Muy importante |
| [RF-07](#rf-07--información-turística-y-lugares-de-interés) | Información turística y lugares de interés | Información al viajero | Importante |
| [RF-08](#rf-08--planificación-de-viajes-origen-destino) | Planificación de viajes origen-destino | Planificador de rutas | Vital |
| [RF-09](#rf-09--ordenación-de-los-itinerarios-recomendados) | Ordenación de los itinerarios recomendados | Planificador de rutas | Vital |
| [RF-10](#rf-10--visualización-e-impresión-del-itinerario) | Visualización e impresión del itinerario | Planificador de rutas | Importante |
| [RF-11](#rf-11--recarga-online-de-la-tarjeta) | Recarga online de la tarjeta | Recarga y ventas | Vital |
| [RF-12](#rf-12--blog-y-comentarios-de-noticias) | Blog y comentarios de noticias | Blog, foro y buscador | Importante |
| [RF-13](#rf-13--foro) | Foro | Blog, foro y buscador | Importante |
| [RF-14](#rf-14--buscador-de-contenidos) | Buscador de contenidos | Blog, foro y buscador | Importante |
| [RF-15](#rf-15--acceso-del-personal-por-roles) | Acceso del personal por roles | Administración | Vital |
| [RF-16](#rf-16--gestión-de-noticias) | Gestión de noticias | Administración de contenidos | Muy importante |
| [RF-17](#rf-17--gestión-de-temas-del-foro) | Gestión de temas del foro | Administración de contenidos | Importante |
| [RF-18](#rf-18--retirada-de-comentarios-inapropiados) | Retirada de comentarios inapropiados | Administración de contenidos | Importante |
| [RF-19](#rf-19--gestión-de-lugares-de-interés) | Gestión de lugares de interés | Administración de contenidos | Importante |
| [RF-20](#rf-20--gestión-de-líneas) | Gestión de líneas | Red de transporte | Vital |
| [RF-21](#rf-21--umbrales-de-ventas-por-línea) | Umbrales de ventas por línea | Red de transporte | Importante |
| [RF-22](#rf-22--gestión-de-paradas) | Gestión de paradas | Red de transporte | Vital |
| [RF-23](#rf-23--gestión-de-horarios) | Gestión de horarios | Red de transporte | Vital |
| [RF-24](#rf-24--gestión-de-tarifas) | Gestión de tarifas | Red de transporte | Muy importante |
| [RF-25](#rf-25--gestión-de-bonos-y-descuentos) | Gestión de bonos y descuentos | Red de transporte | Importante |
| [RF-26](#rf-26--gestión-de-vehículos) | Gestión de vehículos | Red de transporte | Muy importante |
| [RF-27](#rf-27--gestión-de-alarmas) | Gestión de alarmas | Explotación (SMET) | Muy importante |
| [RF-28](#rf-28--comunicación-de-incidencias-y-cancelación-del-servicio) | Comunicación de incidencias y cancelación del servicio | Explotación (SMET) | Vital |
| [RF-29](#rf-29--consulta-de-incidencias) | Consulta de incidencias | Explotación (SMET) | Importante |
| [RF-30](#rf-30--seguimiento-por-gps-y-estado-del-servicio) | Seguimiento por GPS y estado del servicio | Explotación (SMET) | Vital |
| [RF-31](#rf-31--activación-de-alarmas) | Activación de alarmas | Explotación (SMET) | Muy importante |
| [RF-32](#rf-32--monitorización-del-cumplimiento) | Monitorización del cumplimiento | Explotación (SMET) | Muy importante |
| [RF-33](#rf-33--gestión-de-avisos-y-envío-por-sms) | Gestión de avisos y envío por SMS | Explotación (SMET) | Muy importante |
| [RF-34](#rf-34--gestión-de-tarjetas-de-transporte) | Gestión de tarjetas de transporte | Ventas y frecuencias | Muy importante |
| [RF-35](#rf-35--registro-de-billetes-vendidos-de-forma-física) | Registro de billetes vendidos de forma física | Ventas y frecuencias | Muy importante |
| [RF-36](#rf-36--resumen-diario-de-ventas-y-decisión-de-ajuste) | Resumen diario de ventas y decisión de ajuste | Ventas y frecuencias | Importante |
| [RF-37](#rf-37--aplicación-del-ajuste-de-frecuencia) | Aplicación del ajuste de frecuencia | Ventas y frecuencias | Importante |
| [RF-38](#rf-38--histórico-de-ventas) | Histórico de ventas | Ventas y frecuencias | Muy importante |
| [RF-39](#rf-39--revisión-diaria-de-los-vehículos) | Revisión diaria de los vehículos | Mantenimiento en cocheras | Vital |
| [RF-40](#rf-40--recarga-de-combustible) | Recarga de combustible | Mantenimiento en cocheras | Vital |
| [RF-41](#rf-41--cambio-de-neumáticos) | Cambio de neumáticos | Mantenimiento en cocheras | Vital |
| [RF-42](#rf-42--consulta-y-corrección-de-revisiones) | Consulta y corrección de revisiones | Mantenimiento en cocheras | Importante |
| [RF-43](#rf-43--nivel-mínimo-de-combustible) | Nivel mínimo de combustible | Mantenimiento en cocheras | Importante |
| [RF-44](#rf-44--estadísticas-de-uso-del-portal) | Estadísticas de uso del portal | Estadísticas | Importante |

##### Información al viajero

###### RF-01 — Mapa en tiempo real

| **RF-01** | **Mapa en tiempo real** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 3, 3.4, 3.5; PLI pp. 8–9 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-001 Consultar mapa en tiempo real; UC-002 Filtrar mapa por línea; UC-003 Consultar vehículo en el mapa<br>• Requisitos de información: INF-016 VEHICULO; INF-017 REGISTRO_PASO; INF-005 LINEA; INF-006 PARADA |
| **Descripción:** | El sistema deberá mostrar a cualquier visitante, sin registrarse, un mapa de Gran Canaria con la posición actual de los vehículos activos, enviada por su GPS, y las paradas. El visitante podrá hacer zoom, desplazarse, filtrar por línea y seleccionar un vehículo para ver su línea, su próxima parada y la hora estimada de llegada a ella. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Si un vehículo deja de enviar datos, se muestra su última posición con la hora en que se recibió. |

###### RF-02 — Afluencia de los vehículos

| **RF-02** | **Afluencia de los vehículos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; S6 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-003 Consultar vehículo en el mapa<br>• Requisitos de información: INF-016 VEHICULO; INF-013 VENTA |
| **Descripción:** | El sistema deberá mostrar la afluencia de cada vehículo (baja, media o alta), estimada con los billetes vendidos en el vehículo durante la expedición. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Si no hay datos de ventas de la expedición, la afluencia se muestra como «sin datos». |

###### RF-03 — Información de las líneas

| **RF-03** | **Información de las líneas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; PLI pp. 9 y 18 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-005 Consultar información de la línea<br>• Requisitos de información: INF-005 LINEA; INF-007 ITINERARIO_PARADA; INF-008 HORARIO; INF-009 PASO_PLANIFICADO; INF-011 TARIFA; INF-018 AVISO |
| **Descripción:** | El sistema deberá mostrar de cada línea su número, nombre, empresa operadora, recorrido en el mapa, itinerario de paradas, horario según el tipo de día, tarifas según el tipo de perfil y avisos activos. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Si la línea está cancelada, se destaca al principio junto con el aviso. |

###### RF-04 — Información de las paradas

| **RF-04** | **Información de las paradas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 3.3, 4.3; PLI p. 9 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-004 Consultar información de la parada<br>• Requisitos de información: INF-006 PARADA; INF-009 PASO_PLANIFICADO; INF-027 COMENTARIO |
| **Descripción:** | El sistema deberá mostrar de cada parada su nombre, dirección, municipio, fotos y comentarios, las líneas que pasan por ella con un enlace a cada una y sus próximas horas planificadas de paso. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | En la parada solo se muestran horas planificadas (ACL 4.3); la hora estimada se ve en el vehículo y en el planificador. |

###### RF-05 — Consulta de tarifas y bonos

| **RF-05** | **Consulta de tarifas y bonos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.4, 5.4; PLI p. 18 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-006 Consultar tarifas y bonos<br>• Requisitos de información: INF-010 TIPO_TARJETA; INF-011 TARIFA; INF-035 BONO; INF-036 BONO_TIPO_TARJETA |
| **Descripción:** | El sistema deberá mostrar las tarifas vigentes de cada línea según el tipo de perfil (normal, estudiante o senior) y los bonos y descuentos con sus condiciones. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Debe indicarse que cada cambio de línea exige un billete nuevo, porque no hay transbordo integrado. |

###### RF-06 — Consulta de avisos

| **RF-06** | **Consulta de avisos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 4.2, 8.1 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte; OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-007 Consultar avisos<br>• Requisitos de información: INF-018 AVISO; INF-019 AVISO_LINEA |
| **Descripción:** | El sistema deberá mostrar los avisos activos sobre el estado del servicio (incidencias, cancelaciones y cambios de horario), con las líneas afectadas, y permitir filtrarlos por línea. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-07 — Información turística y lugares de interés

| **RF-07** | **Información turística y lugares de interés** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI pp. 20–21 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-008 Consultar información turística y lugares de interés<br>• Requisitos de información: INF-029 LUGAR_INTERES |
| **Descripción:** | El sistema deberá mostrar información turística, cultural y de ocio de la isla y los lugares de interés general, con su ubicación en el mapa y las líneas y paradas cercanas para llegar a ellos. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Desde un lugar se puede iniciar el planificador con ese lugar como destino. |

##### Planificador de rutas

###### RF-08 — Planificación de viajes origen-destino

| **RF-08** | **Planificación de viajes origen-destino** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI pp. 9–11 y 18–19; ENT; ACL 5.1–5.4; NOT, punto 1.º; S2, S4, S5 |
| **Referencias:** | • Objetivos: OBJ-02 Facilitar la planificación de viajes origen-destino<br>• Casos de uso: UC-009 Planificar viaje origen-destino; UC-010 Seleccionar origen o destino en el mapa; UC-011 Localizar paradas cercanas; UC-012 Calcular itinerarios recomendados<br>• Requisitos de información: INF-028 CONSULTA_ORIGEN_DESTINO; INF-005 LINEA; INF-006 PARADA; INF-008 HORARIO; INF-009 PASO_PLANIFICADO; INF-011 TARIFA; INF-020 INCIDENCIA |
| **Descripción:** | El sistema deberá calcular, para un origen y un destino elegidos por dirección, parada, municipio, zona, lugar de interés o punto del mapa, y para una fecha y hora, los itinerarios recomendados que combinen líneas de transporte ordinario con tramos a pie, en taxi y en tren. Para cada itinerario mostrará sus condiciones: precio total, duración, hora estimada de llegada al destino, número de transbordos (billetes necesarios), tramos a pie o en taxi y avisos o incidencias activos en sus líneas. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | El sistema localiza las paradas cercanas al origen y al destino con su tiempo a pie y descarta las líneas canceladas. Cada consulta se guarda para las estadísticas. El pliego pide respuesta en no más de 100 ms (PLI p. 10). |

###### RF-09 — Ordenación de los itinerarios recomendados

| **RF-09** | **Ordenación de los itinerarios recomendados** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 5.3; NOT, punto 1.º |
| **Referencias:** | • Objetivos: OBJ-02 Facilitar la planificación de viajes origen-destino<br>• Casos de uso: UC-009 Planificar viaje origen-destino; UC-013 Ordenar itinerarios recomendados<br>• Requisitos de información: INF-028 CONSULTA_ORIGEN_DESTINO |
| **Descripción:** | El sistema deberá mostrar los itinerarios recomendados ordenados por coste de forma predeterminada y permitir al visitante ordenarlos por hora estimada de llegada al destino, por duración total o por número de transbordos, sin volver a calcularlos. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Al ordenar por hora de llegada, a igual hora va primero el itinerario más barato y, si siguen empatados, el de menos transbordos. |

###### RF-10 — Visualización e impresión del itinerario

| **RF-10** | **Visualización e impresión del itinerario** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI pp. 10 y 19 |
| **Referencias:** | • Objetivos: OBJ-02 Facilitar la planificación de viajes origen-destino<br>• Casos de uso: UC-014 Ver itinerario en el mapa; UC-015 Imprimir itinerario<br>• Requisitos de información: INF-028 CONSULTA_ORIGEN_DESTINO |
| **Descripción:** | El sistema deberá permitir ver en el mapa el itinerario recomendado seleccionado, con cada tramo y las paradas de transbordo, e imprimirlo o descargarlo como texto. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

##### Recarga y ventas

###### RF-11 — Recarga online de la tarjeta

| **RF-11** | **Recarga online de la tarjeta** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 1.2, 8, 9.1; PLI pp. 17 y 21 |
| **Referencias:** | • Objetivos: OBJ-03 Facilitar la recarga de la tarjeta y registrar las ventas<br>• Casos de uso: UC-016 Recargar tarjeta; UC-017 Validar número de tarjeta<br>• Requisitos de información: INF-012 TARJETA; INF-013 VENTA; INF-010 TIPO_TARJETA |
| **Descripción:** | El sistema deberá permitir recargar el saldo de una tarjeta de transporte indicando su número y el importe, sin registrarse, cobrando a través de la pasarela de pago y registrando la venta telemática con el tipo de perfil en el histórico de ventas. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Si la pasarela rechaza o no confirma el pago, el saldo no se modifica. |

##### Blog, foro y buscador

###### RF-12 — Blog y comentarios de noticias

| **RF-12** | **Blog y comentarios de noticias** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 6.1, 6.3; S3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-018 Consultar blog; UC-019 Comentar noticia<br>• Requisitos de información: INF-024 NOTICIA; INF-027 COMENTARIO |
| **Descripción:** | El sistema deberá mostrar las noticias publicadas en el blog y permitir a cualquier visitante comentarlas de forma anónima. Los comentarios se publicarán al momento, sin moderación previa. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-13 — Foro

| **RF-13** | **Foro** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 6.2; S3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-020 Consultar foro; UC-021 Comentar en tema del foro<br>• Requisitos de información: INF-025 FORO; INF-026 TEMA_FORO; INF-027 COMENTARIO |
| **Descripción:** | El sistema deberá mostrar los temas del foro creados por la AUTGC y permitir a cualquier visitante comentar en ellos de forma anónima. Los visitantes no pueden crear temas. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-14 — Buscador de contenidos

| **RF-14** | **Buscador de contenidos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 6.4; PLI p. 6; C2 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-022 Buscar contenidos<br>• Requisitos de información: INF-024 NOTICIA; INF-026 TEMA_FORO; INF-027 COMENTARIO |
| **Descripción:** | El sistema deberá permitir buscar por palabras clave en las entradas del blog, incluidas las noticias, y en los foros, sin distinguir mayúsculas, minúsculas ni acentos. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

##### Administración

###### RF-15 — Acceso del personal por roles

| **RF-15** | **Acceso del personal por roles** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2; PLI pp. 5 y 17 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte; OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-023 Iniciar sesión; UC-024 Cerrar sesión<br>• Requisitos de información: INF-001 USUARIO; INF-002 ROL; INF-003 USUARIO_ROL |
| **Descripción:** | El sistema deberá permitir al personal (gestor de contenidos, gestor de líneas, Rol C, superadministrador, controlador, conductor, técnico de cocheras, mecánico y personal de punto de venta) iniciar y cerrar sesión, y dar a cada usuario solo las funciones de sus roles. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | El Rol C reúne los permisos del Rol A y del Rol B. El visitante no inicia sesión. |

##### Administración de contenidos

###### RF-16 — Gestión de noticias

| **RF-16** | **Gestión de noticias** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 2.3, 6.3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-025 Consultar listado de noticias; UC-026 Publicar noticia; UC-027 Modificar noticia; UC-028 Retirar noticia<br>• Requisitos de información: INF-024 NOTICIA |
| **Descripción:** | El sistema deberá permitir al gestor de contenidos consultar, publicar, modificar y retirar las noticias del blog. Las noticias se publican al momento, sin proceso de aprobación. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | El superadministrador también puede publicar y retirar noticias. |

###### RF-17 — Gestión de temas del foro

| **RF-17** | **Gestión de temas del foro** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 2.3, 6.2; C3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-029 Consultar listado de temas del foro; UC-030 Crear tema del foro; UC-031 Modificar tema del foro; UC-032 Eliminar tema del foro<br>• Requisitos de información: INF-025 FORO; INF-026 TEMA_FORO |
| **Descripción:** | El sistema deberá permitir al gestor de contenidos consultar, crear, modificar y eliminar los temas del foro. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | El superadministrador también puede crear y eliminar temas. |

###### RF-18 — Retirada de comentarios inapropiados

| **RF-18** | **Retirada de comentarios inapropiados** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 6.1, 6.2; S3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-033 Retirar comentario inapropiado<br>• Requisitos de información: INF-027 COMENTARIO |
| **Descripción:** | El sistema deberá permitir al gestor de contenidos retirar del portal los comentarios inapropiados de noticias y temas del foro, indicando el motivo. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | El comentario deja de ser visible, pero no se borra. |

###### RF-19 — Gestión de lugares de interés

| **RF-19** | **Gestión de lugares de interés** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI pp. 20–21 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-034 Consultar listado de lugares de interés; UC-035 Crear lugar de interés; UC-036 Modificar lugar de interés; UC-037 Eliminar lugar de interés<br>• Requisitos de información: INF-029 LUGAR_INTERES |
| **Descripción:** | El sistema deberá permitir al gestor de contenidos consultar, crear, modificar y eliminar lugares de interés con su nombre, categoría, descripción, dirección, coordenadas y fotos. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Supuesto del grupo: las fuentes no dicen qué rol los mantiene. |

##### Red de transporte

###### RF-20 — Gestión de líneas

| **RF-20** | **Gestión de líneas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 2.2; PLI pp. 7–8 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-038 Consultar listado de líneas; UC-039 Crear línea; UC-040 Modificar línea; UC-041 Eliminar línea; UC-042 Verificar itinerario de línea<br>• Requisitos de información: INF-004 OPERADOR; INF-005 LINEA; INF-007 ITINERARIO_PARADA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar líneas con su número, nombre, empresa operadora e itinerario de paradas, comprobando antes de guardar que el itinerario es coherente. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Una línea con ventas registradas no se borra: se da de baja y se conserva su histórico. |

###### RF-21 — Umbrales de ventas por línea

| **RF-21** | **Umbrales de ventas por línea** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ACL 4.4; NOT; S1 |
| **Referencias:** | • Objetivos: OBJ-05 Ajustar la oferta de servicio a la demanda<br>• Casos de uso: UC-043 Configurar umbrales de ventas<br>• Requisitos de información: INF-005 LINEA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas fijar para cada línea los umbrales de ventas diarias x e y, con x menor que y. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-22 — Gestión de paradas

| **RF-22** | **Gestión de paradas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 3.3; PLI p. 8; C3 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-044 Consultar listado de paradas; UC-045 Crear parada; UC-046 Modificar parada; UC-047 Eliminar parada<br>• Requisitos de información: INF-006 PARADA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar paradas con su código, nombre, dirección, municipio, coordenadas y fotos. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | No se puede eliminar una parada que forma parte del itinerario de alguna línea. |

###### RF-23 — Gestión de horarios

| **RF-23** | **Gestión de horarios** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.1, 2.4; PLI p. 7 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte; OBJ-05 Ajustar la oferta de servicio a la demanda<br>• Casos de uso: UC-048 Consultar listado de horarios; UC-049 Crear horario; UC-050 Modificar horario; UC-051 Eliminar horario<br>• Requisitos de información: INF-008 HORARIO; INF-009 PASO_PLANIFICADO |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar los horarios de cada línea por tipo de día y periodo de vigencia, con las horas planificadas de paso por cada parada. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | El superadministrador también puede modificar horarios. Un cambio de horario publica un aviso. |

###### RF-24 — Gestión de tarifas

| **RF-24** | **Gestión de tarifas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.4 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte; OBJ-03 Facilitar la recarga de la tarjeta y registrar las ventas<br>• Casos de uso: UC-052 Consultar listado de tarifas; UC-053 Crear tarifa; UC-054 Modificar tarifa; UC-055 Eliminar tarifa<br>• Requisitos de información: INF-010 TIPO_TARJETA; INF-011 TARIFA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar las tarifas de cada línea según el tipo de perfil, con su precio y fecha de inicio. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | El superadministrador también puede modificar tarifas. |

###### RF-25 — Gestión de bonos y descuentos

| **RF-25** | **Gestión de bonos y descuentos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI p. 18 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte<br>• Casos de uso: UC-056 Consultar listado de bonos; UC-057 Crear bono; UC-058 Modificar bono; UC-059 Eliminar bono<br>• Requisitos de información: INF-035 BONO; INF-036 BONO_TIPO_TARJETA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar bonos y descuentos, con los tipos de perfil a los que se aplican, su precio o descuento y su vigencia. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-26 — Gestión de vehículos

| **RF-26** | **Gestión de vehículos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 3.5, 10.1; PLI p. 19 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio; OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-060 Consultar listado de vehículos; UC-061 Crear vehículo; UC-062 Modificar vehículo; UC-063 Eliminar vehículo<br>• Requisitos de información: INF-015 COCHERA; INF-016 VEHICULO |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar vehículos con su matrícula, número de flota, empresa operadora, cochera, capacidad y si están adaptados a personas con movilidad reducida. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Supuesto del grupo: las fuentes no dicen qué rol da de alta los vehículos. |

##### Explotación (SMET)

###### RF-27 — Gestión de alarmas

| **RF-27** | **Gestión de alarmas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ACL 2.2; PLI p. 12 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-064 Consultar listado de alarmas; UC-065 Crear alarma; UC-066 Modificar alarma; UC-067 Eliminar alarma<br>• Requisitos de información: INF-031 ALARMA; INF-032 ALARMA_LINEA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas consultar, crear, modificar y eliminar alarmas definidas por una condición sobre los datos de la explotación (variable, comparación y valor), las líneas a las que se aplican y si generan un aviso. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Solo los gestores de líneas pueden crear alarmas (ACL 2.2). |

###### RF-28 — Comunicación de incidencias y cancelación del servicio

| **RF-28** | **Comunicación de incidencias y cancelación del servicio** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 4.2, 7.1, 7.2; C1 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-068 Comunicar incidencia; UC-069 Cancelar servicio de la línea<br>• Requisitos de información: INF-020 INCIDENCIA |
| **Descripción:** | El sistema deberá permitir al conductor comunicar las incidencias del día (tipo, descripción, parada o tramo y si impiden el servicio), que se registrarán como verídicas. Si una incidencia impide prestar el servicio, el sistema marcará la línea como cancelada y generará un aviso. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-29 — Consulta de incidencias

| **RF-29** | **Consulta de incidencias** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 7 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-072 Consultar incidencias<br>• Requisitos de información: INF-020 INCIDENCIA |
| **Descripción:** | El sistema deberá permitir al gestor de líneas y al superadministrador consultar las incidencias comunicadas, filtrándolas por línea, tipo o fechas. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-30 — Seguimiento por GPS y estado del servicio

| **RF-30** | **Seguimiento por GPS y estado del servicio** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 3.4, 3.5, 4.2; PLI p. 12 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-073 Enviar posición del vehículo; UC-074 Comprobar estado del servicio<br>• Requisitos de información: INF-016 VEHICULO; INF-017 REGISTRO_PASO; INF-009 PASO_PLANIFICADO |
| **Descripción:** | El sistema deberá recibir la posición de cada vehículo desde su GPS, actualizar con ella el mapa y las horas estimadas, y comparar la hora real de paso por cada parada con la planificada para registrar la expedición como cumplida o con retraso cuando el desfase supere los 4 minutos. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-31 — Activación de alarmas

| **RF-31** | **Activación de alarmas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ACL 2.2; PLI p. 12 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-074 Comprobar estado del servicio; UC-075 Disparar alarma<br>• Requisitos de información: INF-033 ACTIVACION_ALARMA |
| **Descripción:** | El sistema deberá evaluar las condiciones de las alarmas con los datos de la explotación y, cuando se cumpla alguna, registrar la activación, mostrarla al gestor de líneas con aviso visual y acústico y, si la alarma lo indica, generar un aviso. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-32 — Monitorización del cumplimiento

| **RF-32** | **Monitorización del cumplimiento** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | PLI p. 12; ENT; ACL 4.2 |
| **Referencias:** | • Objetivos: OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-076 Monitorizar cumplimiento del servicio<br>• Requisitos de información: INF-017 REGISTRO_PASO; INF-020 INCIDENCIA; INF-033 ACTIVACION_ALARMA |
| **Descripción:** | El sistema deberá mostrar al gestor de líneas y al superadministrador, en tiempo real y de forma histórica, las expediciones cumplidas, con retraso y canceladas de cada línea y las alarmas activas, con filtro por línea y empresa operadora. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-33 — Gestión de avisos y envío por SMS

| **RF-33** | **Gestión de avisos y envío por SMS** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 2.3, 4.2, 8.1; S9 |
| **Referencias:** | • Objetivos: OBJ-01 Informar al viajero sobre el servicio de transporte; OBJ-04 Monitorizar el cumplimiento del servicio<br>• Casos de uso: UC-070 Generar aviso; UC-071 Enviar aviso por SMS; UC-077 Consultar listado de avisos; UC-078 Publicar aviso; UC-079 Modificar aviso; UC-080 Retirar aviso<br>• Requisitos de información: INF-018 AVISO; INF-019 AVISO_LINEA; INF-034 ENVIO_SMS; INF-012 TARJETA |
| **Descripción:** | El sistema deberá permitir al superadministrador consultar, publicar, modificar y retirar avisos, y generar avisos automáticamente a partir de cancelaciones y alarmas. Los avisos podrán enviarse por SMS, a través del proveedor de SMS, a los teléfonos de las tarjetas cuyos titulares hayan dado su consentimiento. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Si el proveedor de SMS no responde, se reintenta el envío y el aviso sigue publicado en el portal. |

##### Ventas y frecuencias

###### RF-34 — Gestión de tarjetas de transporte

| **RF-34** | **Gestión de tarjetas de transporte** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 8.1, 8.2; S9 |
| **Referencias:** | • Objetivos: OBJ-03 Facilitar la recarga de la tarjeta y registrar las ventas<br>• Casos de uso: UC-081 Consultar listado de tarjetas; UC-082 Dar de alta tarjeta; UC-083 Modificar datos de la tarjeta; UC-084 Dar de baja tarjeta<br>• Requisitos de información: INF-010 TIPO_TARJETA; INF-012 TARJETA |
| **Descripción:** | El sistema deberá permitir al personal de punto de venta consultar, dar de alta, modificar y dar de baja tarjetas de transporte, con el teléfono del titular para avisos por SMS (solo con su consentimiento) y su tipo de perfil. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | La tarjeta solo se da de alta de forma presencial. |

###### RF-35 — Registro de billetes vendidos de forma física

| **RF-35** | **Registro de billetes vendidos de forma física** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 4.4, 9.1 |
| **Referencias:** | • Objetivos: OBJ-03 Facilitar la recarga de la tarjeta y registrar las ventas; OBJ-05 Ajustar la oferta de servicio a la demanda<br>• Casos de uso: UC-085 Comunicar billetes vendidos<br>• Requisitos de información: INF-013 VENTA |
| **Descripción:** | El sistema deberá permitir al conductor comunicar al final de la jornada el número de billetes vendidos de forma física en su línea por tipo de perfil, y registrarlos en el histórico de ventas. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-36 — Resumen diario de ventas y decisión de ajuste

| **RF-36** | **Resumen diario de ventas y decisión de ajuste** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 4.4; NOT; S1, S7 |
| **Referencias:** | • Objetivos: OBJ-05 Ajustar la oferta de servicio a la demanda<br>• Casos de uso: UC-086 Calcular ventas diarias por línea; UC-087 Decidir ajuste de frecuencia<br>• Requisitos de información: INF-013 VENTA; INF-014 AJUSTE_FRECUENCIA; INF-005 LINEA |
| **Descripción:** | El sistema deberá calcular al cierre de cada día el total de billetes vendidos, físicos y telemáticos, de cada línea, compararlo con sus umbrales x e y y enviar el resumen a los controladores para que decidan si se reduce, se mantiene o se amplía el servicio de cada línea. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Si falta la comunicación de algún conductor, el total se marca como incompleto. |

###### RF-37 — Aplicación del ajuste de frecuencia

| **RF-37** | **Aplicación del ajuste de frecuencia** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ACL 4.4; NOT; S7; C6 |
| **Referencias:** | • Objetivos: OBJ-05 Ajustar la oferta de servicio a la demanda<br>• Casos de uso: UC-088 Aplicar ajuste de frecuencia; UC-089 Ampliar horario de la línea<br>• Requisitos de información: INF-014 AJUSTE_FRECUENCIA; INF-008 HORARIO; INF-009 PASO_PLANIFICADO |
| **Descripción:** | El sistema deberá permitir al gestor de líneas aplicar en los horarios el ajuste decidido por los controladores, añadiendo o quitando expediciones y, si hace falta, ampliando el horario de la línea. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-38 — Histórico de ventas

| **RF-38** | **Histórico de ventas** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 9.1 |
| **Referencias:** | • Objetivos: OBJ-03 Facilitar la recarga de la tarjeta y registrar las ventas<br>• Casos de uso: UC-090 Consultar histórico de ventas<br>• Requisitos de información: INF-013 VENTA |
| **Descripción:** | El sistema deberá conservar todas las ventas, físicas y telemáticas, por motivos fiscales y permitir al superadministrador consultarlas por periodo, línea, canal y tipo de perfil. |
| **Importancia:** | Muy importante |
| **Estado:** | Aceptado |
| **Comentarios:** | Supuesto del grupo: la consulta se asigna al superadministrador. |

##### Mantenimiento en cocheras

###### RF-39 — Revisión diaria de los vehículos

| **RF-39** | **Revisión diaria de los vehículos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 10.1–10.3; NOT, punto 2.º; S10 |
| **Referencias:** | • Objetivos: OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-091 Registrar revisión diaria<br>• Requisitos de información: INF-021 REVISION_VEHICULO; INF-016 VEHICULO; INF-037 CONFIGURACION |
| **Descripción:** | El sistema deberá permitir al técnico de cocheras registrar la revisión diaria de cada vehículo (nivel de combustible y estado de cada neumático) y marcarlo como apto o no apto para el servicio. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | El combustible se compara con el nivel mínimo configurado (RF-43). |

###### RF-40 — Recarga de combustible

| **RF-40** | **Recarga de combustible** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 10.2; S10, S11 |
| **Referencias:** | • Objetivos: OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-092 Avisar al proveedor de combustible; UC-093 Confirmar recarga de combustible; UC-094 Comprobar recarga de combustible<br>• Requisitos de información: INF-021 REVISION_VEHICULO; INF-022 PROVEEDOR_EXTERNO; INF-023 SOLICITUD_PROVEEDOR |
| **Descripción:** | El sistema deberá avisar automáticamente al proveedor de combustible (Repsol) cuando un vehículo esté por debajo del nivel mínimo, registrar su confirmación de la recarga y avisar al técnico de cocheras para que la compruebe. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | Si tras la recarga el nivel sigue bajo, se vuelve a avisar a Repsol. |

###### RF-41 — Cambio de neumáticos

| **RF-41** | **Cambio de neumáticos** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 10.3; S10 |
| **Referencias:** | • Objetivos: OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-095 Solicitar cambio de neumático; UC-096 Confirmar entrega del neumático; UC-097 Registrar cambio de neumático<br>• Requisitos de información: INF-021 REVISION_VEHICULO; INF-022 PROVEEDOR_EXTERNO; INF-023 SOLICITUD_PROVEEDOR |
| **Descripción:** | El sistema deberá pedir automáticamente al proveedor de neumáticos (Michelin) los neumáticos necesarios y avisar al mecánico cuando un neumático esté en mal estado, registrar la entrega del neumático y permitir al mecánico registrar el cambio. |
| **Importancia:** | Vital |
| **Estado:** | Aceptado |
| **Comentarios:** | El vehículo queda no apto hasta que se registra el cambio. |

###### RF-42 — Consulta y corrección de revisiones

| **RF-42** | **Consulta y corrección de revisiones** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 10.1 |
| **Referencias:** | • Objetivos: OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-098 Consultar revisiones de vehículos; UC-099 Modificar revisión<br>• Requisitos de información: INF-021 REVISION_VEHICULO; INF-023 SOLICITUD_PROVEEDOR |
| **Descripción:** | El sistema deberá permitir al técnico de cocheras y al gestor de líneas consultar las revisiones, sus avisos y los vehículos no aptos, y al técnico de cocheras corregir una revisión registrada por error. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

###### RF-43 — Nivel mínimo de combustible

| **RF-43** | **Nivel mínimo de combustible** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; ACL 10.2; S11 |
| **Referencias:** | • Objetivos: OBJ-06 Mantener la flota operativa<br>• Casos de uso: UC-100 Configurar nivel mínimo de combustible<br>• Requisitos de información: INF-037 CONFIGURACION |
| **Descripción:** | El sistema deberá permitir al superadministrador configurar el porcentaje del depósito por debajo del cual se avisa al proveedor de combustible. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

##### Estadísticas

###### RF-44 — Estadísticas de uso del portal

| **RF-44** | **Estadísticas de uso del portal** |
|---|---|
| **Versión:** | 1.0 (Diciembre-2026) |
| **Autores:** | Javier Zúñiga Carmona |
| **Fuentes:** | ENT; PLI p. 21; S8 |
| **Referencias:** | • Objetivos: OBJ-07 Analizar el uso del portal<br>• Casos de uso: UC-101 Consultar orígenes y destinos más consultados; UC-102 Consultar líneas y paradas más consultadas; UC-103 Consultar contenidos más vistos<br>• Requisitos de información: INF-028 CONSULTA_ORIGEN_DESTINO; INF-030 VISITA_CONTENIDO |
| **Descripción:** | El sistema deberá permitir exclusivamente al superadministrador consultar, para un periodo, los orígenes y destinos más consultados, las líneas y paradas más consultadas y los contenidos más vistos del portal, con el número de consultas. |
| **Importancia:** | Importante |
| **Estado:** | Aceptado |
| **Comentarios:** | — |

#### Requisitos no funcionales

| ID | Requisito no funcional | Fuente | Estado |
|---|---|---|---|
| RNF-01 | El portal deberá ofrecer ediciones en español, inglés, alemán y francés, con las mismas funcionalidades y gestión, y permitir crear y adaptar ediciones adicionales en otros idiomas. | PLI, «Idiomas», p. 17 | Aceptado |
| RNF-02 | Todas las aplicaciones aportadas deberán ajustarse a las recomendaciones W3C para accesibilidad al contenido web, versión 1.0, nivel de conformidad AA. | PLI, «Accesibilidad», p. 16 | Aceptado |

### 4.2. Casos de uso

El modelo tiene **103 casos de uso** y **15 actores**. Cada entidad que se gestiona tiene sus casos de uso de alta, consulta, modificación y baja: el actor se asocia a la consulta del listado y las demás operaciones la extienden.

#### 4.2.1. Lista de diagramas de casos de uso del modelo

| Diagrama | Herramienta | Archivo |
|---|---|---|
| Diagrama de casos de uso INRE | Visual Paradigm | [`DCU_INRE_final.vpp`](Archivos_Proyecto/DCU_INRE_final.vpp) |

#### 4.2.2. Diagramas de casos de uso

<img width="4250" height="6152" alt="image" src="https://github.com/user-attachments/assets/2f4ab05b-5251-42fa-ae4a-1c1d1e66333e" />

#### 4.2.3. Lista general de casos de uso y actores del proyecto

##### Actores

| Código | Actor | Descripción |
|---|---|---|
| ACT 001 | Visitante | Cualquier persona que usa el portal sin registrarse, desde el ordenador, el móvil o un punto de información. |
| ACT 002 | Gestor de contenidos (Rol A) | Rol de administración del Dpto. de Comunicación y Contenidos de la AUTGC. |
| ACT 003 | Gestor de líneas (Rol B) | Rol de administración del Dpto. de Planificación de Líneas de la AUTGC. En las fuentes también se llama «técnico de líneas». |
| ACT 004 | Rol C | Rol de administración que reúne los permisos del gestor de contenidos y del gestor de líneas. |
| ACT 005 | Superadministrador | Rol de administración de nivel superior, en el Área de Sistemas de Información. En las aclaraciones aparece como «administrador». |
| ACT 006 | Controlador | Persona del Dpto. de Control de la Explotación de la AUTGC (en las notas, «controladores de las Islas Canarias»). |
| ACT 007 | Conductor | Persona que conduce un vehículo; pertenece a una empresa operadora. |
| ACT 008 | Técnico de cocheras | Persona especializada del Dpto. de Flota y Cocheras. |
| ACT 009 | Mecánico | Mecánico del taller del Dpto. de Flota y Cocheras (S7) que acude a la cochera cuando se le avisa. |
| ACT 010 | Personal de punto de venta | Personal del Área Comercial y Atención al Viajero que atiende los puntos de venta. |
| ACT 011 | Proveedor de combustible (Repsol) | Empresa externa que suministra el combustible. |
| ACT 012 | Proveedor de neumáticos (Michelin) | Empresa externa que suministra los neumáticos. |
| ACT 013 | Pasarela de pago | Servicio externo que cobra la recarga online de la tarjeta. |
| ACT 014 | Proveedor de SMS | Servicio externo que envía los avisos por SMS. |
| ACT 015 | GPS | Dispositivo físico instalado en cada vehículo. |

##### Casos de uso

| Código | Caso de uso | Actores |
|---|---|---|
| [UC-001](#uc-001--consultar-mapa-en-tiempo-real) | Consultar mapa en tiempo real | Visitante |
| [UC-002](#uc-002--filtrar-mapa-por-línea) | Filtrar mapa por línea | Visitante |
| [UC-003](#uc-003--consultar-vehículo-en-el-mapa) | Consultar vehículo en el mapa | Visitante |
| [UC-004](#uc-004--consultar-información-de-la-parada) | Consultar información de la parada | Visitante |
| [UC-005](#uc-005--consultar-información-de-la-línea) | Consultar información de la línea | Visitante |
| [UC-006](#uc-006--consultar-tarifas-y-bonos) | Consultar tarifas y bonos | Visitante |
| [UC-007](#uc-007--consultar-avisos) | Consultar avisos | Visitante |
| [UC-008](#uc-008--consultar-información-turística-y-lugares-de-interés) | Consultar información turística y lugares de interés | Visitante |
| [UC-009](#uc-009--planificar-viaje-origen-destino-) | Planificar viaje origen-destino | Visitante |
| [UC-010](#uc-010--seleccionar-origen-o-destino-en-el-mapa) | Seleccionar origen o destino en el mapa | Visitante |
| [UC-011](#uc-011--localizar-paradas-cercanas) | Localizar paradas cercanas | Visitante (a través de Planificar viaje origen-destino (UC-009)) |
| [UC-012](#uc-012--calcular-itinerarios-recomendados) | Calcular itinerarios recomendados | Visitante (a través de Planificar viaje origen-destino (UC-009)) |
| [UC-013](#uc-013--ordenar-itinerarios-recomendados-) | Ordenar itinerarios recomendados | Visitante |
| [UC-014](#uc-014--ver-itinerario-en-el-mapa) | Ver itinerario en el mapa | Visitante |
| [UC-015](#uc-015--imprimir-itinerario) | Imprimir itinerario | Visitante |
| [UC-016](#uc-016--recargar-tarjeta) | Recargar tarjeta | Visitante, Pasarela de pago |
| [UC-017](#uc-017--validar-número-de-tarjeta) | Validar número de tarjeta | Visitante (a través de Recargar tarjeta (UC-016)) |
| [UC-018](#uc-018--consultar-blog) | Consultar blog | Visitante |
| [UC-019](#uc-019--comentar-noticia) | Comentar noticia | Visitante |
| [UC-020](#uc-020--consultar-foro) | Consultar foro | Visitante |
| [UC-021](#uc-021--comentar-en-tema-del-foro) | Comentar en tema del foro | Visitante |
| [UC-022](#uc-022--buscar-contenidos) | Buscar contenidos | Visitante |
| [UC-023](#uc-023--iniciar-sesión) | Iniciar sesión | Gestor de contenidos, Gestor de líneas, Rol C, Superadministrador, Controlador, Conductor, Técnico de cocheras, Mecánico, Personal de punto de venta |
| [UC-024](#uc-024--cerrar-sesión) | Cerrar sesión | Todo el personal (igual que Iniciar sesión (UC-023)) |
| [UC-025](#uc-025--consultar-listado-de-noticias) | Consultar listado de noticias | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| [UC-026](#uc-026--publicar-noticia) | Publicar noticia | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| [UC-027](#uc-027--modificar-noticia) | Modificar noticia | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| [UC-028](#uc-028--retirar-noticia) | Retirar noticia | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| [UC-029](#uc-029--consultar-listado-de-temas-del-foro) | Consultar listado de temas del foro | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| [UC-030](#uc-030--crear-tema-del-foro) | Crear tema del foro | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| [UC-031](#uc-031--modificar-tema-del-foro) | Modificar tema del foro | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| [UC-032](#uc-032--eliminar-tema-del-foro) | Eliminar tema del foro | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| [UC-033](#uc-033--retirar-comentario-inapropiado) | Retirar comentario inapropiado | Gestor de contenidos (Rol A); Rol C, por herencia |
| [UC-034](#uc-034--consultar-listado-de-lugares-de-interés) | Consultar listado de lugares de interés | Gestor de contenidos (Rol A); Rol C, por herencia |
| [UC-035](#uc-035--crear-lugar-de-interés) | Crear lugar de interés | Gestor de contenidos (Rol A); Rol C, por herencia |
| [UC-036](#uc-036--modificar-lugar-de-interés) | Modificar lugar de interés | Gestor de contenidos (Rol A); Rol C, por herencia |
| [UC-037](#uc-037--eliminar-lugar-de-interés) | Eliminar lugar de interés | Gestor de contenidos (Rol A); Rol C, por herencia |
| [UC-038](#uc-038--consultar-listado-de-líneas) | Consultar listado de líneas | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-039](#uc-039--crear-línea) | Crear línea | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-040](#uc-040--modificar-línea) | Modificar línea | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-041](#uc-041--eliminar-línea) | Eliminar línea | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-042](#uc-042--verificar-itinerario-de-línea) | Verificar itinerario de línea | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-043](#uc-043--configurar-umbrales-de-ventas) | Configurar umbrales de ventas | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-044](#uc-044--consultar-listado-de-paradas) | Consultar listado de paradas | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-045](#uc-045--crear-parada) | Crear parada | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-046](#uc-046--modificar-parada) | Modificar parada | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-047](#uc-047--eliminar-parada) | Eliminar parada | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-048](#uc-048--consultar-listado-de-horarios) | Consultar listado de horarios | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-049](#uc-049--crear-horario) | Crear horario | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-050](#uc-050--modificar-horario) | Modificar horario | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-051](#uc-051--eliminar-horario) | Eliminar horario | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-052](#uc-052--consultar-listado-de-tarifas) | Consultar listado de tarifas | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-053](#uc-053--crear-tarifa) | Crear tarifa | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-054](#uc-054--modificar-tarifa) | Modificar tarifa | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-055](#uc-055--eliminar-tarifa) | Eliminar tarifa | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| [UC-056](#uc-056--consultar-listado-de-bonos) | Consultar listado de bonos | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-057](#uc-057--crear-bono) | Crear bono | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-058](#uc-058--modificar-bono) | Modificar bono | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-059](#uc-059--eliminar-bono) | Eliminar bono | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-060](#uc-060--consultar-listado-de-vehículos) | Consultar listado de vehículos | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-061](#uc-061--crear-vehículo) | Crear vehículo | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-062](#uc-062--modificar-vehículo) | Modificar vehículo | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-063](#uc-063--eliminar-vehículo) | Eliminar vehículo | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-064](#uc-064--consultar-listado-de-alarmas) | Consultar listado de alarmas | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-065](#uc-065--crear-alarma) | Crear alarma | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-066](#uc-066--modificar-alarma) | Modificar alarma | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-067](#uc-067--eliminar-alarma) | Eliminar alarma | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-068](#uc-068--comunicar-incidencia) | Comunicar incidencia | Conductor |
| [UC-069](#uc-069--cancelar-servicio-de-la-línea) | Cancelar servicio de la línea | Conductor |
| [UC-070](#uc-070--generar-aviso) | Generar aviso | Conductor o GPS (según el caso de uso que lo incluye) |
| [UC-071](#uc-071--enviar-aviso-por-sms) | Enviar aviso por SMS | Proveedor de SMS |
| [UC-072](#uc-072--consultar-incidencias) | Consultar incidencias | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador |
| [UC-073](#uc-073--enviar-posición-del-vehículo) | Enviar posición del vehículo | GPS |
| [UC-074](#uc-074--comprobar-estado-del-servicio) | Comprobar estado del servicio | GPS (a través de Enviar posición del vehículo (UC-073)) |
| [UC-075](#uc-075--disparar-alarma) | Disparar alarma | GPS (a través de Comprobar estado del servicio (UC-074)) |
| [UC-076](#uc-076--monitorizar-cumplimiento-del-servicio) | Monitorizar cumplimiento del servicio | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador |
| [UC-077](#uc-077--consultar-listado-de-avisos) | Consultar listado de avisos | Superadministrador |
| [UC-078](#uc-078--publicar-aviso) | Publicar aviso | Superadministrador |
| [UC-079](#uc-079--modificar-aviso) | Modificar aviso | Superadministrador |
| [UC-080](#uc-080--retirar-aviso) | Retirar aviso | Superadministrador |
| [UC-081](#uc-081--consultar-listado-de-tarjetas) | Consultar listado de tarjetas | Personal de punto de venta |
| [UC-082](#uc-082--dar-de-alta-tarjeta) | Dar de alta tarjeta | Personal de punto de venta |
| [UC-083](#uc-083--modificar-datos-de-la-tarjeta) | Modificar datos de la tarjeta | Personal de punto de venta |
| [UC-084](#uc-084--dar-de-baja-tarjeta) | Dar de baja tarjeta | Personal de punto de venta |
| [UC-085](#uc-085--comunicar-billetes-vendidos) | Comunicar billetes vendidos | Conductor |
| [UC-086](#uc-086--calcular-ventas-diarias-por-línea) | Calcular ventas diarias por línea | Controlador (a través de Decidir ajuste de frecuencia (UC-087)) |
| [UC-087](#uc-087--decidir-ajuste-de-frecuencia) | Decidir ajuste de frecuencia | Controlador |
| [UC-088](#uc-088--aplicar-ajuste-de-frecuencia) | Aplicar ajuste de frecuencia | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-089](#uc-089--ampliar-horario-de-la-línea) | Ampliar horario de la línea | Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-090](#uc-090--consultar-histórico-de-ventas) | Consultar histórico de ventas | Superadministrador |
| [UC-091](#uc-091--registrar-revisión-diaria-) | Registrar revisión diaria | Técnico de cocheras |
| [UC-092](#uc-092--avisar-al-proveedor-de-combustible) | Avisar al proveedor de combustible | Técnico de cocheras, Proveedor de combustible (Repsol) |
| [UC-093](#uc-093--confirmar-recarga-de-combustible) | Confirmar recarga de combustible | Proveedor de combustible (Repsol) |
| [UC-094](#uc-094--comprobar-recarga-de-combustible) | Comprobar recarga de combustible | Técnico de cocheras |
| [UC-095](#uc-095--solicitar-cambio-de-neumático) | Solicitar cambio de neumático | Técnico de cocheras, Proveedor de neumáticos (Michelin), Mecánico |
| [UC-096](#uc-096--confirmar-entrega-del-neumático) | Confirmar entrega del neumático | Proveedor de neumáticos (Michelin) |
| [UC-097](#uc-097--registrar-cambio-de-neumático) | Registrar cambio de neumático | Mecánico |
| [UC-098](#uc-098--consultar-revisiones-de-vehículos) | Consultar revisiones de vehículos | Técnico de cocheras; Gestor de líneas (Rol B); Rol C, por herencia |
| [UC-099](#uc-099--modificar-revisión) | Modificar revisión | Técnico de cocheras |
| [UC-100](#uc-100--configurar-nivel-mínimo-de-combustible) | Configurar nivel mínimo de combustible | Superadministrador |
| [UC-101](#uc-101--consultar-orígenes-y-destinos-más-consultados) | Consultar orígenes y destinos más consultados | Superadministrador |
| [UC-102](#uc-102--consultar-líneas-y-paradas-más-consultadas) | Consultar líneas y paradas más consultadas | Superadministrador |
| [UC-103](#uc-103--consultar-contenidos-más-vistos) | Consultar contenidos más vistos | Superadministrador |

##### Reparto del trabajo

| Integrante | Actores |
|---|---|
| Fernando Sastre Guil | Gestor de contenidos, Técnico de cocheras, Proveedor de combustible, Proveedor de neumáticos, Rol C |
| Emilio Murillo Cortés | Superadministrador, Conductor, Personal de punto de venta, GPS, Proveedor de SMS |
| Marcos Sánchez García | Visitante, Pasarela de pago, Controlador, Mecánico |
| Javier Zúñiga Carmona | Gestor de líneas |

##### Descripción de los actores

##### Visitante

| **Actor** | **Visitante (ACT 001)** |
|---|---|
| **Desc** | Cualquier persona que usa el portal sin registrarse, desde el ordenador, el móvil o un punto de información. |
| **Caract** | Consulta el mapa en tiempo real, las líneas, las paradas, las tarifas, los avisos, la información turística, el blog y el foro; usa el planificador de rutas, recarga su tarjeta de transporte indicando su número y comenta de forma anónima en el blog y en el foro. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Consultar mapa en tiempo real (UC-001); Consultar información de la línea (UC-005); Consultar tarifas y bonos (UC-006); Consultar avisos (UC-007); Consultar información turística y lugares de interés (UC-008); Planificar viaje origen-destino (UC-009); Recargar tarjeta (UC-016); Consultar blog (UC-018); Consultar foro (UC-020); Buscar contenidos (UC-022); Consultar información de la parada (UC-004). Fuente: Glosario: «Visitante» (ENT; ACL 1.2). |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

##### Gestor de contenidos (Rol A)

| **Actor** | **Gestor de contenidos (Rol A) (ACT 002)** |
|---|---|
| **Desc** | Rol de administración del Dpto. de Comunicación y Contenidos de la AUTGC. |
| **Caract** | Publica, modifica y retira las noticias del blog; crea, modifica y elimina los temas del foro; retira los comentarios inapropiados y mantiene los lugares de interés. |
| **Relaciones** | Rol C (ACT 004) hereda de él. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de noticias (UC-025); Consultar listado de temas del foro (UC-029); Retirar comentario inapropiado (UC-033); Consultar listado de lugares de interés (UC-034). Fuente: Glosario: «Gestor de contenidos (Rol A)» (ENT; ACL 2.1; C3). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

##### Gestor de líneas (Rol B)

| **Actor** | **Gestor de líneas (Rol B) (ACT 003)** |
|---|---|
| **Desc** | Rol de administración del Dpto. de Planificación de Líneas de la AUTGC. En las fuentes también se llama «técnico de líneas». |
| **Caract** | Mantiene las líneas, paradas, horarios, tarifas, bonos y vehículos; es el único que crea alarmas; consulta las incidencias, monitoriza el cumplimiento del servicio y aplica en el sistema el ajuste de frecuencia que deciden los controladores. |
| **Relaciones** | Rol C (ACT 004) hereda de él. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de líneas (UC-038); Consultar listado de paradas (UC-044); Consultar listado de horarios (UC-048); Consultar listado de tarifas (UC-052); Consultar listado de bonos (UC-056); Consultar listado de vehículos (UC-060); Consultar listado de alarmas (UC-064); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Aplicar ajuste de frecuencia (UC-088); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Gestor de líneas (Rol B)» (ENT; ACL 2.1, 2.2, 2.4); S7. |
| **Autor** | Javier Zúñiga Carmona  \|  **Fecha:** 11/12/2026  \|  **Versión:** 2.0 |

##### Rol C

| **Actor** | **Rol C (ACT 004)** |
|---|---|
| **Desc** | Rol de administración que reúne los permisos del gestor de contenidos y del gestor de líneas. |
| **Caract** | No tiene casos de uso propios: hace todo lo que hacen el Rol A y el Rol B. |
| **Relaciones** | Hereda de Gestor de contenidos (Rol A) (ACT 002). Hereda de Gestor de líneas (Rol B) (ACT 003). |
| **Referencias** | Por herencia: Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de noticias (UC-025); Consultar listado de temas del foro (UC-029); Retirar comentario inapropiado (UC-033); Consultar listado de lugares de interés (UC-034); Consultar listado de líneas (UC-038); Consultar listado de paradas (UC-044); Consultar listado de horarios (UC-048); Consultar listado de tarifas (UC-052); Consultar listado de bonos (UC-056); Consultar listado de vehículos (UC-060); Consultar listado de alarmas (UC-064); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Aplicar ajuste de frecuencia (UC-088); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Rol C» (ENT; ACL 2.1). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 14/12/2026  \|  **Versión:** 2.0 |

##### Superadministrador

| **Actor** | **Superadministrador (ACT 005)** |
|---|---|
| **Desc** | Rol de administración de nivel superior, en el Área de Sistemas de Información. En las aclaraciones aparece como «administrador». |
| **Caract** | Modifica horarios y tarifas, publica y retira avisos, noticias y temas del foro, consulta las incidencias, el cumplimiento y el histórico de ventas, configura el nivel mínimo de combustible y es el único con acceso al módulo de estadísticas. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Publicar noticia (UC-026); Retirar noticia (UC-028); Crear tema del foro (UC-030); Eliminar tema del foro (UC-032); Modificar horario (UC-050); Modificar tarifa (UC-054); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Consultar listado de avisos (UC-077); Consultar histórico de ventas (UC-090); Configurar nivel mínimo de combustible (UC-100); Consultar orígenes y destinos más consultados (UC-101); Consultar líneas y paradas más consultadas (UC-102); Consultar contenidos más vistos (UC-103). Fuente: Glosario: «Superadministrador» (ENT; ACL 2.3, 2.4). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

##### Controlador

| **Actor** | **Controlador (ACT 006)** |
|---|---|
| **Desc** | Persona del Dpto. de Control de la Explotación de la AUTGC (en las notas, «controladores de las Islas Canarias»). |
| **Caract** | Recibe cada día el resumen de billetes vendidos por línea y decide el ajuste de frecuencia. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Decidir ajuste de frecuencia (UC-087). Fuente: Glosario: «Controlador» (NOT); S7. |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 10/12/2026  \|  **Versión:** 2.0 |

##### Conductor

| **Actor** | **Conductor (ACT 007)** |
|---|---|
| **Desc** | Persona que conduce un vehículo; pertenece a una empresa operadora. |
| **Caract** | Comunica las incidencias del día, que se consideran verídicas, y comunica los billetes vendidos de forma física. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Comunicar incidencia (UC-068); Comunicar billetes vendidos (UC-085). Fuente: Glosario: «Conductor» (ENT; ACL 7.1, 7.2). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 09/12/2026  \|  **Versión:** 2.0 |

##### Técnico de cocheras

| **Actor** | **Técnico de cocheras (ACT 008)** |
|---|---|
| **Desc** | Persona especializada del Dpto. de Flota y Cocheras. |
| **Caract** | Hace la revisión diaria de cada vehículo al llegar a la cochera, comprueba la recarga de combustible y consulta y corrige las revisiones. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Registrar revisión diaria (UC-091); Comprobar recarga de combustible (UC-094); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Técnico de cocheras» (ENT; ACL 10.1, 10.2). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 10/12/2026  \|  **Versión:** 2.0 |

##### Mecánico

| **Actor** | **Mecánico (ACT 009)** |
|---|---|
| **Desc** | Mecánico del taller del Dpto. de Flota y Cocheras (S7) que acude a la cochera cuando se le avisa. |
| **Caract** | Recibe el aviso de cambio de neumático y registra el cambio una vez que el neumático nuevo ha llegado. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Solicitar cambio de neumático (UC-095); Registrar cambio de neumático (UC-097). Fuente: Glosario: «Mecánico» (ENT; ACL 10.3); S7. |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

##### Personal de punto de venta

| **Actor** | **Personal de punto de venta (ACT 010)** |
|---|---|
| **Desc** | Personal del Área Comercial y Atención al Viajero que atiende los puntos de venta. |
| **Caract** | Da de alta las tarjetas de transporte de forma presencial, con el teléfono y el tipo de perfil del titular, y las modifica o da de baja. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de tarjetas (UC-081). Fuente: Organigrama; glosario: «Punto de venta», «Tarjeta de transporte» (ENT; ACL 8). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 11/12/2026  \|  **Versión:** 2.0 |

##### Proveedor de combustible (Repsol)

| **Actor** | **Proveedor de combustible (Repsol) (ACT 011)** |
|---|---|
| **Desc** | Empresa externa que suministra el combustible. |
| **Caract** | Actor secundario: recibe el aviso de recarga, envía el camión de combustible y comunica que ha recargado. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Avisar al proveedor de combustible (UC-092); Confirmar recarga de combustible (UC-093). Fuente: Glosario: «Proveedor de combustible» (ENT; ACL 10.2). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

##### Proveedor de neumáticos (Michelin)

| **Actor** | **Proveedor de neumáticos (Michelin) (ACT 012)** |
|---|---|
| **Desc** | Empresa externa que suministra los neumáticos. |
| **Caract** | Actor secundario: recibe el pedido del neumático y comunica su entrega en la cochera. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Solicitar cambio de neumático (UC-095); Confirmar entrega del neumático (UC-096). Fuente: Glosario: «Proveedor de neumáticos» (ENT; ACL 10.3). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 13/12/2026  \|  **Versión:** 2.0 |

##### Pasarela de pago

| **Actor** | **Pasarela de pago (ACT 013)** |
|---|---|
| **Desc** | Servicio externo que cobra la recarga online de la tarjeta. |
| **Caract** | Actor secundario: autoriza o rechaza el cobro de las recargas. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Recargar tarjeta (UC-016). Fuente: Glosario: «Pasarela de pago» (ENT; PLI). |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 09/12/2026  \|  **Versión:** 2.0 |

##### Proveedor de SMS

| **Actor** | **Proveedor de SMS (ACT 014)** |
|---|---|
| **Desc** | Servicio externo que envía los avisos por SMS. |
| **Caract** | Actor secundario: entrega los avisos al teléfono asociado a cada tarjeta. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Enviar aviso por SMS (UC-071). Fuente: Glosario: «Proveedor de SMS» (ACL 8.1). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 14/12/2026  \|  **Versión:** 2.0 |

##### GPS

| **Actor** | **GPS (ACT 015)** |
|---|---|
| **Desc** | Dispositivo físico instalado en cada vehículo. |
| **Caract** | Envía la posición del vehículo, con la que se actualizan el mapa en tiempo real, las horas estimadas y el estado del servicio. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Enviar posición del vehículo (UC-073). Fuente: Glosario: «GPS» (ENT; ACL 3.5). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

#### 4.2.4. Detalle de los casos de uso

#### UC-001 — Consultar mapa en tiempo real

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar mapa en tiempo real (UC-001) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite al visitante ver en el mapa de la isla la posición de todos los vehículos activos y las paradas. De forma excepcional puede filtrar el mapa por línea, consultar un vehículo o consultar una parada (puntos de extensión). |
| **Actores:** | Visitante |
| **Precondiciones:** | Los vehículos activos envían su posición por GPS. |
| **Flujo normal:** | 1. El visitante accede al mapa en tiempo real.<br>2. El sistema muestra el mapa de Gran Canaria con la posición actual de los vehículos activos y las paradas.<br>3. El visitante hace zoom y se desplaza por el mapa.<br>4. El sistema actualiza la posición de los vehículos cada vez que recibe datos del GPS. |
| **Flujo alternativo:** | 2.A. Un vehículo no envía datos desde hace tiempo: el sistema muestra su última posición con la hora a la que se recibió.<br>3.a.1. El visitante abre el filtro de líneas.<br>3.a.2. El sistema muestra el listado de líneas.<br>3.a.3. El visitante selecciona una o varias líneas.<br>3.a.3.A. El visitante quita el filtro: el sistema vuelve a mostrar todos los vehículos.<br>3.a.4. El sistema muestra solo los vehículos, las paradas y el recorrido de esas líneas.<br>3.a.4.A. La línea no tiene vehículos activos en ese momento: el sistema muestra su recorrido y lo indica.<br>3.b.1. El visitante pulsa un vehículo en el mapa.<br>3.b.2. El sistema muestra la línea, el destino, la próxima parada y la hora estimada de llegada a ella, calculada con el GPS.<br>3.b.2.A. El vehículo lleva retraso: el sistema muestra los minutos de retraso respecto a la hora planificada.<br>3.b.3. El sistema muestra la afluencia del vehículo (baja, media o alta), estimada con los billetes vendidos en la expedición.<br>3.b.3.A. No hay datos de ventas de la expedición: el sistema muestra la afluencia como «sin datos».<br>3.b.4. El visitante pulsa la línea y el sistema muestra Consultar información de la línea (UC-005).<br>3.c.1. El visitante selecciona una parada en el mapa o la busca por nombre o código.<br>3.c.2. El sistema muestra su nombre, dirección, municipio, fotos y comentarios.<br>3.c.3. El sistema muestra las líneas que pasan por ella, con un enlace a cada una.<br>3.c.3.A. El visitante pulsa una línea: se muestra Consultar información de la línea (UC-005).<br>3.c.4. El sistema muestra las próximas horas planificadas de paso de cada línea.<br>3.c.4.A. Una línea de la parada está cancelada: el sistema lo indica junto al aviso correspondiente. |
| **Poscondiciones:** | Se muestra el mapa en tiempo real, sin modificar ningún dato. |
| **Referencias:** | • Extendido por: Filtrar mapa por línea (UC-002); Consultar vehículo en el mapa (UC-003); Consultar información de la parada (UC-004)<br>• Requisitos de información: Vehículo, Parada, Línea<br>• Fuentes: ENT; ACL 3; NOT; glosario: «Mapa en tiempo real» |

#### UC-002 — Filtrar mapa por línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Filtrar mapa por línea (UC-002) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite mostrar en el mapa en tiempo real solo los vehículos y las paradas de una línea. Extiende Consultar mapa en tiempo real. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante está consultando el mapa en tiempo real. |
| **Flujo normal:** | 1. El visitante abre el filtro de líneas.<br>2. El sistema muestra el listado de líneas.<br>3. El visitante selecciona una o varias líneas.<br>4. El sistema muestra solo los vehículos, las paradas y el recorrido de esas líneas. |
| **Flujo alternativo:** | 3.A. El visitante quita el filtro: el sistema vuelve a mostrar todos los vehículos.<br>4.A. La línea no tiene vehículos activos en ese momento: el sistema muestra su recorrido y lo indica. |
| **Poscondiciones:** | El mapa muestra solo las líneas elegidas. |
| **Referencias:** | • Extiende a: Consultar mapa en tiempo real (UC-001)<br>• Requisitos de información: Línea, Vehículo<br>• Fuentes: ACL 3; glosario: «Mapa en tiempo real», «Recorrido» |

#### UC-003 — Consultar vehículo en el mapa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar vehículo en el mapa (UC-003) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite ver los datos de un vehículo seleccionado en el mapa: su línea, su próxima parada, la hora estimada de llegada y su afluencia. Extiende Consultar mapa en tiempo real. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante está consultando el mapa en tiempo real. |
| **Flujo normal:** | 1. El visitante pulsa un vehículo en el mapa.<br>2. El sistema muestra la línea, el destino, la próxima parada y la hora estimada de llegada a ella, calculada con el GPS.<br>3. El sistema muestra la afluencia del vehículo (baja, media o alta), estimada con los billetes vendidos en la expedición.<br>4. El visitante pulsa la línea y el sistema muestra Consultar información de la línea (UC-005). |
| **Flujo alternativo:** | 2.A. El vehículo lleva retraso: el sistema muestra los minutos de retraso respecto a la hora planificada.<br>3.A. No hay datos de ventas de la expedición: el sistema muestra la afluencia como «sin datos». |
| **Poscondiciones:** | Se muestran los datos del vehículo, sin modificar ningún dato. |
| **Referencias:** | • Extiende a: Consultar mapa en tiempo real (UC-001)<br>• Requisitos de información: Vehículo, Venta/Ticket, Horario<br>• Fuentes: ENT; ACL 3.4, 3.5; S6; glosario: «Afluencia», «Hora estimada de llegada» |

#### UC-004 — Consultar información de la parada

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar información de la parada (UC-004) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite ver el detalle de una parada: dirección, fotos, líneas que pasan por ella y horas planificadas de paso. Extiende Consultar mapa en tiempo real y también se puede iniciar desde la búsqueda de paradas. |
| **Actores:** | Visitante |
| **Precondiciones:** | La parada está dada de alta. |
| **Flujo normal:** | 1. El visitante selecciona una parada en el mapa o la busca por nombre o código.<br>2. El sistema muestra su nombre, dirección, municipio, fotos y comentarios.<br>3. El sistema muestra las líneas que pasan por ella, con un enlace a cada una.<br>4. El sistema muestra las próximas horas planificadas de paso de cada línea. |
| **Flujo alternativo:** | 3.A. El visitante pulsa una línea: se muestra Consultar información de la línea (UC-005).<br>4.A. Una línea de la parada está cancelada: el sistema lo indica junto al aviso correspondiente. |
| **Poscondiciones:** | Se muestra la parada, sin modificar ningún dato. Solo se muestran horas planificadas (ACL 4.3). |
| **Referencias:** | • Extiende a: Consultar mapa en tiempo real (UC-001)<br>• Requisitos de información: Parada, Línea, Horario<br>• Fuentes: ENT; ACL 3.3, 4.3; PLI p. 9; glosario: «Parada», «Hora planificada» |

#### UC-005 — Consultar información de la línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar información de la línea (UC-005) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite ver el detalle de una línea: recorrido, itinerario de paradas, horario, tarifas y avisos activos. |
| **Actores:** | Visitante |
| **Precondiciones:** | La línea está dada de alta. |
| **Flujo normal:** | 1. El visitante accede al listado de líneas o pulsa una línea desde una parada o un vehículo.<br>2. El sistema muestra el número y el nombre de las líneas.<br>3. El visitante selecciona una línea.<br>4. El sistema muestra su recorrido en el mapa, su itinerario de paradas y su empresa operadora.<br>5. El sistema muestra su horario según el tipo de día y sus tarifas según el tipo de perfil.<br>6. El sistema muestra los avisos activos de la línea. |
| **Flujo alternativo:** | 4.A. El visitante pulsa una parada del itinerario: se muestra Consultar información de la parada (UC-004).<br>6.A. La línea está cancelada: el sistema lo destaca al principio, junto con el aviso. |
| **Poscondiciones:** | Se muestra la línea, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Línea, Parada, Horario, Tarifa, Aviso<br>• Fuentes: ENT; PLI pp. 9 y 18; glosario: «Línea», «Itinerario de línea», «Recorrido» |

#### UC-006 — Consultar tarifas y bonos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar tarifas y bonos (UC-006) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite consultar el precio de los billetes según el tipo de perfil y los bonos y descuentos. |
| **Actores:** | Visitante |
| **Precondiciones:** | Hay tarifas vigentes. |
| **Flujo normal:** | 1. El visitante accede a la sección de tarifas.<br>2. El sistema muestra las tarifas vigentes por línea y tipo de perfil (normal, estudiante, senior).<br>3. El sistema muestra los bonos y descuentos con sus condiciones.<br>4. El sistema recuerda que cada cambio de línea exige un billete nuevo, porque no hay transbordo integrado. |
| **Flujo alternativo:** | 2.A. El visitante filtra por línea o por tipo de perfil: el sistema muestra solo esas tarifas. |
| **Poscondiciones:** | Se muestran las tarifas, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Tarifa, Bono<br>• Fuentes: ENT; ACL 2.4, 5.4; PLI p. 18; glosario: «Tarifa», «Bono o descuento», «Transbordo» |

#### UC-007 — Consultar avisos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar avisos (UC-007) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite ver los avisos activos sobre el estado del servicio: incidencias, cancelaciones y cambios de horario. |
| **Actores:** | Visitante |
| **Precondiciones:** | Ninguna. |
| **Flujo normal:** | 1. El visitante accede a la sección de avisos.<br>2. El sistema muestra los avisos activos, del más reciente al más antiguo, con las líneas y paradas afectadas.<br>3. El visitante filtra por línea.<br>4. El sistema muestra los avisos de esa línea. |
| **Flujo alternativo:** | 2.A. No hay avisos activos: el sistema indica que el servicio funciona con normalidad. |
| **Poscondiciones:** | Se muestran los avisos, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Aviso, Línea<br>• Fuentes: ENT; ACL 4.2, 8.1; glosario: «Aviso» |

#### UC-008 — Consultar información turística y lugares de interés

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar información turística y lugares de interés (UC-008) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite consultar la información turística, cultural y de ocio de la isla y los lugares de interés general, con el transporte público que llega a ellos. |
| **Actores:** | Visitante |
| **Precondiciones:** | Hay lugares de interés dados de alta. |
| **Flujo normal:** | 1. El visitante accede a la sección de turismo y lugares de interés.<br>2. El sistema muestra las categorías: municipios, playas, naturaleza, fiestas, gastronomía, patrimonio, agenda cultural y lugares de interés general.<br>3. El visitante elige una categoría y un lugar.<br>4. El sistema muestra su descripción, su ubicación en el mapa y las líneas y paradas cercanas. |
| **Flujo alternativo:** | 2.A. Una categoría no tiene contenido: el sistema lo indica.<br>4.A. El visitante pulsa «Cómo llegar»: se inicia Planificar viaje origen-destino (UC-009) con el lugar como destino. |
| **Poscondiciones:** | Se muestra la información, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Lugar de interés, Línea, Parada<br>• Fuentes: PLI pp. 20–21; glosario: «Información turística, cultural y de ocio», «Lugar de interés general» |

#### UC-009 — Planificar viaje origen-destino

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Planificar viaje origen-destino (UC-009) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite al visitante, sin registrarse, obtener con el planificador de rutas los itinerarios recomendados para ir de un origen a un destino en una fecha y hora. Siempre localiza las paradas cercanas (UC-011) y calcula los itinerarios recomendados (UC-012). De forma excepcional, el visitante puede seleccionar el origen o el destino en el mapa, ordenar los itinerarios por otro criterio, ver un itinerario en el mapa o imprimirlo (puntos de extensión). |
| **Actores:** | Visitante |
| **Precondiciones:** | Las líneas, paradas, horarios y tarifas están dados de alta. |
| **Flujo normal:** | 1. El visitante accede al planificador de rutas.<br>2. El sistema muestra un formulario para indicar el origen, el destino, la fecha y la hora de salida.<br>3. El visitante introduce el origen y el destino (dirección, parada, municipio, zona o lugar de interés), la fecha y la hora, y confirma.<br>4. El sistema recibe las coordenadas del origen y del destino.<br>5. El sistema busca las paradas en servicio dentro de la distancia máxima a pie.<br>6. El sistema calcula el tiempo a pie hasta cada parada.<br>7. El sistema devuelve las paradas encontradas, de la más cercana a la más lejana.<br>8. El sistema obtiene las expediciones que salen de las paradas cercanas al origen a partir de la hora indicada, según los horarios planificados.<br>9. El sistema combina esas líneas entre sí y con tramos de transporte no ordinario: a pie, en taxi y en tren cuando haya servicio.<br>10. El sistema calcula, para cada itinerario, el tiempo a pie, de espera y de trayecto, y su duración total.<br>11. El sistema calcula el coste: un billete por cada línea según la tarifa (cada transbordo exige un billete nuevo) y el taxi según su tarifa por kilómetro.<br>12. El sistema descarta los itinerarios que usan líneas canceladas y marca los que tienen avisos o incidencias activos.<br>13. Si hay datos GPS de los vehículos, el sistema calcula la hora estimada de llegada al destino.<br>14. El sistema devuelve los itinerarios recomendados ordenados por coste.<br>15. El sistema guarda la consulta origen-destino para las estadísticas.<br>16. El sistema muestra los itinerarios recomendados ordenados por coste, de menor a mayor. De cada uno indica sus condiciones: precio total, duración, hora estimada de llegada al destino, número de transbordos (billetes necesarios), tramos a pie o en taxi y avisos o incidencias activos en sus líneas.<br>17. El visitante selecciona un itinerario recomendado.<br>18. El sistema muestra cada tramo: medio (línea, a pie, taxi o tren), punto de inicio y de fin, hora planificada de salida y de llegada, y coste. |
| **Flujo alternativo:** | 3.A. El origen o el destino es ambiguo o no se encuentra: el sistema muestra sugerencias para que el visitante elija una y se continúa en el paso 4.<br>3.B. El origen y el destino son el mismo punto: el sistema avisa y pide cambiar uno de los dos.<br>3.1. El visitante pulsa «Elegir en el mapa» junto al origen o el destino.<br>3.2. El sistema muestra el mapa.<br>3.3. El visitante pulsa un punto o una parada.<br>3.3.A. El punto está fuera de Gran Canaria: el sistema lo indica y pide elegir otro.<br>3.3.B. El visitante cancela: el sistema vuelve al formulario sin cambios.<br>3.4. El sistema obtiene la dirección o la parada, rellena el campo y vuelve al formulario.<br>4.A. No hay paradas a una distancia razonable a pie: el sistema ofrece un tramo en taxi hasta la parada más cercana o cambiar el origen o el destino.<br>5.A. No hay paradas dentro de la distancia máxima: el sistema lo devuelve a Planificar viaje origen-destino (UC-009), que lo trata en su flujo 4.A.<br>5.B. Todas las líneas de una parada están canceladas: el sistema descarta esa parada.<br>8.A. No existe ningún itinerario para la fecha y la hora indicadas: el sistema lo comunica y propone la siguiente salida disponible.<br>8.B. No hay expediciones desde esa hora: el sistema devuelve una lista vacía y Planificar viaje origen-destino (UC-009) lo trata en su flujo 8.A.<br>13.A. No hay datos GPS: el sistema usa la hora planificada de llegada y lo indica.<br>16.1. El visitante abre el selector de orden.<br>16.2. El sistema muestra los criterios: coste (por defecto), hora estimada de llegada al destino, duración total y número de transbordos.<br>16.3. El visitante elige «hora estimada de llegada».<br>16.3.A. El visitante elige «duración total»: el sistema ordena de menor a mayor duración y se continúa en el paso 6.<br>16.3.B. El visitante elige «número de transbordos»: el sistema ordena de menos a más transbordos y, a igualdad, por coste; se continúa en el paso 6.<br>16.3.C. El visitante vuelve a elegir «coste»: el sistema recupera el orden por defecto.<br>16.4. El sistema reordena los itinerarios ya calculados, sin volver a calcularlos, de la llegada más temprana a la más tardía.<br>16.4.A. Un itinerario no tiene hora estimada por GPS: el sistema usa su hora planificada de llegada y lo indica.<br>16.5. Si dos itinerarios llegan a la misma hora, el sistema pone primero el más barato y, si siguen empatados, el de menos transbordos.<br>16.6. El sistema indica en pantalla el criterio activo y vuelve a la lista de itinerarios.<br>18.a.1. El visitante pulsa «Ver en el mapa».<br>18.a.2. El sistema dibuja cada tramo con un color según el medio (línea, a pie, taxi o tren) y marca las paradas de transbordo.<br>18.a.2.A. El mapa no se puede cargar: el sistema muestra el itinerario como texto y avisa del error.<br>18.a.3. El visitante hace zoom o se desplaza.<br>18.a.4. El visitante pulsa una parada y el sistema muestra Consultar información de la parada (UC-004).<br>18.b.1. El visitante pulsa «Imprimir».<br>18.b.2. El sistema genera una versión imprimible con los tramos, las horas, las paradas, el número de billetes y el coste.<br>18.b.3. El visitante imprime o descarga el documento.<br>18.b.3.A. El visitante cancela: el sistema vuelve al detalle del itinerario. |
| **Poscondiciones:** | Se muestran los itinerarios recomendados y la consulta origen-destino queda guardada. No se modifica ningún dato de transporte. |
| **Referencias:** | • Incluye: Localizar paradas cercanas (UC-011); Calcular itinerarios recomendados (UC-012)<br>• Extendido por: Seleccionar origen o destino en el mapa (UC-010); Ordenar itinerarios recomendados (UC-013); Ver itinerario en el mapa (UC-014); Imprimir itinerario (UC-015)<br>• Requisitos de información: Consulta origen-destino, Línea, Parada, Horario, Tarifa, Incidencia, Aviso<br>• Fuentes: PLI pp. 9–11 y 18–19 (respuesta en no más de 100 ms, p. 10); ENT; ACL 5.1–5.4; NOT, punto 1.º; S2, S4, S5; OBJ-02 |

#### UC-010 — Seleccionar origen o destino en el mapa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Seleccionar origen o destino en el mapa (UC-010) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite marcar el origen o el destino de la consulta pulsando un punto o una parada del mapa. Extiende Planificar viaje origen-destino. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante está rellenando una consulta origen-destino. |
| **Flujo normal:** | 1. El visitante pulsa «Elegir en el mapa» junto al origen o el destino.<br>2. El sistema muestra el mapa.<br>3. El visitante pulsa un punto o una parada.<br>4. El sistema obtiene la dirección o la parada, rellena el campo y vuelve al formulario. |
| **Flujo alternativo:** | 3.A. El punto está fuera de Gran Canaria: el sistema lo indica y pide elegir otro.<br>3.B. El visitante cancela: el sistema vuelve al formulario sin cambios. |
| **Poscondiciones:** | El origen o el destino queda fijado. |
| **Referencias:** | • Extiende a: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Consulta origen-destino, Parada<br>• Fuentes: PLI pp. 8, 10 y 22 |

#### UC-011 — Localizar paradas cercanas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Localizar paradas cercanas (UC-011) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Obtiene las paradas a las que se puede llegar a pie desde el origen y desde las que se puede llegar a pie al destino, con su tiempo a pie. Lo incluye siempre Planificar viaje origen-destino. |
| **Actores:** | Visitante (a través de Planificar viaje origen-destino (UC-009)) |
| **Precondiciones:** | El origen y el destino están localizados en el mapa. |
| **Flujo normal:** | 1. El sistema recibe las coordenadas del origen y del destino.<br>2. El sistema busca las paradas en servicio dentro de la distancia máxima a pie.<br>3. El sistema calcula el tiempo a pie hasta cada parada.<br>4. El sistema devuelve las paradas encontradas, de la más cercana a la más lejana. |
| **Flujo alternativo:** | 2.A. No hay paradas dentro de la distancia máxima: el sistema lo devuelve a Planificar viaje origen-destino (UC-009), que lo trata en su flujo 4.A.<br>2.B. Todas las líneas de una parada están canceladas: el sistema descarta esa parada. |
| **Poscondiciones:** | Se devuelven las paradas cercanas con su tiempo a pie, sin modificar ningún dato. |
| **Referencias:** | • Incluido por: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Parada, Consulta origen-destino<br>• Fuentes: ENT; ACL 5.2; PLI p. 9; glosario: «Tiempo a pie» |

#### UC-012 — Calcular itinerarios recomendados

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Calcular itinerarios recomendados (UC-012) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Calcula los itinerarios recomendados combinando las líneas de transporte ordinario con tramos de transporte no ordinario. Lo incluye siempre Planificar viaje origen-destino. |
| **Actores:** | Visitante (a través de Planificar viaje origen-destino (UC-009)) |
| **Precondiciones:** | Se conocen las paradas cercanas al origen y al destino. |
| **Flujo normal:** | 1. El sistema obtiene las expediciones que salen de las paradas cercanas al origen a partir de la hora indicada, según los horarios planificados.<br>2. El sistema combina esas líneas entre sí y con tramos de transporte no ordinario: a pie, en taxi y en tren cuando haya servicio.<br>3. El sistema calcula, para cada itinerario, el tiempo a pie, de espera y de trayecto, y su duración total.<br>4. El sistema calcula el coste: un billete por cada línea según la tarifa (cada transbordo exige un billete nuevo) y el taxi según su tarifa por kilómetro.<br>5. El sistema descarta los itinerarios que usan líneas canceladas y marca los que tienen avisos o incidencias activos.<br>6. Si hay datos GPS de los vehículos, el sistema calcula la hora estimada de llegada al destino.<br>7. El sistema devuelve los itinerarios recomendados ordenados por coste. |
| **Flujo alternativo:** | 1.A. No hay expediciones desde esa hora: el sistema devuelve una lista vacía y Planificar viaje origen-destino (UC-009) lo trata en su flujo 8.A.<br>6.A. No hay datos GPS: el sistema usa la hora planificada de llegada y lo indica. |
| **Poscondiciones:** | Se devuelven los itinerarios recomendados, sin modificar ningún dato. |
| **Referencias:** | • Incluido por: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Línea, Horario, Tarifa, Incidencia, Aviso, Consulta origen-destino<br>• Fuentes: PLI pp. 9–10; ACL 4.1, 5.2–5.4; NOT, punto 1.º; S2, S4; glosario: «Transporte no ordinario», «Transbordo», «Coste» |

#### UC-013 — Ordenar itinerarios recomendados

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Ordenar itinerarios recomendados (UC-013) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite cambiar el criterio con el que se ordenan los itinerarios recomendados ya calculados. Por defecto se ordenan por coste. Extiende Planificar viaje origen-destino. |
| **Actores:** | Visitante |
| **Precondiciones:** | Se muestran los itinerarios recomendados de una consulta origen-destino. |
| **Flujo normal:** | 1. El visitante abre el selector de orden.<br>2. El sistema muestra los criterios: coste (por defecto), hora estimada de llegada al destino, duración total y número de transbordos.<br>3. El visitante elige «hora estimada de llegada».<br>4. El sistema reordena los itinerarios ya calculados, sin volver a calcularlos, de la llegada más temprana a la más tardía.<br>5. Si dos itinerarios llegan a la misma hora, el sistema pone primero el más barato y, si siguen empatados, el de menos transbordos.<br>6. El sistema indica en pantalla el criterio activo y vuelve a la lista de itinerarios. |
| **Flujo alternativo:** | 3.A. El visitante elige «duración total»: el sistema ordena de menor a mayor duración y se continúa en el paso 6.<br>3.B. El visitante elige «número de transbordos»: el sistema ordena de menos a más transbordos y, a igualdad, por coste; se continúa en el paso 6.<br>3.C. El visitante vuelve a elegir «coste»: el sistema recupera el orden por defecto.<br>4.A. Un itinerario no tiene hora estimada por GPS: el sistema usa su hora planificada de llegada y lo indica. |
| **Poscondiciones:** | Los itinerarios quedan ordenados por el criterio elegido. No se modifica ningún dato. |
| **Referencias:** | • Extiende a: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Consulta origen-destino<br>• Fuentes: ENT; ACL 5.3; NOT, punto 1.º; OBJ-02; glosario: «Coste», «Hora estimada de llegada» |

#### UC-014 — Ver itinerario en el mapa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Ver itinerario en el mapa (UC-014) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite ver sobre el mapa el itinerario recomendado seleccionado. Extiende Planificar viaje origen-destino. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante ha seleccionado un itinerario recomendado. |
| **Flujo normal:** | 1. El visitante pulsa «Ver en el mapa».<br>2. El sistema dibuja cada tramo con un color según el medio (línea, a pie, taxi o tren) y marca las paradas de transbordo.<br>3. El visitante hace zoom o se desplaza.<br>4. El visitante pulsa una parada y el sistema muestra Consultar información de la parada (UC-004). |
| **Flujo alternativo:** | 2.A. El mapa no se puede cargar: el sistema muestra el itinerario como texto y avisa del error. |
| **Poscondiciones:** | El itinerario se muestra en el mapa, sin modificar ningún dato. |
| **Referencias:** | • Extiende a: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Consulta origen-destino, Parada<br>• Fuentes: PLI pp. 10 y 19 |

#### UC-015 — Imprimir itinerario

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Imprimir itinerario (UC-015) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite imprimir o descargar el itinerario recomendado seleccionado. Extiende Planificar viaje origen-destino. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante ha seleccionado un itinerario recomendado. |
| **Flujo normal:** | 1. El visitante pulsa «Imprimir».<br>2. El sistema genera una versión imprimible con los tramos, las horas, las paradas, el número de billetes y el coste.<br>3. El visitante imprime o descarga el documento. |
| **Flujo alternativo:** | 3.A. El visitante cancela: el sistema vuelve al detalle del itinerario. |
| **Poscondiciones:** | Se obtiene la versión imprimible, sin modificar ningún dato. |
| **Referencias:** | • Extiende a: Planificar viaje origen-destino (UC-009)<br>• Requisitos de información: Consulta origen-destino<br>• Fuentes: PLI pp. 10 y 19 |

#### UC-016 — Recargar tarjeta

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Recargar tarjeta (UC-016) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite recargar por internet el saldo de la tarjeta de transporte indicando su número y pagando en la pasarela de pago, sin registrarse. Incluye Validar número de tarjeta. |
| **Actores:** | Visitante, Pasarela de pago |
| **Precondiciones:** | La tarjeta está dada de alta en un punto de venta. |
| **Flujo normal:** | 1. El visitante accede a «Recargar tarjeta».<br>2. El sistema pide el número de tarjeta y el importe.<br>3. El visitante los introduce y confirma.<br>4. El sistema comprueba el formato del número.<br>5. El sistema busca la tarjeta.<br>6. El sistema comprueba que no está dada de baja.<br>7. El sistema devuelve la tarjeta con su tipo de perfil.<br>8. El sistema muestra un resumen con la tarjeta, su tipo de perfil y el importe.<br>9. El visitante confirma y el sistema le envía a la pasarela de pago.<br>10. La pasarela de pago cobra el importe y confirma el pago.<br>11. El sistema suma el saldo, registra la venta telemática con el tipo de perfil en el histórico de ventas y muestra el justificante. |
| **Flujo alternativo:** | 4.A. La tarjeta no existe o está dada de baja: el sistema lo indica y no continúa.<br>4.B. El formato no es correcto: el sistema lo indica.<br>5.A. La tarjeta no existe o está dada de baja: el sistema lo devuelve a Recargar tarjeta (UC-016).<br>9.A. El visitante cancela: no se hace ningún cobro.<br>10.A. La pasarela rechaza el pago: el sistema lo indica y no modifica el saldo.<br>10.B. La pasarela no responde: el sistema cancela la operación y avisa de que no se ha cobrado nada. |
| **Poscondiciones:** | El saldo de la tarjeta queda actualizado y la venta registrada en el histórico de ventas. |
| **Referencias:** | • Incluye: Validar número de tarjeta (UC-017)<br>• Requisitos de información: Tarjeta, Venta/Ticket, Tarifa<br>• Fuentes: ENT; ACL 1.2, 8, 9.1; PLI pp. 17 y 21; OBJ-03; glosario: «Recarga» |

#### UC-017 — Validar número de tarjeta

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Validar número de tarjeta (UC-017) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Comprueba que el número de tarjeta introducido corresponde a una tarjeta dada de alta y activa. Lo incluye Recargar tarjeta. |
| **Actores:** | Visitante (a través de Recargar tarjeta (UC-016)) |
| **Precondiciones:** | Se ha introducido un número de tarjeta. |
| **Flujo normal:** | 1. El sistema comprueba el formato del número.<br>2. El sistema busca la tarjeta.<br>3. El sistema comprueba que no está dada de baja.<br>4. El sistema devuelve la tarjeta con su tipo de perfil. |
| **Flujo alternativo:** | 1.A. El formato no es correcto: el sistema lo indica.<br>2.A. La tarjeta no existe o está dada de baja: el sistema lo devuelve a Recargar tarjeta (UC-016). |
| **Poscondiciones:** | Se sabe si la tarjeta es válida, sin modificar ningún dato. |
| **Referencias:** | • Incluido por: Recargar tarjeta (UC-016)<br>• Requisitos de información: Tarjeta<br>• Fuentes: ENT; ACL 1.2, 8 |

#### UC-018 — Consultar blog

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar blog (UC-018) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite leer las noticias del blog y sus comentarios. De forma excepcional, el visitante puede comentar una noticia (punto de extensión). |
| **Actores:** | Visitante |
| **Precondiciones:** | Ninguna. |
| **Flujo normal:** | 1. El visitante accede al blog.<br>2. El sistema muestra las noticias publicadas, de la más reciente a la más antigua.<br>3. El visitante selecciona una noticia.<br>4. El sistema muestra la noticia completa y sus comentarios. |
| **Flujo alternativo:** | 2.A. No hay noticias: el sistema lo indica.<br>4.1. El visitante pulsa «Comentar».<br>4.2. El sistema muestra un cuadro de texto.<br>4.3. El visitante escribe el comentario y confirma.<br>4.3.A. El comentario está vacío o supera la longitud máxima: el sistema lo indica y permite corregirlo.<br>4.3.B. El visitante cancela: el sistema no guarda nada.<br>4.4. El sistema guarda el comentario y lo publica al momento debajo de la noticia. |
| **Poscondiciones:** | Se muestra la noticia, sin modificar ningún dato. |
| **Referencias:** | • Extendido por: Comentar noticia (UC-019)<br>• Requisitos de información: Noticia, Comentario<br>• Fuentes: ENT; ACL 6.1, 6.3; glosario: «Blog», «Noticia» |

#### UC-019 — Comentar noticia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comentar noticia (UC-019) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite publicar un comentario anónimo, sin registrarse, en una noticia del blog. Se publica al momento, sin moderación previa. Extiende Consultar blog. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante está viendo una noticia. |
| **Flujo normal:** | 1. El visitante pulsa «Comentar».<br>2. El sistema muestra un cuadro de texto.<br>3. El visitante escribe el comentario y confirma.<br>4. El sistema guarda el comentario y lo publica al momento debajo de la noticia. |
| **Flujo alternativo:** | 3.A. El comentario está vacío o supera la longitud máxima: el sistema lo indica y permite corregirlo.<br>3.B. El visitante cancela: el sistema no guarda nada. |
| **Poscondiciones:** | El comentario queda publicado. El gestor de contenidos puede retirarlo después si es inapropiado. |
| **Referencias:** | • Extiende a: Consultar blog (UC-018)<br>• Requisitos de información: Comentario, Noticia<br>• Fuentes: ENT; ACL 6.1; S3; glosario: «Comentario» |

#### UC-020 — Consultar foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar foro (UC-020) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite ver los temas del foro y sus comentarios. De forma excepcional, el visitante puede comentar en un tema (punto de extensión). |
| **Actores:** | Visitante |
| **Precondiciones:** | Ninguna. |
| **Flujo normal:** | 1. El visitante accede al foro.<br>2. El sistema muestra los temas creados por la AUTGC.<br>3. El visitante selecciona un tema.<br>4. El sistema muestra el tema y sus comentarios. |
| **Flujo alternativo:** | 2.A. No hay temas: el sistema lo indica.<br>4.1. El visitante pulsa «Comentar».<br>4.2. El sistema muestra un cuadro de texto.<br>4.3. El visitante escribe el comentario y confirma.<br>4.3.A. El comentario está vacío o es demasiado largo: el sistema lo indica.<br>4.3.B. El visitante cancela: el sistema no guarda nada.<br>4.4. El sistema guarda el comentario y lo publica al momento en el tema. |
| **Poscondiciones:** | Se muestra el tema, sin modificar ningún dato. |
| **Referencias:** | • Extendido por: Comentar en tema del foro (UC-021)<br>• Requisitos de información: Foro, Comentario<br>• Fuentes: ENT; ACL 6.2; glosario: «Foro», «Tema (del foro)» |

#### UC-021 — Comentar en tema del foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comentar en tema del foro (UC-021) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite publicar un comentario anónimo en un tema del foro. Se publica al momento, sin moderación previa. Extiende Consultar foro. |
| **Actores:** | Visitante |
| **Precondiciones:** | El visitante está viendo un tema del foro. |
| **Flujo normal:** | 1. El visitante pulsa «Comentar».<br>2. El sistema muestra un cuadro de texto.<br>3. El visitante escribe el comentario y confirma.<br>4. El sistema guarda el comentario y lo publica al momento en el tema. |
| **Flujo alternativo:** | 3.A. El comentario está vacío o es demasiado largo: el sistema lo indica.<br>3.B. El visitante cancela: el sistema no guarda nada. |
| **Poscondiciones:** | El comentario queda publicado. |
| **Referencias:** | • Extiende a: Consultar foro (UC-020)<br>• Requisitos de información: Comentario, Foro<br>• Fuentes: ENT; ACL 6.2; S3 |

#### UC-022 — Buscar contenidos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Buscar contenidos (UC-022) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite localizar entradas del blog, incluidas las noticias, y contenidos de los foros a partir de palabras clave. |
| **Actores:** | Visitante |
| **Precondiciones:** | Ninguna. |
| **Flujo normal:** | 1. El visitante escribe una o varias palabras clave en el buscador.<br>2. El visitante puede limitar la búsqueda al blog o al foro.<br>3. El sistema busca sin distinguir mayúsculas, minúsculas ni acentos.<br>4. El sistema muestra los resultados con un enlace a cada contenido. |
| **Flujo alternativo:** | 1.A. El visitante no escribe nada: el sistema pide al menos una palabra.<br>4.A. No hay resultados: el sistema lo indica y propone otras palabras. |
| **Poscondiciones:** | Se muestran los resultados, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Noticia, Foro, Comentario<br>• Fuentes: ENT; ACL 6.4; PLI p. 6; C2; glosario: «Buscador» |

#### UC-023 — Iniciar sesión

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Iniciar sesión (UC-023) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite al personal identificarse en el portal para usar las herramientas de su rol. El visitante no necesita iniciar sesión. |
| **Actores:** | Gestor de contenidos, Gestor de líneas, Rol C, Superadministrador, Controlador, Conductor, Técnico de cocheras, Mecánico, Personal de punto de venta |
| **Precondiciones:** | La persona tiene una cuenta activa del personal. |
| **Flujo normal:** | 1. La persona accede a «Acceso del personal».<br>2. El sistema pide el usuario y la contraseña.<br>3. La persona los introduce y confirma.<br>4. El sistema comprueba las credenciales y muestra las opciones de su rol. |
| **Flujo alternativo:** | 4.A. Las credenciales no son correctas: el sistema lo indica sin decir cuál de los dos datos falla.<br>4.B. Se han superado los intentos permitidos: el sistema bloquea la cuenta temporalmente. |
| **Poscondiciones:** | La persona queda identificada con los permisos de su rol. |
| **Referencias:** | • Fuentes: ENT; ACL 2; PLI p. 5 (herramientas de gestión protegidas) |

#### UC-024 — Cerrar sesión

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Cerrar sesión (UC-024) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite al personal salir de su sesión. |
| **Actores:** | Todo el personal (igual que Iniciar sesión (UC-023)) |
| **Precondiciones:** | La persona ha iniciado sesión. |
| **Flujo normal:** | 1. La persona pulsa «Cerrar sesión».<br>2. El sistema cierra la sesión y muestra la página principal del portal. |
| **Flujo alternativo:** | 1.A. La sesión lleva inactiva el tiempo máximo: el sistema la cierra sola. |
| **Poscondiciones:** | La sesión queda cerrada. |
| **Referencias:** | • Fuentes: ENT; ACL 2 |

#### UC-025 — Consultar listado de noticias

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de noticias (UC-025) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite consultar el listado de noticias y el detalle de cada noticia. Desde aquí, de forma excepcional, se puede publicar noticia, modificar noticia o retirar noticia (puntos de extensión). |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de contenidos accede a la gestión de noticias.<br>2. El sistema muestra el listado de noticias.<br>3. El gestor de contenidos filtra o busca por el título.<br>4. El sistema muestra las noticias que coinciden.<br>5. El gestor de contenidos selecciona una noticia.<br>6. El sistema muestra todos sus datos: título, texto, imágenes e idioma. |
| **Flujo alternativo:** | 2.A. No hay noticias: el sistema muestra el listado vacío.<br>2.1. Desde el listado de noticias (UC-025), el gestor de contenidos pulsa «Publicar noticia».<br>2.2. El sistema muestra un formulario con: título, texto, imágenes e idioma.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra noticia con el mismo título.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra noticia con ese dato: el sistema lo indica.<br>2.5. El sistema guarda la noticia y la publica en el blog al momento, sin proceso de aprobación y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Modificar noticia».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y actualiza la noticia en el blog y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Retirar noticia».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.3.A. El gestor de contenidos cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que la noticia está publicada.<br>6.b.5. El sistema retira del blog, junto con sus comentarios, la noticia y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Publicar noticia (UC-026); Modificar noticia (UC-027); Retirar noticia (UC-028)<br>• Requisitos de información: Noticia<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.3; glosario: «Noticia» |

#### UC-026 — Publicar noticia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Publicar noticia (UC-026) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite dar de alta una noticia nueva. Extiende Consultar listado de noticias. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de noticias (UC-025), el gestor de contenidos pulsa «Publicar noticia».<br>2. El sistema muestra un formulario con: título, texto, imágenes e idioma.<br>3. El gestor de contenidos introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra noticia con el mismo título.<br>5. El sistema guarda la noticia y la publica en el blog al momento, sin proceso de aprobación y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra noticia con ese dato: el sistema lo indica. |
| **Poscondiciones:** | La noticia queda dada de alta. |
| **Referencias:** | • Extiende a: Consultar listado de noticias (UC-025)<br>• Requisitos de información: Noticia<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.3; glosario: «Noticia» |

#### UC-027 — Modificar noticia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar noticia (UC-027) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite cambiar los datos de una noticia. Extiende Consultar listado de noticias. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). La noticia existe. |
| **Flujo normal:** | 1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Modificar noticia».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de contenidos cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y actualiza la noticia en el blog y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de la noticia quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de noticias (UC-025)<br>• Requisitos de información: Noticia<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.3; glosario: «Noticia» |

#### UC-028 — Retirar noticia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Retirar noticia (UC-028) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite retirar una noticia. Extiende Consultar listado de noticias. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (publicar y retirar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). La noticia existe. |
| **Flujo normal:** | 1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Retirar noticia».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de contenidos confirma.<br>4. El sistema comprueba que la noticia está publicada.<br>5. El sistema retira del blog, junto con sus comentarios, la noticia y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: no se modifica nada. |
| **Poscondiciones:** | La noticia deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de noticias (UC-025)<br>• Requisitos de información: Noticia<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.3; glosario: «Noticia» |

#### UC-029 — Consultar listado de temas del foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de temas del foro (UC-029) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite consultar el listado de temas del foro y el detalle de cada tema del foro. Desde aquí, de forma excepcional, se puede crear tema del foro, modificar tema del foro o eliminar tema del foro (puntos de extensión). |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de contenidos accede a la gestión de temas del foro.<br>2. El sistema muestra el listado de temas del foro.<br>3. El gestor de contenidos filtra o busca por el título.<br>4. El sistema muestra los temas del foro que coinciden.<br>5. El gestor de contenidos selecciona un tema del foro.<br>6. El sistema muestra todos sus datos: título, descripción e idioma. |
| **Flujo alternativo:** | 2.A. No hay temas del foro: el sistema muestra el listado vacío.<br>2.1. Desde el listado de temas del foro (UC-029), el gestor de contenidos pulsa «Crear tema del foro».<br>2.2. El sistema muestra un formulario con: título, descripción e idioma.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro tema del foro con el mismo título.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro tema del foro con ese dato: el sistema lo indica.<br>2.5. El sistema guarda el tema del foro y lo publica en el foro y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Modificar tema del foro».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Eliminar tema del foro».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.3.A. El gestor de contenidos cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.4.A. El tema tiene comentarios: el sistema avisa de que también se eliminarán y pide una segunda confirmación.<br>6.b.5. El sistema elimina el tema del foro y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear tema del foro (UC-030); Modificar tema del foro (UC-031); Eliminar tema del foro (UC-032)<br>• Requisitos de información: Foro<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.2; C3; glosario: «Tema (del foro)» |

#### UC-030 — Crear tema del foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear tema del foro (UC-030) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite dar de alta un tema del foro nuevo. Extiende Consultar listado de temas del foro. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de temas del foro (UC-029), el gestor de contenidos pulsa «Crear tema del foro».<br>2. El sistema muestra un formulario con: título, descripción e idioma.<br>3. El gestor de contenidos introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro tema del foro con el mismo título.<br>5. El sistema guarda el tema del foro y lo publica en el foro y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro tema del foro con ese dato: el sistema lo indica. |
| **Poscondiciones:** | El tema del foro queda dado de alta. |
| **Referencias:** | • Extiende a: Consultar listado de temas del foro (UC-029)<br>• Requisitos de información: Foro<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.2; C3; glosario: «Tema (del foro)» |

#### UC-031 — Modificar tema del foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar tema del foro (UC-031) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite cambiar los datos de un tema del foro. Extiende Consultar listado de temas del foro. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). El tema del foro existe. |
| **Flujo normal:** | 1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Modificar tema del foro».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de contenidos cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el tema del foro quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de temas del foro (UC-029)<br>• Requisitos de información: Foro<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.2; C3; glosario: «Tema (del foro)» |

#### UC-032 — Eliminar tema del foro

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar tema del foro (UC-032) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite eliminar un tema del foro. Extiende Consultar listado de temas del foro. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia; Superadministrador (crear y eliminar) |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). El tema del foro existe. |
| **Flujo normal:** | 1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Eliminar tema del foro».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de contenidos confirma.<br>4. El sistema comprueba que se puede quitar.<br>5. El sistema elimina el tema del foro y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: no se modifica nada.<br>4.A. El tema tiene comentarios: el sistema avisa de que también se eliminarán y pide una segunda confirmación. |
| **Poscondiciones:** | El tema del foro deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de temas del foro (UC-029)<br>• Requisitos de información: Foro<br>• Fuentes: ENT; ACL 2.1, 2.3, 6.2; C3; glosario: «Tema (del foro)» |

#### UC-033 — Retirar comentario inapropiado

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Retirar comentario inapropiado (UC-033) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite al gestor de contenidos retirar un comentario inapropiado de una noticia o de un tema del foro. Los comentarios se publican sin moderación previa (S3). |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de contenidos accede a una noticia o a un tema del foro.<br>2. El sistema muestra sus comentarios con la opción «Retirar».<br>3. El gestor de contenidos pulsa «Retirar» en un comentario e indica el motivo.<br>4. El sistema pide confirmación.<br>5. El gestor de contenidos confirma.<br>6. El sistema deja de mostrar el comentario en el portal y guarda el motivo y la fecha. |
| **Flujo alternativo:** | 5.A. El gestor de contenidos cancela: el comentario sigue publicado. |
| **Poscondiciones:** | El comentario queda retirado del portal. |
| **Referencias:** | • Requisitos de información: Comentario, Noticia, Foro<br>• Fuentes: ENT; ACL 2.1, 6.1, 6.2; S3 |

#### UC-034 — Consultar listado de lugares de interés

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de lugares de interés (UC-034) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite consultar el listado de lugares de interés y el detalle de cada lugar de interés. Desde aquí, de forma excepcional, se puede crear lugar de interés, modificar lugar de interés o eliminar lugar de interés (puntos de extensión). Supuesto del grupo: las fuentes no dicen qué rol mantiene esta información; se asigna al gestor de contenidos. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de contenidos accede a la gestión de lugares de interés.<br>2. El sistema muestra el listado de lugares de interés.<br>3. El gestor de contenidos filtra o busca por el nombre.<br>4. El sistema muestra los lugares de interés que coinciden.<br>5. El gestor de contenidos selecciona un lugar de interés.<br>6. El sistema muestra todos sus datos: nombre, categoría (sanitario, seguridad, administración, cultural, ocio o turístico), descripción, dirección, coordenadas y fotos. |
| **Flujo alternativo:** | 2.A. No hay lugares de interés: el sistema muestra el listado vacío.<br>2.1. Desde el listado de lugares de interés (UC-034), el gestor de contenidos pulsa «Crear lugar de interés».<br>2.2. El sistema muestra un formulario con: nombre, categoría (sanitario, seguridad, administración, cultural, ocio o turístico), descripción, dirección, coordenadas y fotos.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro lugar de interés con el mismo nombre.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro lugar de interés con ese dato: el sistema lo indica.<br>2.5. El sistema guarda el lugar de interés y lo muestra en la sección de turismo y en el planificador como posible destino y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Modificar lugar de interés».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Eliminar lugar de interés».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.3.A. El gestor de contenidos cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina el lugar de interés y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear lugar de interés (UC-035); Modificar lugar de interés (UC-036); Eliminar lugar de interés (UC-037)<br>• Requisitos de información: Lugar de interés<br>• Fuentes: PLI pp. 20–21; glosario: «Lugar de interés general», «Información turística, cultural y de ocio» |

#### UC-035 — Crear lugar de interés

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear lugar de interés (UC-035) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite dar de alta un lugar de interés nuevo. Extiende Consultar listado de lugares de interés. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de lugares de interés (UC-034), el gestor de contenidos pulsa «Crear lugar de interés».<br>2. El sistema muestra un formulario con: nombre, categoría (sanitario, seguridad, administración, cultural, ocio o turístico), descripción, dirección, coordenadas y fotos.<br>3. El gestor de contenidos introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro lugar de interés con el mismo nombre.<br>5. El sistema guarda el lugar de interés y lo muestra en la sección de turismo y en el planificador como posible destino y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro lugar de interés con ese dato: el sistema lo indica. |
| **Poscondiciones:** | El lugar de interés queda dado de alta. |
| **Referencias:** | • Extiende a: Consultar listado de lugares de interés (UC-034)<br>• Requisitos de información: Lugar de interés<br>• Fuentes: PLI pp. 20–21; glosario: «Lugar de interés general», «Información turística, cultural y de ocio» |

#### UC-036 — Modificar lugar de interés

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar lugar de interés (UC-036) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite cambiar los datos de un lugar de interés. Extiende Consultar listado de lugares de interés. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). El lugar de interés existe. |
| **Flujo normal:** | 1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Modificar lugar de interés».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de contenidos cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el lugar de interés quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de lugares de interés (UC-034)<br>• Requisitos de información: Lugar de interés<br>• Fuentes: PLI pp. 20–21; glosario: «Lugar de interés general», «Información turística, cultural y de ocio» |

#### UC-037 — Eliminar lugar de interés

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar lugar de interés (UC-037) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite eliminar un lugar de interés. Extiende Consultar listado de lugares de interés. |
| **Actores:** | Gestor de contenidos (Rol A); Rol C, por herencia |
| **Precondiciones:** | El gestor de contenidos ha iniciado sesión (UC-023). El lugar de interés existe. |
| **Flujo normal:** | 1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Eliminar lugar de interés».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de contenidos confirma.<br>4. El sistema comprueba que se puede quitar.<br>5. El sistema elimina el lugar de interés y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de contenidos cancela: no se modifica nada. |
| **Poscondiciones:** | El lugar de interés deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de lugares de interés (UC-034)<br>• Requisitos de información: Lugar de interés<br>• Fuentes: PLI pp. 20–21; glosario: «Lugar de interés general», «Información turística, cultural y de ocio» |

#### UC-038 — Consultar listado de líneas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de líneas (UC-038) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite consultar el listado de líneas y el detalle de cada línea. Desde aquí, de forma excepcional, se puede crear línea, modificar línea o eliminar línea (puntos de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de líneas.<br>2. El sistema muestra el listado de líneas.<br>3. El gestor de líneas filtra o busca por el número.<br>4. El sistema muestra las líneas que coinciden.<br>5. El gestor de líneas selecciona una línea.<br>6. El sistema muestra todos sus datos: número, nombre, empresa operadora, parada inicial, parada final, itinerario de paradas, recorrido en el mapa y umbrales de ventas x e y. |
| **Flujo alternativo:** | 2.A. No hay líneas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de líneas (UC-038), el gestor de líneas pulsa «Crear línea».<br>2.2. El sistema muestra un formulario con: número, nombre, empresa operadora, parada inicial, parada final, itinerario de paradas, recorrido en el mapa y umbrales de ventas x e y.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra línea con el mismo número.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra línea con ese dato: el sistema lo indica.<br>2.5. El sistema comprueba que todas las paradas del itinerario existen.<br>2.5.A. Alguna parada no existe: el sistema indica cuál y no deja guardar.<br>2.6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>2.6.A. Los extremos no coinciden: el sistema lo indica y no deja guardar.<br>2.7. El sistema comprueba que no hay paradas repetidas seguidas.<br>2.8. El sistema devuelve que el itinerario es correcto.<br>2.9. El sistema guarda la línea y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Modificar línea».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.3.1. El gestor de líneas abre los umbrales de ventas de la línea.<br>6.a.3.2. El sistema muestra los valores actuales de x e y y la media de billetes vendidos de los últimos días.<br>6.a.3.3. El gestor de líneas introduce los nuevos valores y confirma.<br>6.a.3.4. El sistema comprueba que x es menor que y.<br>6.a.3.4.A. x no es menor que y: el sistema lo indica y no guarda.<br>6.a.3.5. El sistema guarda los umbrales, que se usan desde el siguiente cálculo diario.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema comprueba que todas las paradas del itinerario existen.<br>6.a.5.A. Alguna parada no existe: el sistema indica cuál y no deja guardar.<br>6.a.6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>6.a.6.A. Los extremos no coinciden: el sistema lo indica y no deja guardar.<br>6.a.7. El sistema comprueba que no hay paradas repetidas seguidas.<br>6.a.8. El sistema devuelve que el itinerario es correcto.<br>6.a.9. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Eliminar línea».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba si la línea tiene horarios o ventas registradas.<br>6.b.4.A. La línea tiene ventas registradas: el sistema no la borra, la da de baja y conserva su histórico por motivos fiscales.<br>6.b.5. El sistema elimina la línea y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear línea (UC-039); Modificar línea (UC-040); Eliminar línea (UC-041)<br>• Requisitos de información: Línea, Parada<br>• Fuentes: ENT; ACL 2.1, 2.2; PLI p. 8; glosario: «Línea», «Itinerario de línea», «Recorrido» |

#### UC-039 — Crear línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear línea (UC-039) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite dar de alta una línea nueva. Extiende Consultar listado de líneas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de líneas (UC-038), el gestor de líneas pulsa «Crear línea».<br>2. El sistema muestra un formulario con: número, nombre, empresa operadora, parada inicial, parada final, itinerario de paradas, recorrido en el mapa y umbrales de ventas x e y.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra línea con el mismo número.<br>5. El sistema comprueba que todas las paradas del itinerario existen.<br>6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>7. El sistema comprueba que no hay paradas repetidas seguidas.<br>8. El sistema devuelve que el itinerario es correcto.<br>9. El sistema guarda la línea y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra línea con ese dato: el sistema lo indica.<br>5.A. Alguna parada no existe: el sistema indica cuál y no deja guardar.<br>6.A. Los extremos no coinciden: el sistema lo indica y no deja guardar. |
| **Poscondiciones:** | La línea queda dada de alta. |
| **Referencias:** | • Incluye: Verificar itinerario de línea (UC-042)<br>• Extiende a: Consultar listado de líneas (UC-038)<br>• Requisitos de información: Línea, Parada<br>• Fuentes: ENT; ACL 2.1, 2.2; PLI p. 8; glosario: «Línea», «Itinerario de línea», «Recorrido» |

#### UC-040 — Modificar línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar línea (UC-040) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite cambiar los datos de una línea. Extiende Consultar listado de líneas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La línea existe. |
| **Flujo normal:** | 1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Modificar línea».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema comprueba que todas las paradas del itinerario existen.<br>6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>7. El sistema comprueba que no hay paradas repetidas seguidas.<br>8. El sistema devuelve que el itinerario es correcto.<br>9. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>3.1. El gestor de líneas abre los umbrales de ventas de la línea.<br>3.2. El sistema muestra los valores actuales de x e y y la media de billetes vendidos de los últimos días.<br>3.3. El gestor de líneas introduce los nuevos valores y confirma.<br>3.4. El sistema comprueba que x es menor que y.<br>3.4.A. x no es menor que y: el sistema lo indica y no guarda.<br>3.5. El sistema guarda los umbrales, que se usan desde el siguiente cálculo diario.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>5.A. Alguna parada no existe: el sistema indica cuál y no deja guardar.<br>6.A. Los extremos no coinciden: el sistema lo indica y no deja guardar. |
| **Poscondiciones:** | Los datos de la línea quedan actualizados. |
| **Referencias:** | • Incluye: Verificar itinerario de línea (UC-042)<br>• Extendido por: Configurar umbrales de ventas (UC-043)<br>• Extiende a: Consultar listado de líneas (UC-038)<br>• Requisitos de información: Línea, Parada<br>• Fuentes: ENT; ACL 2.1, 2.2; PLI p. 8; glosario: «Línea», «Itinerario de línea», «Recorrido» |

#### UC-041 — Eliminar línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar línea (UC-041) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite eliminar una línea. Extiende Consultar listado de líneas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La línea existe. |
| **Flujo normal:** | 1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Eliminar línea».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba si la línea tiene horarios o ventas registradas.<br>5. El sistema elimina la línea y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada.<br>4.A. La línea tiene ventas registradas: el sistema no la borra, la da de baja y conserva su histórico por motivos fiscales. |
| **Poscondiciones:** | La línea deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de líneas (UC-038)<br>• Requisitos de información: Línea, Parada<br>• Fuentes: ENT; ACL 2.1, 2.2; PLI p. 8; glosario: «Línea», «Itinerario de línea», «Recorrido» |

#### UC-042 — Verificar itinerario de línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Verificar itinerario de línea (UC-042) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Comprueba que el itinerario de una línea es coherente antes de guardarlo. Lo incluyen Crear línea y Modificar línea. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | Se está creando o modificando una línea. |
| **Flujo normal:** | 1. El sistema comprueba que todas las paradas del itinerario existen.<br>2. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>3. El sistema comprueba que no hay paradas repetidas seguidas.<br>4. El sistema devuelve que el itinerario es correcto. |
| **Flujo alternativo:** | 1.A. Alguna parada no existe: el sistema indica cuál y no deja guardar.<br>2.A. Los extremos no coinciden: el sistema lo indica y no deja guardar. |
| **Poscondiciones:** | Se sabe si el itinerario es correcto, sin modificar ningún dato. |
| **Referencias:** | • Incluido por: Crear línea (UC-039); Modificar línea (UC-040)<br>• Requisitos de información: Línea, Parada<br>• Fuentes: PLI pp. 7–8; glosario: «Itinerario de línea» |

#### UC-043 — Configurar umbrales de ventas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Configurar umbrales de ventas (UC-043) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite fijar los umbrales de ventas x e y de una línea, con los que se decide cada día si se reduce o se amplía su servicio. Extiende Modificar línea. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas está modificando una línea. |
| **Flujo normal:** | 1. El gestor de líneas abre los umbrales de ventas de la línea.<br>2. El sistema muestra los valores actuales de x e y y la media de billetes vendidos de los últimos días.<br>3. El gestor de líneas introduce los nuevos valores y confirma.<br>4. El sistema comprueba que x es menor que y.<br>5. El sistema guarda los umbrales, que se usan desde el siguiente cálculo diario. |
| **Flujo alternativo:** | 4.A. x no es menor que y: el sistema lo indica y no guarda. |
| **Poscondiciones:** | Los umbrales de la línea quedan actualizados. |
| **Referencias:** | • Extiende a: Modificar línea (UC-040)<br>• Requisitos de información: Línea<br>• Fuentes: ACL 4.4; NOT; S1; glosario: «Umbrales de ventas (x, y)» |

#### UC-044 — Consultar listado de paradas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de paradas (UC-044) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite consultar el listado de paradas y el detalle de cada parada. Desde aquí, de forma excepcional, se puede crear parada, modificar parada o eliminar parada (puntos de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de paradas.<br>2. El sistema muestra el listado de paradas.<br>3. El gestor de líneas filtra o busca por el código.<br>4. El sistema muestra las paradas que coinciden.<br>5. El gestor de líneas selecciona una parada.<br>6. El sistema muestra todos sus datos: código, nombre, dirección postal, municipio, coordenadas y fotos. |
| **Flujo alternativo:** | 2.A. No hay paradas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de paradas (UC-044), el gestor de líneas pulsa «Crear parada».<br>2.2. El sistema muestra un formulario con: código, nombre, dirección postal, municipio, coordenadas y fotos.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra parada con el mismo código.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra parada con ese dato: el sistema lo indica.<br>2.5. El sistema guarda la parada y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Modificar parada».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Eliminar parada».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que la parada no forma parte del itinerario de ninguna línea.<br>6.b.4.A. La parada está en el itinerario de alguna línea: el sistema indica qué líneas y no la elimina.<br>6.b.5. El sistema elimina la parada y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear parada (UC-045); Modificar parada (UC-046); Eliminar parada (UC-047)<br>• Requisitos de información: Parada<br>• Fuentes: ENT; ACL 2.1, 3.3; PLI p. 8; C3; glosario: «Parada» |

#### UC-045 — Crear parada

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear parada (UC-045) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite dar de alta una parada nueva. Extiende Consultar listado de paradas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de paradas (UC-044), el gestor de líneas pulsa «Crear parada».<br>2. El sistema muestra un formulario con: código, nombre, dirección postal, municipio, coordenadas y fotos.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra parada con el mismo código.<br>5. El sistema guarda la parada y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra parada con ese dato: el sistema lo indica. |
| **Poscondiciones:** | La parada queda dada de alta. |
| **Referencias:** | • Extiende a: Consultar listado de paradas (UC-044)<br>• Requisitos de información: Parada<br>• Fuentes: ENT; ACL 2.1, 3.3; PLI p. 8; C3; glosario: «Parada» |

#### UC-046 — Modificar parada

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar parada (UC-046) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite cambiar los datos de una parada. Extiende Consultar listado de paradas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La parada existe. |
| **Flujo normal:** | 1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Modificar parada».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de la parada quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de paradas (UC-044)<br>• Requisitos de información: Parada<br>• Fuentes: ENT; ACL 2.1, 3.3; PLI p. 8; C3; glosario: «Parada» |

#### UC-047 — Eliminar parada

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar parada (UC-047) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite eliminar una parada. Extiende Consultar listado de paradas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La parada existe. |
| **Flujo normal:** | 1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Eliminar parada».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que la parada no forma parte del itinerario de ninguna línea.<br>5. El sistema elimina la parada y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada.<br>4.A. La parada está en el itinerario de alguna línea: el sistema indica qué líneas y no la elimina. |
| **Poscondiciones:** | La parada deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de paradas (UC-044)<br>• Requisitos de información: Parada<br>• Fuentes: ENT; ACL 2.1, 3.3; PLI p. 8; C3; glosario: «Parada» |

#### UC-048 — Consultar listado de horarios

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de horarios (UC-048) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite consultar el listado de horarios y el detalle de cada horario. Desde aquí, de forma excepcional, se puede crear horario, modificar horario o eliminar horario (puntos de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de horarios.<br>2. El sistema muestra el listado de horarios.<br>3. El gestor de líneas filtra o busca por la línea.<br>4. El sistema muestra los horarios que coinciden.<br>5. El gestor de líneas selecciona un horario.<br>6. El sistema muestra todos sus datos: línea, tipo de día (laborable, sábado o festivo), periodo de vigencia y expediciones, cada una con su hora de inicio y las horas planificadas de paso por cada parada. |
| **Flujo alternativo:** | 2.A. No hay horarios: el sistema muestra el listado vacío.<br>2.1. Desde el listado de horarios (UC-048), el gestor de líneas pulsa «Crear horario».<br>2.2. El sistema muestra un formulario con: línea, tipo de día (laborable, sábado o festivo), periodo de vigencia y expediciones, cada una con su hora de inicio y las horas planificadas de paso por cada parada.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro horario con la misma línea, tipo de día y periodo.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro horario con ese dato: el sistema lo indica.<br>2.4.C. Las horas de paso de una expedición no van en orden a lo largo del itinerario: el sistema lo indica.<br>2.5. El sistema guarda el horario y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Modificar horario».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y publica en el portal un aviso de cambio de horario y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Eliminar horario».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que el horario no está vigente hoy.<br>6.b.4.A. El horario está vigente: el sistema pide que antes se dé de alta el horario que lo sustituye.<br>6.b.5. El sistema elimina el horario y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear horario (UC-049); Modificar horario (UC-050); Eliminar horario (UC-051)<br>• Requisitos de información: Horario, Línea<br>• Fuentes: ENT; ACL 2.1, 2.4; PLI p. 7; glosario: «Horario», «Expedición», «Hora planificada» |

#### UC-049 — Crear horario

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear horario (UC-049) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite dar de alta un horario nuevo. Extiende Consultar listado de horarios. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de horarios (UC-048), el gestor de líneas pulsa «Crear horario».<br>2. El sistema muestra un formulario con: línea, tipo de día (laborable, sábado o festivo), periodo de vigencia y expediciones, cada una con su hora de inicio y las horas planificadas de paso por cada parada.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro horario con la misma línea, tipo de día y periodo.<br>5. El sistema guarda el horario y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro horario con ese dato: el sistema lo indica.<br>4.C. Las horas de paso de una expedición no van en orden a lo largo del itinerario: el sistema lo indica. |
| **Poscondiciones:** | El horario queda dado de alta. |
| **Referencias:** | • Extiende a: Consultar listado de horarios (UC-048)<br>• Requisitos de información: Horario, Línea<br>• Fuentes: ENT; ACL 2.1, 2.4; PLI p. 7; glosario: «Horario», «Expedición», «Hora planificada» |

#### UC-050 — Modificar horario

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar horario (UC-050) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite cambiar los datos de un horario. Extiende Consultar listado de horarios. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El horario existe. |
| **Flujo normal:** | 1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Modificar horario».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y publica en el portal un aviso de cambio de horario y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el horario quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de horarios (UC-048)<br>• Requisitos de información: Horario, Línea<br>• Fuentes: ENT; ACL 2.1, 2.4; PLI p. 7; glosario: «Horario», «Expedición», «Hora planificada» |

#### UC-051 — Eliminar horario

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar horario (UC-051) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite eliminar un horario. Extiende Consultar listado de horarios. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El horario existe. |
| **Flujo normal:** | 1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Eliminar horario».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que el horario no está vigente hoy.<br>5. El sistema elimina el horario y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada.<br>4.A. El horario está vigente: el sistema pide que antes se dé de alta el horario que lo sustituye. |
| **Poscondiciones:** | El horario deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de horarios (UC-048)<br>• Requisitos de información: Horario, Línea<br>• Fuentes: ENT; ACL 2.1, 2.4; PLI p. 7; glosario: «Horario», «Expedición», «Hora planificada» |

#### UC-052 — Consultar listado de tarifas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de tarifas (UC-052) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite consultar el listado de tarifas y el detalle de cada tarifa. Desde aquí, de forma excepcional, se puede crear tarifa, modificar tarifa o eliminar tarifa (puntos de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de tarifas.<br>2. El sistema muestra el listado de tarifas.<br>3. El gestor de líneas filtra o busca por la línea.<br>4. El sistema muestra las tarifas que coinciden.<br>5. El gestor de líneas selecciona una tarifa.<br>6. El sistema muestra todos sus datos: línea, tipo de perfil (normal, estudiante o senior), precio y fecha de inicio. |
| **Flujo alternativo:** | 2.A. No hay tarifas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de tarifas (UC-052), el gestor de líneas pulsa «Crear tarifa».<br>2.2. El sistema muestra un formulario con: línea, tipo de perfil (normal, estudiante o senior), precio y fecha de inicio.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra tarifa con la misma línea, tipo de perfil y fecha de inicio.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra tarifa con ese dato: el sistema lo indica.<br>2.5. El sistema guarda la tarifa y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Modificar tarifa».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.3.B. La nueva tarifa empieza en una fecha futura: el sistema mantiene la actual hasta esa fecha.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Eliminar tarifa».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que la tarifa no es la única vigente para esa línea y perfil.<br>6.b.4.A. Es la única tarifa vigente: el sistema no deja eliminarla.<br>6.b.5. El sistema elimina la tarifa y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear tarifa (UC-053); Modificar tarifa (UC-054); Eliminar tarifa (UC-055)<br>• Requisitos de información: Tarifa, Línea<br>• Fuentes: ENT; ACL 2.4; glosario: «Tarifa», «Tipo de perfil» |

#### UC-053 — Crear tarifa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear tarifa (UC-053) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite dar de alta una tarifa nueva. Extiende Consultar listado de tarifas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de tarifas (UC-052), el gestor de líneas pulsa «Crear tarifa».<br>2. El sistema muestra un formulario con: línea, tipo de perfil (normal, estudiante o senior), precio y fecha de inicio.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra tarifa con la misma línea, tipo de perfil y fecha de inicio.<br>5. El sistema guarda la tarifa y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra tarifa con ese dato: el sistema lo indica. |
| **Poscondiciones:** | La tarifa queda dada de alta. |
| **Referencias:** | • Extiende a: Consultar listado de tarifas (UC-052)<br>• Requisitos de información: Tarifa, Línea<br>• Fuentes: ENT; ACL 2.4; glosario: «Tarifa», «Tipo de perfil» |

#### UC-054 — Modificar tarifa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar tarifa (UC-054) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite cambiar los datos de una tarifa. Extiende Consultar listado de tarifas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La tarifa existe. |
| **Flujo normal:** | 1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Modificar tarifa».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>3.B. La nueva tarifa empieza en una fecha futura: el sistema mantiene la actual hasta esa fecha.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de la tarifa quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de tarifas (UC-052)<br>• Requisitos de información: Tarifa, Línea<br>• Fuentes: ENT; ACL 2.4; glosario: «Tarifa», «Tipo de perfil» |

#### UC-055 — Eliminar tarifa

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar tarifa (UC-055) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite eliminar una tarifa. Extiende Consultar listado de tarifas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador (modificar) |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La tarifa existe. |
| **Flujo normal:** | 1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Eliminar tarifa».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que la tarifa no es la única vigente para esa línea y perfil.<br>5. El sistema elimina la tarifa y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada.<br>4.A. Es la única tarifa vigente: el sistema no deja eliminarla. |
| **Poscondiciones:** | La tarifa deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de tarifas (UC-052)<br>• Requisitos de información: Tarifa, Línea<br>• Fuentes: ENT; ACL 2.4; glosario: «Tarifa», «Tipo de perfil» |

#### UC-056 — Consultar listado de bonos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de bonos (UC-056) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite consultar el listado de bonos y descuentos y el detalle de cada bono. Desde aquí, de forma excepcional, se puede crear bono, modificar bono o eliminar bono (puntos de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de bonos y descuentos.<br>2. El sistema muestra el listado de bonos y descuentos.<br>3. El gestor de líneas filtra o busca por el nombre.<br>4. El sistema muestra los bonos y descuentos que coinciden.<br>5. El gestor de líneas selecciona un bono.<br>6. El sistema muestra todos sus datos: nombre, descripción, tipos de perfil a los que se aplica, precio o descuento y vigencia. |
| **Flujo alternativo:** | 2.A. No hay bonos y descuentos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de bonos y descuentos (UC-056), el gestor de líneas pulsa «Crear bono».<br>2.2. El sistema muestra un formulario con: nombre, descripción, tipos de perfil a los que se aplica, precio o descuento y vigencia.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro bono con el mismo nombre.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro bono con ese dato: el sistema lo indica.<br>2.5. El sistema guarda el bono y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Modificar bono».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Eliminar bono».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina el bono y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear bono (UC-057); Modificar bono (UC-058); Eliminar bono (UC-059)<br>• Requisitos de información: Bono, Tarifa<br>• Fuentes: PLI p. 18; glosario: «Bono o descuento» |

#### UC-057 — Crear bono

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear bono (UC-057) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite dar de alta un bono nuevo. Extiende Consultar listado de bonos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de bonos y descuentos (UC-056), el gestor de líneas pulsa «Crear bono».<br>2. El sistema muestra un formulario con: nombre, descripción, tipos de perfil a los que se aplica, precio o descuento y vigencia.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro bono con el mismo nombre.<br>5. El sistema guarda el bono y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro bono con ese dato: el sistema lo indica. |
| **Poscondiciones:** | El bono queda dado de alta. |
| **Referencias:** | • Extiende a: Consultar listado de bonos (UC-056)<br>• Requisitos de información: Bono, Tarifa<br>• Fuentes: PLI p. 18; glosario: «Bono o descuento» |

#### UC-058 — Modificar bono

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar bono (UC-058) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite cambiar los datos de un bono. Extiende Consultar listado de bonos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El bono existe. |
| **Flujo normal:** | 1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Modificar bono».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el bono quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de bonos (UC-056)<br>• Requisitos de información: Bono, Tarifa<br>• Fuentes: PLI p. 18; glosario: «Bono o descuento» |

#### UC-059 — Eliminar bono

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar bono (UC-059) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite eliminar un bono. Extiende Consultar listado de bonos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El bono existe. |
| **Flujo normal:** | 1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Eliminar bono».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que se puede quitar.<br>5. El sistema elimina el bono y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada. |
| **Poscondiciones:** | El bono deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de bonos (UC-056)<br>• Requisitos de información: Bono, Tarifa<br>• Fuentes: PLI p. 18; glosario: «Bono o descuento» |

#### UC-060 — Consultar listado de vehículos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de vehículos (UC-060) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite consultar el listado de vehículos y el detalle de cada vehículo. Desde aquí, de forma excepcional, se puede crear vehículo, modificar vehículo o eliminar vehículo (puntos de extensión). Supuesto del grupo: las fuentes no dicen qué rol da de alta los vehículos; se asigna al gestor de líneas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de vehículos.<br>2. El sistema muestra el listado de vehículos.<br>3. El gestor de líneas filtra o busca por la matrícula.<br>4. El sistema muestra los vehículos que coinciden.<br>5. El gestor de líneas selecciona un vehículo.<br>6. El sistema muestra todos sus datos: matrícula, número de flota, empresa operadora, identificador del GPS, capacidad y si está adaptado a personas con movilidad reducida. |
| **Flujo alternativo:** | 2.A. No hay vehículos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de vehículos (UC-060), el gestor de líneas pulsa «Crear vehículo».<br>2.2. El sistema muestra un formulario con: matrícula, número de flota, empresa operadora, identificador del GPS, capacidad y si está adaptado a personas con movilidad reducida.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro vehículo con la misma matrícula.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro vehículo con ese dato: el sistema lo indica.<br>2.5. El sistema guarda el vehículo y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Modificar vehículo».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Eliminar vehículo».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que el vehículo no está prestando servicio hoy.<br>6.b.4.A. El vehículo está en servicio: el sistema no deja eliminarlo hasta que termine la jornada.<br>6.b.5. El sistema elimina el vehículo y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear vehículo (UC-061); Modificar vehículo (UC-062); Eliminar vehículo (UC-063)<br>• Requisitos de información: Vehículo<br>• Fuentes: ENT; ACL 3.5, 10.1; PLI p. 19; glosario: «Vehículo», «GPS» |

#### UC-061 — Crear vehículo

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear vehículo (UC-061) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite dar de alta un vehículo nuevo. Extiende Consultar listado de vehículos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de vehículos (UC-060), el gestor de líneas pulsa «Crear vehículo».<br>2. El sistema muestra un formulario con: matrícula, número de flota, empresa operadora, identificador del GPS, capacidad y si está adaptado a personas con movilidad reducida.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro vehículo con la misma matrícula.<br>5. El sistema guarda el vehículo y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro vehículo con ese dato: el sistema lo indica. |
| **Poscondiciones:** | El vehículo queda dado de alta. |
| **Referencias:** | • Extiende a: Consultar listado de vehículos (UC-060)<br>• Requisitos de información: Vehículo<br>• Fuentes: ENT; ACL 3.5, 10.1; PLI p. 19; glosario: «Vehículo», «GPS» |

#### UC-062 — Modificar vehículo

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar vehículo (UC-062) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite cambiar los datos de un vehículo. Extiende Consultar listado de vehículos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El vehículo existe. |
| **Flujo normal:** | 1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Modificar vehículo».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el vehículo quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de vehículos (UC-060)<br>• Requisitos de información: Vehículo<br>• Fuentes: ENT; ACL 3.5, 10.1; PLI p. 19; glosario: «Vehículo», «GPS» |

#### UC-063 — Eliminar vehículo

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar vehículo (UC-063) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite eliminar un vehículo. Extiende Consultar listado de vehículos. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). El vehículo existe. |
| **Flujo normal:** | 1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Eliminar vehículo».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que el vehículo no está prestando servicio hoy.<br>5. El sistema elimina el vehículo y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada.<br>4.A. El vehículo está en servicio: el sistema no deja eliminarlo hasta que termine la jornada. |
| **Poscondiciones:** | El vehículo deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de vehículos (UC-060)<br>• Requisitos de información: Vehículo<br>• Fuentes: ENT; ACL 3.5, 10.1; PLI p. 19; glosario: «Vehículo», «GPS» |

#### UC-064 — Consultar listado de alarmas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de alarmas (UC-064) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite consultar el listado de alarmas y el detalle de cada alarma. Desde aquí, de forma excepcional, se puede crear alarma, modificar alarma o eliminar alarma (puntos de extensión). Solo los gestores de líneas pueden crear alarmas (ACL 2.2). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El gestor de líneas accede a la gestión de alarmas.<br>2. El sistema muestra el listado de alarmas.<br>3. El gestor de líneas filtra o busca por el nombre.<br>4. El sistema muestra las alarmas que coinciden.<br>5. El gestor de líneas selecciona una alarma.<br>6. El sistema muestra todos sus datos: nombre, condición (variable, comparación y valor; por ejemplo, retraso de más de N minutos en una parada), líneas a las que se aplica y si genera un aviso. |
| **Flujo alternativo:** | 2.A. No hay alarmas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de alarmas (UC-064), el gestor de líneas pulsa «Crear alarma».<br>2.2. El sistema muestra un formulario con: nombre, condición (variable, comparación y valor; por ejemplo, retraso de más de N minutos en una parada), líneas a las que se aplica y si genera un aviso.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra alarma con el mismo nombre.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra alarma con ese dato: el sistema lo indica.<br>2.5. El sistema guarda la alarma, que el sistema empieza a evaluar con los datos de la explotación (UC-074) y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Modificar alarma».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Eliminar alarma».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.3.A. El gestor de líneas cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina la alarma y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Crear alarma (UC-065); Modificar alarma (UC-066); Eliminar alarma (UC-067)<br>• Requisitos de información: Alarma, Línea<br>• Fuentes: ACL 2.2; PLI p. 12; glosario: «Alarma», «Condición parametrizable» |

#### UC-065 — Crear alarma

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Crear alarma (UC-065) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite dar de alta una alarma nueva. Extiende Consultar listado de alarmas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de alarmas (UC-064), el gestor de líneas pulsa «Crear alarma».<br>2. El sistema muestra un formulario con: nombre, condición (variable, comparación y valor; por ejemplo, retraso de más de N minutos en una parada), líneas a las que se aplica y si genera un aviso.<br>3. El gestor de líneas introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra alarma con el mismo nombre.<br>5. El sistema guarda la alarma, que el sistema empieza a evaluar con los datos de la explotación (UC-074) y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra alarma con ese dato: el sistema lo indica. |
| **Poscondiciones:** | La alarma queda dada de alta. |
| **Referencias:** | • Extiende a: Consultar listado de alarmas (UC-064)<br>• Requisitos de información: Alarma, Línea<br>• Fuentes: ACL 2.2; PLI p. 12; glosario: «Alarma», «Condición parametrizable» |

#### UC-066 — Modificar alarma

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar alarma (UC-066) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite cambiar los datos de una alarma. Extiende Consultar listado de alarmas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La alarma existe. |
| **Flujo normal:** | 1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Modificar alarma».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El gestor de líneas cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de la alarma quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de alarmas (UC-064)<br>• Requisitos de información: Alarma, Línea<br>• Fuentes: ACL 2.2; PLI p. 12; glosario: «Alarma», «Condición parametrizable» |

#### UC-067 — Eliminar alarma

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Eliminar alarma (UC-067) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite eliminar una alarma. Extiende Consultar listado de alarmas. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El gestor de líneas ha iniciado sesión (UC-023). La alarma existe. |
| **Flujo normal:** | 1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Eliminar alarma».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El gestor de líneas confirma.<br>4. El sistema comprueba que se puede quitar.<br>5. El sistema elimina la alarma y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: no se modifica nada. |
| **Poscondiciones:** | La alarma deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de alarmas (UC-064)<br>• Requisitos de información: Alarma, Línea<br>• Fuentes: ACL 2.2; PLI p. 12; glosario: «Alarma», «Condición parametrizable» |

#### UC-068 — Comunicar incidencia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comunicar incidencia (UC-068) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite al conductor comunicar una incidencia del día. La información se considera verídica. De forma excepcional, si impide prestar el servicio, se cancela el servicio de la línea (punto de extensión). |
| **Actores:** | Conductor |
| **Precondiciones:** | El conductor ha iniciado sesión (UC-023) y está prestando servicio en una línea. |
| **Flujo normal:** | 1. El conductor accede a «Comunicar incidencia».<br>2. El sistema muestra su línea y su expedición actual.<br>3. El conductor indica el tipo (accidente, problema en la ruta, pelea u otro), la descripción, la parada o el tramo y si impide prestar el servicio, y confirma.<br>4. El sistema registra la incidencia como verídica, con la fecha y la hora.<br>5. El sistema la muestra al gestor de líneas y al superadministrador y la tiene en cuenta en el planificador de rutas. |
| **Flujo alternativo:** | 3.A. Falta el tipo o la descripción: el sistema lo indica.<br>3.B. La incidencia impide prestar el servicio.<br>3.B.1. El sistema marca como cancelada la expedición o la línea afectada.<br>3.B.1.A. La incidencia solo afecta a una parte del recorrido: el sistema cancela solo las paradas de ese tramo.<br>3.B.2. El sistema cambia el estado del servicio a «cancelado».<br>3.B.3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>3.B.4. El sistema publica el aviso en el portal.<br>3.B.5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>3.B.5.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>3.B.6. El sistema envía el texto del aviso al proveedor de SMS.<br>3.B.7. El proveedor de SMS confirma el envío.<br>3.B.7.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal.<br>3.B.8. El sistema registra la fecha y el número de mensajes enviados.<br>3.B.9. El planificador de rutas deja de usar la línea mientras dure la cancelación. |
| **Poscondiciones:** | La incidencia queda registrada. |
| **Referencias:** | • Extendido por: Cancelar servicio de la línea (UC-069)<br>• Requisitos de información: Incidencia, Línea, Vehículo<br>• Fuentes: ENT; ACL 4.2, 7.1, 7.2; C1; glosario: «Incidencia» |

#### UC-069 — Cancelar servicio de la línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Cancelar servicio de la línea (UC-069) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 10/12/2026 |
| **Descripción:** | Marca como cancelado el servicio de una línea cuando una incidencia impide prestarlo y genera un aviso. Extiende Comunicar incidencia. |
| **Actores:** | Conductor |
| **Precondiciones:** | Se ha comunicado una incidencia que impide prestar el servicio. |
| **Flujo normal:** | 1. El sistema marca como cancelada la expedición o la línea afectada.<br>2. El sistema cambia el estado del servicio a «cancelado».<br>3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>4. El sistema publica el aviso en el portal.<br>5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>6. El sistema envía el texto del aviso al proveedor de SMS.<br>7. El proveedor de SMS confirma el envío.<br>8. El sistema registra la fecha y el número de mensajes enviados.<br>9. El planificador de rutas deja de usar la línea mientras dure la cancelación. |
| **Flujo alternativo:** | 1.A. La incidencia solo afecta a una parte del recorrido: el sistema cancela solo las paradas de ese tramo.<br>5.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>7.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal. |
| **Poscondiciones:** | La línea queda cancelada y el aviso publicado. |
| **Referencias:** | • Incluye: Generar aviso (UC-070)<br>• Extiende a: Comunicar incidencia (UC-068)<br>• Requisitos de información: Línea, Incidencia, Aviso<br>• Fuentes: ENT; ACL 4.2; C1; glosario: «Estado del servicio» |

#### UC-070 — Generar aviso

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Generar aviso (UC-070) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 10/12/2026 |
| **Descripción:** | El sistema crea y publica un aviso a partir de una cancelación o de una alarma. Lo incluyen Cancelar servicio de la línea y Disparar alarma. |
| **Actores:** | Conductor o GPS (según el caso de uso que lo incluye) |
| **Precondiciones:** | Se ha cancelado un servicio o se ha disparado una alarma que genera aviso. |
| **Flujo normal:** | 1. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>2. El sistema publica el aviso en el portal.<br>3. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>4. El sistema envía el texto del aviso al proveedor de SMS.<br>5. El proveedor de SMS confirma el envío.<br>6. El sistema registra la fecha y el número de mensajes enviados. |
| **Flujo alternativo:** | 3.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>5.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal. |
| **Poscondiciones:** | El aviso queda publicado y enviado. |
| **Referencias:** | • Incluye: Enviar aviso por SMS (UC-071)<br>• Incluido por: Cancelar servicio de la línea (UC-069); Disparar alarma (UC-075)<br>• Requisitos de información: Aviso<br>• Fuentes: ENT; ACL 4.2, 8.1; glosario: «Aviso» |

#### UC-071 — Enviar aviso por SMS

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Enviar aviso por SMS (UC-071) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 14/12/2026 |
| **Descripción:** | Envía un aviso por SMS a los teléfonos asociados a las tarjetas de transporte a través del proveedor de SMS. Lo incluye Generar aviso y extiende Publicar aviso. |
| **Actores:** | Proveedor de SMS |
| **Precondiciones:** | Hay un aviso para enviar. |
| **Flujo normal:** | 1. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>2. El sistema envía el texto del aviso al proveedor de SMS.<br>3. El proveedor de SMS confirma el envío.<br>4. El sistema registra la fecha y el número de mensajes enviados. |
| **Flujo alternativo:** | 3.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal. |
| **Poscondiciones:** | El aviso queda enviado por SMS. |
| **Referencias:** | • Incluido por: Generar aviso (UC-070)<br>• Extiende a: Publicar aviso (UC-078)<br>• Requisitos de información: Aviso, Tarjeta<br>• Fuentes: ACL 8.1; S9; glosario: «Proveedor de SMS» |

#### UC-072 — Consultar incidencias

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar incidencias (UC-072) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite consultar las incidencias comunicadas por los conductores. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador |
| **Precondiciones:** | El actor ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El actor accede a las incidencias.<br>2. El sistema muestra las incidencias del día, de la más reciente a la más antigua.<br>3. El actor filtra por línea, tipo o fechas.<br>4. El actor selecciona una incidencia y el sistema muestra todos sus datos y si canceló el servicio. |
| **Flujo alternativo:** | 2.A. No hay incidencias: el sistema lo indica. |
| **Poscondiciones:** | Se muestran las incidencias, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Incidencia, Línea<br>• Fuentes: ENT; ACL 7; OBJ-04 |

#### UC-073 — Enviar posición del vehículo

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Enviar posición del vehículo (UC-073) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | El GPS de cada vehículo envía su posición. El sistema actualiza el mapa en tiempo real y las horas estimadas, y comprueba el estado del servicio. |
| **Actores:** | GPS |
| **Precondiciones:** | El vehículo está dado de alta y su GPS está activo. |
| **Flujo normal:** | 1. El GPS envía el identificador del vehículo, sus coordenadas y la hora.<br>2. El sistema actualiza la posición del vehículo en el mapa en tiempo real.<br>3. El sistema recalcula la hora estimada de llegada a las próximas paradas.<br>4. El sistema detecta que el vehículo ha pasado por una parada.<br>5. El sistema compara la hora real de paso con la hora planificada.<br>6. Si el desfase no supera los 4 minutos, el sistema registra la expedición como cumplida en esa parada.<br>7. El sistema evalúa las condiciones de las alarmas que se aplican a la línea. |
| **Flujo alternativo:** | 1.A. El identificador no corresponde a ningún vehículo: el sistema descarta los datos y lo registra.<br>1.B. No llegan datos de un vehículo durante un tiempo: el sistema lo marca como «sin señal».<br>6.A. El desfase supera los 4 minutos: el sistema registra un retraso y lo muestra en el mapa.<br>7.A. Se cumple la condición de una alarma.<br>7.A.1. El sistema registra la activación con la alarma, la línea, el vehículo y la hora.<br>7.A.1.A. La misma alarma ya está activa para esa expedición: el sistema no la repite y actualiza la hora.<br>7.A.2. El sistema la muestra en el panel de monitorización del gestor de líneas con aviso visual y acústico.<br>7.A.3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>7.A.4. El sistema publica el aviso en el portal.<br>7.A.5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>7.A.5.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>7.A.6. El sistema envía el texto del aviso al proveedor de SMS.<br>7.A.7. El proveedor de SMS confirma el envío.<br>7.A.7.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal.<br>7.A.8. El sistema registra la fecha y el número de mensajes enviados. |
| **Poscondiciones:** | La posición y las horas estimadas quedan actualizadas. |
| **Referencias:** | • Incluye: Comprobar estado del servicio (UC-074)<br>• Requisitos de información: Vehículo<br>• Fuentes: ENT; ACL 3.4, 3.5; glosario: «GPS», «Hora estimada de llegada» |

#### UC-074 — Comprobar estado del servicio

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comprobar estado del servicio (UC-074) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Compara la hora real de paso con la hora planificada y evalúa las alarmas definidas. De forma excepcional, si se cumple la condición de una alarma, se dispara (punto de extensión). Lo incluye Enviar posición del vehículo. |
| **Actores:** | GPS (a través de Enviar posición del vehículo (UC-073)) |
| **Precondiciones:** | Se ha recibido la posición de un vehículo. |
| **Flujo normal:** | 1. El sistema detecta que el vehículo ha pasado por una parada.<br>2. El sistema compara la hora real de paso con la hora planificada.<br>3. Si el desfase no supera los 4 minutos, el sistema registra la expedición como cumplida en esa parada.<br>4. El sistema evalúa las condiciones de las alarmas que se aplican a la línea. |
| **Flujo alternativo:** | 3.A. El desfase supera los 4 minutos: el sistema registra un retraso y lo muestra en el mapa.<br>4.A. Se cumple la condición de una alarma.<br>4.A.1. El sistema registra la activación con la alarma, la línea, el vehículo y la hora.<br>4.A.1.A. La misma alarma ya está activa para esa expedición: el sistema no la repite y actualiza la hora.<br>4.A.2. El sistema la muestra en el panel de monitorización del gestor de líneas con aviso visual y acústico.<br>4.A.3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>4.A.4. El sistema publica el aviso en el portal.<br>4.A.5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>4.A.5.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>4.A.6. El sistema envía el texto del aviso al proveedor de SMS.<br>4.A.7. El proveedor de SMS confirma el envío.<br>4.A.7.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal.<br>4.A.8. El sistema registra la fecha y el número de mensajes enviados. |
| **Poscondiciones:** | El estado del servicio queda registrado. |
| **Referencias:** | • Incluido por: Enviar posición del vehículo (UC-073)<br>• Extendido por: Disparar alarma (UC-075)<br>• Requisitos de información: Horario, Vehículo, Alarma<br>• Fuentes: ENT; ACL 4.2; PLI p. 12; glosario: «Retraso», «Estado del servicio» |

#### UC-075 — Disparar alarma

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Disparar alarma (UC-075) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Registra la activación de una alarma, la muestra al gestor de líneas y, si está configurada para ello, genera un aviso. Extiende Comprobar estado del servicio. |
| **Actores:** | GPS (a través de Comprobar estado del servicio (UC-074)) |
| **Precondiciones:** | Se ha cumplido la condición de una alarma. |
| **Flujo normal:** | 1. El sistema registra la activación con la alarma, la línea, el vehículo y la hora.<br>2. El sistema la muestra en el panel de monitorización del gestor de líneas con aviso visual y acústico.<br>3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>4. El sistema publica el aviso en el portal.<br>5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>6. El sistema envía el texto del aviso al proveedor de SMS.<br>7. El proveedor de SMS confirma el envío.<br>8. El sistema registra la fecha y el número de mensajes enviados. |
| **Flujo alternativo:** | 1.A. La misma alarma ya está activa para esa expedición: el sistema no la repite y actualiza la hora.<br>5.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal.<br>7.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal. |
| **Poscondiciones:** | La activación queda registrada y, en su caso, el aviso publicado. |
| **Referencias:** | • Incluye: Generar aviso (UC-070)<br>• Extiende a: Comprobar estado del servicio (UC-074)<br>• Requisitos de información: Alarma, Aviso<br>• Fuentes: ACL 2.2; PLI p. 12; glosario: «Alarma» |

#### UC-076 — Monitorizar cumplimiento del servicio

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Monitorizar cumplimiento del servicio (UC-076) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite ver en tiempo real y de forma histórica el grado de cumplimiento de lo planificado. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia; Superadministrador |
| **Precondiciones:** | El actor ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El actor accede al panel de monitorización.<br>2. El sistema muestra, por línea, las expediciones cumplidas, con retraso y canceladas del día, y las alarmas activas.<br>3. El actor filtra por línea o empresa operadora.<br>4. El sistema actualiza el panel cada vez que llegan datos. |
| **Flujo alternativo:** | 2.A. No hay datos de una línea: el sistema la marca como «sin datos».<br>3.A. El actor elige un periodo pasado: el sistema muestra el histórico de cumplimiento de ese periodo. |
| **Poscondiciones:** | Se muestra el cumplimiento, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Horario, Incidencia, Alarma, Línea<br>• Fuentes: PLI p. 12; ENT; ACL 4.2; OBJ-04 |

#### UC-077 — Consultar listado de avisos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de avisos (UC-077) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite consultar el listado de avisos y el detalle de cada aviso. Desde aquí, de forma excepcional, se puede publicar aviso, modificar aviso o retirar aviso (puntos de extensión). |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede a la gestión de avisos.<br>2. El sistema muestra el listado de avisos.<br>3. El superadministrador filtra o busca por el título.<br>4. El sistema muestra los avisos que coinciden.<br>5. El superadministrador selecciona un aviso.<br>6. El sistema muestra todos sus datos: título, texto, líneas y paradas afectadas, vigencia y si se envía por SMS. |
| **Flujo alternativo:** | 2.A. No hay avisos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de avisos (UC-077), el superadministrador pulsa «Publicar aviso».<br>2.2. El sistema muestra un formulario con: título, texto, líneas y paradas afectadas, vigencia y si se envía por SMS.<br>2.3. El superadministrador introduce los datos y confirma.<br>2.3.A. El superadministrador cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro aviso con el mismo título.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otro aviso con ese dato: el sistema lo indica.<br>2.5. El sistema guarda el aviso y lo publica en el portal al momento y muestra un mensaje de confirmación.<br>2.5.A. El superadministrador ha indicado que el aviso debe enviarse por SMS.<br>2.5.A.1. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>2.5.A.2. El sistema envía el texto del aviso al proveedor de SMS.<br>2.5.A.3. El proveedor de SMS confirma el envío.<br>2.5.A.3.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal.<br>2.5.A.4. El sistema registra la fecha y el número de mensajes enviados.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Modificar aviso».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El superadministrador cambia los datos y confirma.<br>6.a.3.A. El superadministrador cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Retirar aviso».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El superadministrador confirma.<br>6.b.3.A. El superadministrador cancela: no se modifica nada.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema retira del portal el aviso y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Publicar aviso (UC-078); Modificar aviso (UC-079); Retirar aviso (UC-080)<br>• Requisitos de información: Aviso, Línea<br>• Fuentes: ENT; ACL 2.3, 4.2, 8.1; glosario: «Aviso» |

#### UC-078 — Publicar aviso

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Publicar aviso (UC-078) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite dar de alta un aviso nuevo. Extiende Consultar listado de avisos. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de avisos (UC-077), el superadministrador pulsa «Publicar aviso».<br>2. El sistema muestra un formulario con: título, texto, líneas y paradas afectadas, vigencia y si se envía por SMS.<br>3. El superadministrador introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otro aviso con el mismo título.<br>5. El sistema guarda el aviso y lo publica en el portal al momento y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El superadministrador cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro aviso con ese dato: el sistema lo indica.<br>5.A. El superadministrador ha indicado que el aviso debe enviarse por SMS.<br>5.A.1. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>5.A.2. El sistema envía el texto del aviso al proveedor de SMS.<br>5.A.3. El proveedor de SMS confirma el envío.<br>5.A.3.A. El proveedor de SMS no responde: el sistema reintenta el envío y, si vuelve a fallar, lo registra; el aviso sigue publicado en el portal.<br>5.A.4. El sistema registra la fecha y el número de mensajes enviados. |
| **Poscondiciones:** | El aviso queda dado de alta. |
| **Referencias:** | • Extendido por: Enviar aviso por SMS (UC-071)<br>• Extiende a: Consultar listado de avisos (UC-077)<br>• Requisitos de información: Aviso, Línea<br>• Fuentes: ENT; ACL 2.3, 4.2, 8.1; glosario: «Aviso» |

#### UC-079 — Modificar aviso

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar aviso (UC-079) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 07/12/2026 |
| **Descripción:** | Permite cambiar los datos de un aviso. Extiende Consultar listado de avisos. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). El aviso existe. |
| **Flujo normal:** | 1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Modificar aviso».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El superadministrador cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El superadministrador cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de el aviso quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de avisos (UC-077)<br>• Requisitos de información: Aviso, Línea<br>• Fuentes: ENT; ACL 2.3, 4.2, 8.1; glosario: «Aviso» |

#### UC-080 — Retirar aviso

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Retirar aviso (UC-080) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite retirar un aviso. Extiende Consultar listado de avisos. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). El aviso existe. |
| **Flujo normal:** | 1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Retirar aviso».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El superadministrador confirma.<br>4. El sistema comprueba que se puede quitar.<br>5. El sistema retira del portal el aviso y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El superadministrador cancela: no se modifica nada. |
| **Poscondiciones:** | El aviso deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de avisos (UC-077)<br>• Requisitos de información: Aviso, Línea<br>• Fuentes: ENT; ACL 2.3, 4.2, 8.1; glosario: «Aviso» |

#### UC-081 — Consultar listado de tarjetas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar listado de tarjetas (UC-081) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite consultar el listado de tarjetas y el detalle de cada tarjeta. Desde aquí, de forma excepcional, se puede dar de alta tarjeta, modificar datos de la tarjeta o dar de baja tarjeta (puntos de extensión). |
| **Actores:** | Personal de punto de venta |
| **Precondiciones:** | El personal de punto de venta ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El personal de punto de venta accede a la gestión de tarjetas.<br>2. El sistema muestra el listado de tarjetas.<br>3. El personal de punto de venta filtra o busca por el número.<br>4. El sistema muestra las tarjetas que coinciden.<br>5. El personal de punto de venta selecciona una tarjeta.<br>6. El sistema muestra todos sus datos: número, titular, teléfono para avisos por SMS (con su consentimiento), tipo de perfil (normal, estudiante o senior) y saldo. |
| **Flujo alternativo:** | 2.A. No hay tarjetas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de tarjetas (UC-081), el personal de punto de venta pulsa «Dar de alta tarjeta».<br>2.2. El sistema muestra un formulario con: número, titular, teléfono para avisos por SMS (con su consentimiento), tipo de perfil (normal, estudiante o senior) y saldo.<br>2.2.A. El titular no da su consentimiento para el teléfono: el sistema da de alta la tarjeta sin teléfono y no le enviará avisos por SMS.<br>2.3. El personal de punto de venta introduce los datos y confirma.<br>2.3.A. El personal de punto de venta cancela: el sistema no guarda nada.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra tarjeta con el mismo número.<br>2.4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>2.4.B. Ya existe otra tarjeta con ese dato: el sistema lo indica.<br>2.5. El sistema guarda la tarjeta y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Modificar datos de la tarjeta».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El personal de punto de venta cambia los datos y confirma.<br>6.a.3.A. El personal de punto de venta cancela: el sistema no guarda los cambios.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Dar de baja tarjeta».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El personal de punto de venta confirma.<br>6.b.3.A. El personal de punto de venta cancela: no se modifica nada.<br>6.b.4. El sistema comprueba si la tarjeta tiene saldo.<br>6.b.4.A. La tarjeta tiene saldo: el sistema lo indica para que se gestione su devolución antes de la baja.<br>6.b.5. El sistema da de baja la tarjeta y muestra un mensaje de confirmación. |
| **Poscondiciones:** | Se muestran los datos, sin modificar nada. |
| **Referencias:** | • Extendido por: Dar de alta tarjeta (UC-082); Modificar datos de la tarjeta (UC-083); Dar de baja tarjeta (UC-084)<br>• Requisitos de información: Tarjeta<br>• Fuentes: ENT; ACL 8.1, 8.2; S9; glosario: «Tarjeta de transporte», «Tipo de perfil», «Punto de venta» |

#### UC-082 — Dar de alta tarjeta

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Dar de alta tarjeta (UC-082) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite dar de alta una tarjeta nueva. Extiende Consultar listado de tarjetas. |
| **Actores:** | Personal de punto de venta |
| **Precondiciones:** | El personal de punto de venta ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. Desde el listado de tarjetas (UC-081), el personal de punto de venta pulsa «Dar de alta tarjeta».<br>2. El sistema muestra un formulario con: número, titular, teléfono para avisos por SMS (con su consentimiento), tipo de perfil (normal, estudiante o senior) y saldo.<br>3. El personal de punto de venta introduce los datos y confirma.<br>4. El sistema comprueba que están los datos obligatorios y que no existe otra tarjeta con el mismo número.<br>5. El sistema guarda la tarjeta y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 2.A. El titular no da su consentimiento para el teléfono: el sistema da de alta la tarjeta sin teléfono y no le enviará avisos por SMS.<br>3.A. El personal de punto de venta cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra tarjeta con ese dato: el sistema lo indica. |
| **Poscondiciones:** | La tarjeta queda dada de alta. |
| **Referencias:** | • Extiende a: Consultar listado de tarjetas (UC-081)<br>• Requisitos de información: Tarjeta<br>• Fuentes: ENT; ACL 8.1, 8.2; S9; glosario: «Tarjeta de transporte», «Tipo de perfil», «Punto de venta» |

#### UC-083 — Modificar datos de la tarjeta

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar datos de la tarjeta (UC-083) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite cambiar los datos de una tarjeta. Extiende Consultar listado de tarjetas. |
| **Actores:** | Personal de punto de venta |
| **Precondiciones:** | El personal de punto de venta ha iniciado sesión (UC-023). La tarjeta existe. |
| **Flujo normal:** | 1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Modificar datos de la tarjeta».<br>2. El sistema muestra el formulario con los datos actuales.<br>3. El personal de punto de venta cambia los datos y confirma.<br>4. El sistema comprueba que los datos son correctos.<br>5. El sistema guarda los cambios y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El personal de punto de venta cancela: el sistema no guarda los cambios.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
| **Poscondiciones:** | Los datos de la tarjeta quedan actualizados. |
| **Referencias:** | • Extiende a: Consultar listado de tarjetas (UC-081)<br>• Requisitos de información: Tarjeta<br>• Fuentes: ENT; ACL 8.1, 8.2; S9; glosario: «Tarjeta de transporte», «Tipo de perfil», «Punto de venta» |

#### UC-084 — Dar de baja tarjeta

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Dar de baja tarjeta (UC-084) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite dar de baja una tarjeta. Extiende Consultar listado de tarjetas. |
| **Actores:** | Personal de punto de venta |
| **Precondiciones:** | El personal de punto de venta ha iniciado sesión (UC-023). La tarjeta existe. |
| **Flujo normal:** | 1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Dar de baja tarjeta».<br>2. El sistema pide confirmación e indica las consecuencias.<br>3. El personal de punto de venta confirma.<br>4. El sistema comprueba si la tarjeta tiene saldo.<br>5. El sistema da de baja la tarjeta y muestra un mensaje de confirmación. |
| **Flujo alternativo:** | 3.A. El personal de punto de venta cancela: no se modifica nada.<br>4.A. La tarjeta tiene saldo: el sistema lo indica para que se gestione su devolución antes de la baja. |
| **Poscondiciones:** | La tarjeta deja de estar disponible. |
| **Referencias:** | • Extiende a: Consultar listado de tarjetas (UC-081)<br>• Requisitos de información: Tarjeta<br>• Fuentes: ENT; ACL 8.1, 8.2; S9; glosario: «Tarjeta de transporte», «Tipo de perfil», «Punto de venta» |

#### UC-085 — Comunicar billetes vendidos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comunicar billetes vendidos (UC-085) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite al conductor comunicar al final de la jornada los billetes vendidos de forma física en su línea. |
| **Actores:** | Conductor |
| **Precondiciones:** | El conductor ha iniciado sesión (UC-023) y ha terminado la jornada. |
| **Flujo normal:** | 1. El conductor accede a «Billetes vendidos».<br>2. El sistema muestra la línea y la fecha de su servicio.<br>3. El conductor introduce el número de billetes vendidos de cada tipo de perfil y confirma.<br>4. El sistema registra las ventas físicas en el histórico de ventas. |
| **Flujo alternativo:** | 3.A. Algún número no es válido: el sistema lo indica.<br>4.A. Ya hay ventas comunicadas para esa línea y fecha: el sistema pide confirmación para sustituirlas. |
| **Poscondiciones:** | Las ventas físicas del día quedan registradas. |
| **Referencias:** | • Requisitos de información: Venta/Ticket, Línea<br>• Fuentes: ENT; ACL 4.4, 9.1; glosario: «Billete», «Venta» |

#### UC-086 — Calcular ventas diarias por línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Calcular ventas diarias por línea (UC-086) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 10/12/2026 |
| **Descripción:** | Suma al cierre del día los billetes vendidos de forma física y telemática de cada línea y los compara con sus umbrales. Lo incluye Decidir ajuste de frecuencia. |
| **Actores:** | Controlador (a través de Decidir ajuste de frecuencia (UC-087)) |
| **Precondiciones:** | Ha terminado el día de servicio. |
| **Flujo normal:** | 1. El sistema suma, para cada línea, las ventas telemáticas y las físicas comunicadas por los conductores.<br>2. El sistema compara el total con los umbrales x e y de la línea.<br>3. El sistema clasifica la línea: por debajo de x, entre x e y, o por encima de y.<br>4. El sistema guarda el resumen diario. |
| **Flujo alternativo:** | 1.A. Falta la comunicación de algún conductor: el sistema calcula con los datos disponibles y marca el total como incompleto. |
| **Poscondiciones:** | El resumen diario de ventas queda calculado. |
| **Referencias:** | • Incluido por: Decidir ajuste de frecuencia (UC-087)<br>• Requisitos de información: Venta/Ticket, Línea<br>• Fuentes: ENT; ACL 4.4; NOT; S1; OBJ-05 |

#### UC-087 — Decidir ajuste de frecuencia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Decidir ajuste de frecuencia (UC-087) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite al controlador revisar el resumen diario de ventas y decidir el ajuste de frecuencia de cada línea. Incluye Calcular ventas diarias por línea. |
| **Actores:** | Controlador |
| **Precondiciones:** | El controlador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El controlador accede al resumen diario de ventas.<br>2. El sistema suma, para cada línea, las ventas telemáticas y las físicas comunicadas por los conductores.<br>3. El sistema compara el total con los umbrales x e y de la línea.<br>4. El sistema clasifica la línea: por debajo de x, entre x e y, o por encima de y.<br>5. El sistema guarda el resumen diario.<br>6. El sistema muestra, por línea, el total vendido, los umbrales x e y y su clasificación.<br>7. El controlador decide, para cada línea, reducir, mantener o ampliar el servicio y el número de autobuses diarios.<br>8. El sistema registra las decisiones y avisa al gestor de líneas. |
| **Flujo alternativo:** | 2.A. Falta la comunicación de algún conductor: el sistema calcula con los datos disponibles y marca el total como incompleto.<br>6.A. El total de una línea está incompleto: el sistema lo marca para que el controlador lo tenga en cuenta.<br>7.A. El controlador no sigue lo que indican los umbrales: el sistema le pide el motivo y lo guarda. |
| **Poscondiciones:** | Las decisiones de ajuste quedan registradas y comunicadas. |
| **Referencias:** | • Incluye: Calcular ventas diarias por línea (UC-086)<br>• Requisitos de información: Venta/Ticket, Línea<br>• Fuentes: ENT; ACL 4.4; NOT; S7; OBJ-05; glosario: «Controlador», «Frecuencia» |

#### UC-088 — Aplicar ajuste de frecuencia

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Aplicar ajuste de frecuencia (UC-088) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite al gestor de líneas aplicar en los horarios el ajuste de frecuencia que ha decidido el controlador. De forma excepcional, puede ampliar el horario de la línea (punto de extensión). |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | Hay decisiones de ajuste pendientes de aplicar. |
| **Flujo normal:** | 1. El gestor de líneas accede a los ajustes pendientes.<br>2. El sistema muestra cada decisión del controlador.<br>3. El gestor de líneas selecciona una y cambia el número de autobuses diarios de la línea añadiendo o quitando expediciones.<br>4. El sistema comprueba que el horario sigue siendo coherente.<br>5. El sistema guarda el horario, lo publica y marca el ajuste como aplicado. |
| **Flujo alternativo:** | 3.1. El gestor de líneas indica la nueva hora de inicio o de fin del servicio.<br>3.2. El sistema propone las expediciones nuevas con la misma frecuencia.<br>3.3. El gestor de líneas las revisa y confirma.<br>3.3.A. El gestor de líneas cambia alguna hora propuesta: el sistema comprueba que sigue siendo coherente.<br>3.4. El sistema añade las expediciones al horario.<br>4.A. El horario no es coherente: el sistema lo indica y no guarda. |
| **Poscondiciones:** | Las frecuencias de la línea quedan ajustadas. |
| **Referencias:** | • Extendido por: Ampliar horario de la línea (UC-089)<br>• Requisitos de información: Horario, Línea<br>• Fuentes: ACL 4.4; NOT; S7; C6 |

#### UC-089 — Ampliar horario de la línea

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Ampliar horario de la línea (UC-089) |
| **Autor:** | Javier Zúñiga Carmona |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite añadir expediciones antes de la primera o después de la última del horario cuando las ventas superan el umbral y. Extiende Aplicar ajuste de frecuencia. |
| **Actores:** | Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | Se está aplicando un ajuste para ampliar el servicio. |
| **Flujo normal:** | 1. El gestor de líneas indica la nueva hora de inicio o de fin del servicio.<br>2. El sistema propone las expediciones nuevas con la misma frecuencia.<br>3. El gestor de líneas las revisa y confirma.<br>4. El sistema añade las expediciones al horario. |
| **Flujo alternativo:** | 3.A. El gestor de líneas cambia alguna hora propuesta: el sistema comprueba que sigue siendo coherente. |
| **Poscondiciones:** | El horario de la línea queda ampliado. |
| **Referencias:** | • Extiende a: Aplicar ajuste de frecuencia (UC-088)<br>• Requisitos de información: Horario<br>• Fuentes: NOT; C6; glosario: «Frecuencia» |

#### UC-090 — Consultar histórico de ventas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar histórico de ventas (UC-090) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite consultar todas las ventas, físicas y telemáticas, que se conservan por motivos fiscales. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede al histórico de ventas.<br>2. El superadministrador elige un periodo y, si quiere, una línea, un canal (físico o telemático) o un tipo de perfil.<br>3. El sistema muestra las ventas y sus totales. |
| **Flujo alternativo:** | 3.A. No hay ventas en ese periodo: el sistema lo indica. |
| **Poscondiciones:** | Se muestran las ventas, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Venta/Ticket, Tarjeta<br>• Fuentes: ENT; ACL 9.1; glosario: «Histórico de ventas». Supuesto del grupo: se asigna al superadministrador. |

#### UC-091 — Registrar revisión diaria

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Registrar revisión diaria (UC-091) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 10/12/2026 |
| **Descripción:** | Permite al técnico de cocheras registrar la inspección ocular de neumáticos y combustible de un vehículo al llegar a la cochera. De forma excepcional, se avisa al proveedor de combustible o se solicita el cambio de un neumático (puntos de extensión). |
| **Actores:** | Técnico de cocheras |
| **Precondiciones:** | El técnico de cocheras ha iniciado sesión (UC-023) y el vehículo ha llegado a la cochera. |
| **Flujo normal:** | 1. El técnico de cocheras selecciona el vehículo.<br>2. El sistema muestra el formulario de revisión.<br>3. El técnico de cocheras indica el nivel de combustible y el estado de cada neumático (bien o mal) y confirma.<br>4. El sistema compara el combustible con el nivel mínimo configurado.<br>5. El sistema guarda la revisión y marca el vehículo como apto para el servicio. |
| **Flujo alternativo:** | 4.A. Ocurren las dos cosas: se ejecutan los dos casos de uso y el vehículo queda no apto hasta que se resuelvan.<br>4.a.1. El sistema genera el aviso con el vehículo, la cochera y el nivel de combustible.<br>4.a.2. El sistema envía el aviso a Repsol.<br>4.a.3. Repsol acusa recibo.<br>4.a.3.A. Repsol no acusa recibo en el plazo establecido: el sistema reenvía el aviso y avisa al técnico de cocheras.<br>4.a.4. El sistema registra la hora del aviso y la muestra al técnico de cocheras.<br>4.b.1. El sistema genera la solicitud con el vehículo, la cochera y las características del neumático.<br>4.b.2. El sistema pide el neumático a Michelin.<br>4.b.2.A. Michelin no tiene el neumático: el sistema lo registra y avisa al técnico de cocheras; el vehículo sigue no apto.<br>4.b.3. El sistema avisa al mecánico para que acuda a la cochera.<br>4.b.4. El sistema registra la solicitud como pendiente de la llegada del neumático y del mecánico. |
| **Poscondiciones:** | La revisión queda registrada y el vehículo, apto o pendiente. |
| **Referencias:** | • Extendido por: Avisar al proveedor de combustible (UC-092); Solicitar cambio de neumático (UC-095)<br>• Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.1–10.3; NOT, punto 2.º; S10; OBJ-06 |

#### UC-092 — Avisar al proveedor de combustible

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Avisar al proveedor de combustible (UC-092) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 10/12/2026 |
| **Descripción:** | El sistema avisa automáticamente a Repsol para que recargue un vehículo. Extiende Registrar revisión diaria. |
| **Actores:** | Técnico de cocheras, Proveedor de combustible (Repsol) |
| **Precondiciones:** | En la revisión, el combustible está por debajo del nivel mínimo. |
| **Flujo normal:** | 1. El sistema genera el aviso con el vehículo, la cochera y el nivel de combustible.<br>2. El sistema envía el aviso a Repsol.<br>3. Repsol acusa recibo.<br>4. El sistema registra la hora del aviso y la muestra al técnico de cocheras. |
| **Flujo alternativo:** | 3.A. Repsol no acusa recibo en el plazo establecido: el sistema reenvía el aviso y avisa al técnico de cocheras. |
| **Poscondiciones:** | La recarga queda solicitada. |
| **Referencias:** | • Extiende a: Registrar revisión diaria (UC-091)<br>• Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.2; S10, S11 |

#### UC-093 — Confirmar recarga de combustible

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Confirmar recarga de combustible (UC-093) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite a Repsol comunicar que su camión de combustible ha recargado el vehículo. |
| **Actores:** | Proveedor de combustible (Repsol) |
| **Precondiciones:** | Hay un aviso de recarga pendiente. |
| **Flujo normal:** | 1. Repsol comunica que ha terminado la recarga del vehículo.<br>2. El sistema registra la hora de la recarga.<br>3. El sistema avisa al técnico de cocheras para que la compruebe. |
| **Flujo alternativo:** | 1.A. Repsol comunica que no ha podido recargar: el sistema lo registra y avisa al técnico de cocheras. |
| **Poscondiciones:** | La recarga queda registrada y pendiente de comprobar. |
| **Referencias:** | • Requisitos de información: Revisión de vehículo<br>• Fuentes: ENT; ACL 10.2; S10; glosario: «Camión de combustible» |

#### UC-094 — Comprobar recarga de combustible

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Comprobar recarga de combustible (UC-094) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | Permite al técnico de cocheras volver a evaluar el combustible de un vehículo tras la recarga. |
| **Actores:** | Técnico de cocheras |
| **Precondiciones:** | Repsol ha confirmado la recarga. |
| **Flujo normal:** | 1. El técnico de cocheras selecciona el vehículo recargado.<br>2. El técnico de cocheras indica el nuevo nivel de combustible.<br>3. El sistema comprueba que supera el nivel mínimo.<br>4. El sistema cierra el aviso y marca el vehículo como apto, si no tiene otra cosa pendiente. |
| **Flujo alternativo:** | 3.A. El nivel sigue por debajo del mínimo: el sistema vuelve a avisar a Repsol (UC-092). |
| **Poscondiciones:** | La recarga queda comprobada. |
| **Referencias:** | • Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.2; glosario: «Técnico de cocheras» |

#### UC-095 — Solicitar cambio de neumático

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Solicitar cambio de neumático (UC-095) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 11/12/2026 |
| **Descripción:** | El sistema pide a Michelin un neumático nuevo y avisa al mecánico para que acuda a la cochera. Extiende Registrar revisión diaria. |
| **Actores:** | Técnico de cocheras, Proveedor de neumáticos (Michelin), Mecánico |
| **Precondiciones:** | En la revisión, algún neumático está en mal estado. |
| **Flujo normal:** | 1. El sistema genera la solicitud con el vehículo, la cochera y las características del neumático.<br>2. El sistema pide el neumático a Michelin.<br>3. El sistema avisa al mecánico para que acuda a la cochera.<br>4. El sistema registra la solicitud como pendiente de la llegada del neumático y del mecánico. |
| **Flujo alternativo:** | 2.A. Michelin no tiene el neumático: el sistema lo registra y avisa al técnico de cocheras; el vehículo sigue no apto. |
| **Poscondiciones:** | El cambio queda solicitado. |
| **Referencias:** | • Extiende a: Registrar revisión diaria (UC-091)<br>• Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.3; S10 |

#### UC-096 — Confirmar entrega del neumático

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Confirmar entrega del neumático (UC-096) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 14/12/2026 |
| **Descripción:** | Permite a Michelin comunicar que ha entregado el neumático en la cochera. |
| **Actores:** | Proveedor de neumáticos (Michelin) |
| **Precondiciones:** | Hay una solicitud de neumático pendiente. |
| **Flujo normal:** | 1. Michelin comunica la entrega del neumático.<br>2. El sistema registra la hora de la entrega.<br>3. El sistema avisa al mecánico de que ya puede hacer el cambio. |
| **Flujo alternativo:** | 3.A. El mecánico todavía no ha llegado: el sistema deja el aviso pendiente hasta que inicie sesión en la cochera. |
| **Poscondiciones:** | La entrega queda registrada. |
| **Referencias:** | • Requisitos de información: Revisión de vehículo<br>• Fuentes: ENT; ACL 10.3 |

#### UC-097 — Registrar cambio de neumático

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Registrar cambio de neumático (UC-097) |
| **Autor:** | Marcos Sánchez García |
| **Fecha:** | 13/12/2026 |
| **Descripción:** | Permite al mecánico registrar que ha cambiado el neumático cuando él y el neumático nuevo están en la cochera. |
| **Actores:** | Mecánico |
| **Precondiciones:** | El mecánico ha iniciado sesión (UC-023) en la cochera y Michelin ha entregado el neumático. |
| **Flujo normal:** | 1. El mecánico selecciona la solicitud pendiente.<br>2. El mecánico cambia la rueda e indica que el cambio está hecho.<br>3. El sistema cierra la solicitud.<br>4. El sistema marca el vehículo como apto, si no tiene otra cosa pendiente. |
| **Flujo alternativo:** | 2.A. El neumático no corresponde al vehículo: el mecánico lo indica y el sistema vuelve a pedirlo a Michelin. |
| **Poscondiciones:** | El cambio queda registrado. |
| **Referencias:** | • Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.3; glosario: «Mecánico» |

#### UC-098 — Consultar revisiones de vehículos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar revisiones de vehículos (UC-098) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite consultar las revisiones diarias, sus avisos y qué vehículos no están aptos. De forma excepcional, el técnico de cocheras puede modificar una revisión (punto de extensión). |
| **Actores:** | Técnico de cocheras; Gestor de líneas (Rol B); Rol C, por herencia |
| **Precondiciones:** | El actor ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El actor accede a las revisiones.<br>2. El sistema muestra las revisiones del día y los vehículos no aptos.<br>3. El actor filtra por vehículo, cochera o fechas.<br>4. El actor selecciona una revisión y el sistema muestra su resultado y el estado de sus avisos. |
| **Flujo alternativo:** | 2.A. No hay revisiones: el sistema lo indica.<br>4.1. Desde el detalle de la revisión (UC-098), el técnico de cocheras pulsa «Modificar».<br>4.2. El sistema muestra los datos actuales.<br>4.3. El técnico de cocheras los corrige y confirma.<br>4.3.A. El técnico de cocheras cancela: no se modifica nada.<br>4.4. El sistema guarda los cambios y vuelve a comparar el combustible y los neumáticos.<br>4.4.A. Tras la corrección aparece un problema nuevo: el sistema lanza el aviso correspondiente. |
| **Poscondiciones:** | Se muestran las revisiones, sin modificar ningún dato. |
| **Referencias:** | • Extendido por: Modificar revisión (UC-099)<br>• Requisitos de información: Revisión de vehículo, Vehículo<br>• Fuentes: ENT; ACL 10.1; OBJ-06 |

#### UC-099 — Modificar revisión

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Modificar revisión (UC-099) |
| **Autor:** | Fernando Sastre Guil |
| **Fecha:** | 12/12/2026 |
| **Descripción:** | Permite al técnico de cocheras corregir los datos de una revisión registrada por error. Extiende Consultar revisiones de vehículos. |
| **Actores:** | Técnico de cocheras |
| **Precondiciones:** | La revisión existe y es del día. |
| **Flujo normal:** | 1. Desde el detalle de la revisión (UC-098), el técnico de cocheras pulsa «Modificar».<br>2. El sistema muestra los datos actuales.<br>3. El técnico de cocheras los corrige y confirma.<br>4. El sistema guarda los cambios y vuelve a comparar el combustible y los neumáticos. |
| **Flujo alternativo:** | 3.A. El técnico de cocheras cancela: no se modifica nada.<br>4.A. Tras la corrección aparece un problema nuevo: el sistema lanza el aviso correspondiente. |
| **Poscondiciones:** | La revisión queda corregida. |
| **Referencias:** | • Extiende a: Consultar revisiones de vehículos (UC-098)<br>• Requisitos de información: Revisión de vehículo<br>• Fuentes: ENT; ACL 10.1 |

#### UC-100 — Configurar nivel mínimo de combustible

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Configurar nivel mínimo de combustible (UC-100) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 08/12/2026 |
| **Descripción:** | Permite fijar el porcentaje del depósito por debajo del cual se avisa al proveedor de combustible. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede a la configuración de cocheras.<br>2. El sistema muestra el nivel mínimo actual.<br>3. El superadministrador introduce el nuevo porcentaje y confirma.<br>4. El sistema guarda el valor, que se aplica desde la siguiente revisión. |
| **Flujo alternativo:** | 3.A. El valor no está entre 0 y 100: el sistema lo indica. |
| **Poscondiciones:** | El nivel mínimo queda actualizado. |
| **Referencias:** | • Requisitos de información: Revisión de vehículo<br>• Fuentes: ENT; ACL 10.2; S11. Supuesto del grupo: se asigna al superadministrador. |

#### UC-101 — Consultar orígenes y destinos más consultados

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar orígenes y destinos más consultados (UC-101) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite al superadministrador ver los orígenes y los destinos más consultados en el planificador de rutas en un periodo. Solo el superadministrador tiene acceso al módulo de estadísticas. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede al módulo de estadísticas.<br>2. El superadministrador elige el periodo.<br>3. El sistema muestra los orígenes y los destinos más consultados en el planificador de rutas, ordenados de más a menos consultas, en una tabla y un gráfico. |
| **Flujo alternativo:** | 2.A. El superadministrador no elige periodo: el sistema usa el último mes.<br>3.A. No hay datos en el periodo: el sistema lo indica. |
| **Poscondiciones:** | Se muestran las estadísticas, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Consulta origen-destino<br>• Fuentes: ENT; PLI p. 21; S8; OBJ-07; glosario: «Estadísticas (módulo de)» |

#### UC-102 — Consultar líneas y paradas más consultadas

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar líneas y paradas más consultadas (UC-102) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite al superadministrador ver las líneas y las paradas más consultadas en un periodo. Solo el superadministrador tiene acceso al módulo de estadísticas. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede al módulo de estadísticas.<br>2. El superadministrador elige el periodo.<br>3. El sistema muestra las líneas y las paradas más consultadas, ordenados de más a menos consultas, en una tabla y un gráfico. |
| **Flujo alternativo:** | 2.A. El superadministrador no elige periodo: el sistema usa el último mes.<br>3.A. No hay datos en el periodo: el sistema lo indica. |
| **Poscondiciones:** | Se muestran las estadísticas, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Línea, Parada, Noticia<br>• Fuentes: ENT; PLI p. 21; S8; OBJ-07; glosario: «Estadísticas (módulo de)» |

#### UC-103 — Consultar contenidos más vistos

| **Campo** | **Contenido** |
|---|---|
| **Nombre:** | Consultar contenidos más vistos (UC-103) |
| **Autor:** | Emilio Murillo Cortés |
| **Fecha:** | 09/12/2026 |
| **Descripción:** | Permite al superadministrador ver los contenidos más vistos del portal y el número total de consultas en un periodo. Solo el superadministrador tiene acceso al módulo de estadísticas. |
| **Actores:** | Superadministrador |
| **Precondiciones:** | El superadministrador ha iniciado sesión (UC-023). |
| **Flujo normal:** | 1. El superadministrador accede al módulo de estadísticas.<br>2. El superadministrador elige el periodo.<br>3. El sistema muestra los contenidos más vistos del portal y el número total de consultas, ordenados de más a menos consultas, en una tabla y un gráfico. |
| **Flujo alternativo:** | 2.A. El superadministrador no elige periodo: el sistema usa el último mes.<br>3.A. No hay datos en el periodo: el sistema lo indica. |
| **Poscondiciones:** | Se muestran las estadísticas, sin modificar ningún dato. |
| **Referencias:** | • Requisitos de información: Línea, Parada, Noticia<br>• Fuentes: ENT; PLI p. 21; S8; OBJ-07; glosario: «Estadísticas (módulo de)» |

### 4.3. Diagramas de clases asociados a los requisitos de información

Hay una tabla de requisitos de información por cada entidad del diagrama Entidad-Relación. Las fuentes se citan como *Pliego, pág. N* y *Entrevista, apdo. N*, y los casos de uso con su código (UC-001 a UC-103).

<img width="2375" height="2420" alt="image" src="https://github.com/user-attachments/assets/068acac9-dbde-4db7-96d6-26a4d23f3665" />

#### Índice de requisitos de información

| Código | Entidad | Grupo |
|---|---|---|
| [INF-001](#inf-001--usuario) | USUARIO | Usuarios y roles |
| [INF-002](#inf-002--rol) | ROL | Usuarios y roles |
| [INF-003](#inf-003--usuario_rol) | USUARIO_ROL | Usuarios y roles |
| [INF-004](#inf-004--operador) | OPERADOR | Red de transporte |
| [INF-005](#inf-005--linea) | LINEA | Red de transporte |
| [INF-006](#inf-006--parada) | PARADA | Red de transporte |
| [INF-007](#inf-007--itinerario_parada) | ITINERARIO_PARADA | Red de transporte |
| [INF-008](#inf-008--horario) | HORARIO | Red de transporte |
| [INF-009](#inf-009--paso_planificado) | PASO_PLANIFICADO | Red de transporte |
| [INF-010](#inf-010--tipo_tarjeta) | TIPO_TARJETA | Tarjetas, tarifas y ventas |
| [INF-011](#inf-011--tarifa) | TARIFA | Tarjetas, tarifas y ventas |
| [INF-012](#inf-012--tarjeta) | TARJETA | Tarjetas, tarifas y ventas |
| [INF-013](#inf-013--venta) | VENTA | Tarjetas, tarifas y ventas |
| [INF-014](#inf-014--ajuste_frecuencia) | AJUSTE_FRECUENCIA | Tarjetas, tarifas y ventas |
| [INF-015](#inf-015--cochera) | COCHERA | Explotación (SMET) |
| [INF-016](#inf-016--vehiculo) | VEHICULO | Explotación (SMET) |
| [INF-017](#inf-017--registro_paso) | REGISTRO_PASO | Explotación (SMET) |
| [INF-018](#inf-018--aviso) | AVISO | Explotación (SMET) |
| [INF-019](#inf-019--aviso_linea) | AVISO_LINEA | Explotación (SMET) |
| [INF-020](#inf-020--incidencia) | INCIDENCIA | Explotación (SMET) |
| [INF-021](#inf-021--revision_vehiculo) | REVISION_VEHICULO | Mantenimiento en cocheras |
| [INF-022](#inf-022--proveedor_externo) | PROVEEDOR_EXTERNO | Mantenimiento en cocheras |
| [INF-023](#inf-023--solicitud_proveedor) | SOLICITUD_PROVEEDOR | Mantenimiento en cocheras |
| [INF-024](#inf-024--noticia) | NOTICIA | Contenidos |
| [INF-025](#inf-025--foro) | FORO | Contenidos |
| [INF-026](#inf-026--tema_foro) | TEMA_FORO | Contenidos |
| [INF-027](#inf-027--comentario) | COMENTARIO | Contenidos |
| [INF-028](#inf-028--consulta_origen_destino) | CONSULTA_ORIGEN_DESTINO | Contenidos |
| [INF-029](#inf-029--lugar_interes) | LUGAR_INTERES | Contenidos |
| [INF-030](#inf-030--visita_contenido) | VISITA_CONTENIDO | Contenidos |
| [INF-031](#inf-031--alarma) | ALARMA | Explotación (SMET) |
| [INF-032](#inf-032--alarma_linea) | ALARMA_LINEA | Explotación (SMET) |
| [INF-033](#inf-033--activacion_alarma) | ACTIVACION_ALARMA | Explotación (SMET) |
| [INF-034](#inf-034--envio_sms) | ENVIO_SMS | Explotación (SMET) |
| [INF-035](#inf-035--bono) | BONO | Tarjetas, tarifas y ventas |
| [INF-036](#inf-036--bono_tipo_tarjeta) | BONO_TIPO_TARJETA | Tarjetas, tarifas y ventas |
| [INF-037](#inf-037--configuracion) | CONFIGURACION | Configuración |

#### Usuarios y roles

###### INF-001 — USUARIO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-001 |
| **Nombre** | USUARIO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2 y 5. Pliego, pág. 17 (autenticación de usuarios y protección de datos). |
| **Referencias** | UC-023 Iniciar sesión.<br>UC-024 Cerrar sesión.<br>UC-026 Publicar noticia.<br>UC-030 Crear tema del foro.<br>UC-065 Crear alarma.<br>UC-068 Comunicar incidencia.<br>UC-078 Publicar aviso.<br>UC-085 Comunicar billetes vendidos.<br>UC-087 Decidir ajuste de frecuencia.<br>UC-091 Registrar revisión diaria.<br>UC-100 Configurar nivel mínimo de combustible.<br>INF-002 ROL.<br>INF-003 USUARIO_ROL.<br>INF-031 ALARMA.<br>INF-037 CONFIGURACION. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a los usuarios que acceden a la parte privada del sistema: personal de administración, conductores, técnicos de cocheras y controladores. |
| **Datos específicos** | - Identificador del usuario<br>- Nombre<br>- Apellidos<br>- DNI<br>- Teléfono<br>- Correo electrónico<br>- Contraseña (almacenada de forma cifrada)<br>- Fecha de alta<br>- Si el usuario está activo |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | El visitante del portal no es un usuario: no se registra ni tiene perfil, por lo que no se almacena. Un usuario puede tener uno o varios roles (INF-003). Es el autor de noticias, temas del foro y avisos, el conductor que comunica incidencias y recopila ventas, el técnico que hace las revisiones y el controlador que decide los ajustes de frecuencia. |

###### INF-002 — ROL

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-002 |
| **Nombre** | ROL |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 2. |
| **Referencias** | UC-023 Iniciar sesión.<br>UC-024 Cerrar sesión.<br>INF-001 USUARIO.<br>INF-003 USUARIO_ROL. |
| **Descripción** | El sistema deberá almacenar los diferentes roles que pueden asignarse a los usuarios para definir sus permisos. |
| **Datos específicos** | - Identificador del rol<br>- Nombre<br>- Descripción |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Los roles del sistema son SUPERADMINISTRADOR, GESTOR_CONTENIDOS (Rol A), GESTOR_LINEAS (Rol B), CONDUCTOR, TECNICO_COCHERAS y CONTROLADOR. El Rol C no es un rol propio: es un usuario que tiene a la vez los roles A y B. |

###### INF-003 — USUARIO_ROL

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-003 |
| **Nombre** | USUARIO_ROL |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 2. |
| **Referencias** | UC-023 Iniciar sesión.<br>UC-024 Cerrar sesión.<br>INF-001 USUARIO.<br>INF-002 ROL. |
| **Descripción** | El sistema deberá almacenar la relación entre los usuarios y los roles que tienen asignados. |
| **Datos específicos** | - Identificador del usuario<br>- Identificador del rol |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Un usuario puede tener varios roles y un mismo rol puede estar asignado a varios usuarios. La clave primaria es la pareja usuario-rol. |

#### Red de transporte

###### INF-004 — OPERADOR

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-004 |
| **Nombre** | OPERADOR |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 8 y 9 (tabla de empresas y empresa gestora de cada línea), pág. 18. |
| **Referencias** | UC-005 Consultar información de la línea.<br>UC-038 Consultar listado de líneas.<br>UC-039 Crear línea.<br>UC-040 Modificar línea.<br>UC-061 Crear vehículo.<br>UC-062 Modificar vehículo.<br>INF-005 LINEA.<br>INF-016 VEHICULO. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las empresas operadoras que prestan el servicio de transporte regular de viajeros. |
| **Datos específicos** | - Identificador del operador<br>- Nombre<br>- CIF<br>- Teléfono<br>- Correo electrónico |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Cada línea tiene una empresa gestora y cada vehículo pertenece a un operador. El SMET permite consultar la explotación por operador o en conjunto. |

###### INF-005 — LINEA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-005 |
| **Nombre** | LINEA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 7, 8 y 9. Entrevista, apdos. 3.2, 3.3 y 3.4. |
| **Referencias** | UC-001 Consultar mapa en tiempo real.<br>UC-002 Filtrar mapa por línea.<br>UC-004 Consultar información de la parada.<br>UC-005 Consultar información de la línea.<br>UC-007 Consultar avisos.<br>UC-008 Consultar información turística y lugares de interés.<br>UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-038 Consultar listado de líneas.<br>UC-039 Crear línea.<br>UC-040 Modificar línea.<br>UC-041 Eliminar línea.<br>UC-042 Verificar itinerario de línea.<br>UC-043 Configurar umbrales de ventas.<br>UC-048 Consultar listado de horarios.<br>UC-049 Crear horario.<br>UC-050 Modificar horario.<br>UC-051 Eliminar horario.<br>UC-052 Consultar listado de tarifas.<br>UC-053 Crear tarifa.<br>UC-054 Modificar tarifa.<br>UC-055 Eliminar tarifa.<br>UC-064 Consultar listado de alarmas.<br>UC-065 Crear alarma.<br>UC-066 Modificar alarma.<br>UC-067 Eliminar alarma.<br>UC-068 Comunicar incidencia.<br>UC-069 Cancelar servicio de la línea.<br>UC-072 Consultar incidencias.<br>UC-076 Monitorizar cumplimiento del servicio.<br>UC-077 Consultar listado de avisos.<br>UC-078 Publicar aviso.<br>UC-079 Modificar aviso.<br>UC-080 Retirar aviso.<br>UC-085 Comunicar billetes vendidos.<br>UC-086 Calcular ventas diarias por línea.<br>UC-087 Decidir ajuste de frecuencia.<br>UC-088 Aplicar ajuste de frecuencia.<br>UC-102 Consultar líneas y paradas más consultadas.<br>UC-103 Consultar contenidos más vistos.<br>INF-004 OPERADOR.<br>INF-007 ITINERARIO_PARADA.<br>INF-008 HORARIO.<br>INF-011 TARIFA.<br>INF-030 VISITA_CONTENIDO.<br>INF-032 ALARMA_LINEA.<br>INF-033 ACTIVACION_ALARMA. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las líneas de transporte, tanto ordinarias como no ordinarias. |
| **Datos específicos** | - Identificador de la línea<br>- Operador que la explota<br>- Código<br>- Nombre<br>- Descripción<br>- Tipo<br>- Modo de transporte<br>- Estado<br>- Umbral x de ventas diarias<br>- Umbral y de ventas diarias |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Los tipos posibles son ORDINARIA y NO_ORDINARIA. El modo puede ser GUAGUA, A_PIE, TAXI o TREN; los modos distintos de guagua sirven para los tramos no ordinarios del planificador (alcance pendiente de confirmar). Los estados posibles son ACTIVA y CANCELADA: una línea pasa a CANCELADA cuando una incidencia impide el servicio. Las paradas de comienzo y fin se obtienen de su itinerario (INF-007). |

###### INF-006 — PARADA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-006 |
| **Nombre** | PARADA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 8, 9, 19 y 22. Entrevista, apdos. 3.1 y 3.2. |
| **Referencias** | UC-001 Consultar mapa en tiempo real.<br>UC-004 Consultar información de la parada.<br>UC-005 Consultar información de la línea.<br>UC-008 Consultar información turística y lugares de interés.<br>UC-009 Planificar viaje origen-destino.<br>UC-010 Seleccionar origen o destino en el mapa.<br>UC-011 Localizar paradas cercanas.<br>UC-014 Ver itinerario en el mapa.<br>UC-038 Consultar listado de líneas.<br>UC-039 Crear línea.<br>UC-040 Modificar línea.<br>UC-041 Eliminar línea.<br>UC-042 Verificar itinerario de línea.<br>UC-044 Consultar listado de paradas.<br>UC-045 Crear parada.<br>UC-046 Modificar parada.<br>UC-047 Eliminar parada.<br>UC-102 Consultar líneas y paradas más consultadas.<br>UC-103 Consultar contenidos más vistos.<br>INF-007 ITINERARIO_PARADA.<br>INF-009 PASO_PLANIFICADO.<br>INF-027 COMENTARIO.<br>INF-028 CONSULTA_ORIGEN_DESTINO.<br>INF-030 VISITA_CONTENIDO. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las paradas de la red de transporte. |
| **Datos específicos** | - Identificador de la parada<br>- Código<br>- Nombre<br>- Dirección postal<br>- Municipio<br>- Latitud<br>- Longitud<br>- Foto<br>- Si tiene marquesina |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Al pulsar una parada en el mapa se muestran las líneas que pasan por ella, su detalle, fotos y comentarios. En la parada solo se muestra la hora planificada de paso, sin estimación. |

###### INF-007 — ITINERARIO_PARADA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-007 |
| **Nombre** | ITINERARIO_PARADA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, pág. 8 (itinerarios de línea). Entrevista, apdo. 3.2. |
| **Referencias** | UC-005 Consultar información de la línea.<br>UC-011 Localizar paradas cercanas.<br>UC-012 Calcular itinerarios recomendados.<br>UC-039 Crear línea.<br>UC-040 Modificar línea.<br>UC-042 Verificar itinerario de línea.<br>INF-005 LINEA.<br>INF-006 PARADA. |
| **Descripción** | El sistema deberá almacenar el recorrido de cada línea, es decir, la relación entre las líneas y las paradas por las que pasan. |
| **Datos específicos** | - Línea<br>- Parada<br>- Número de orden de la parada en el recorrido<br>- Tipo de parada<br>- Minutos desde el inicio del recorrido |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Una línea pasa por varias paradas y por una parada pasan varias líneas. Los tipos de parada posibles son INICIAL, INTERMEDIA y FINAL. La clave primaria es la pareja línea-parada. |

###### INF-008 — HORARIO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-008 |
| **Nombre** | HORARIO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 7 y 8. Entrevista, apdos. 3.2 y 4.2. |
| **Referencias** | UC-003 Consultar vehículo en el mapa.<br>UC-004 Consultar información de la parada.<br>UC-005 Consultar información de la línea.<br>UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-048 Consultar listado de horarios.<br>UC-049 Crear horario.<br>UC-050 Modificar horario.<br>UC-051 Eliminar horario.<br>UC-074 Comprobar estado del servicio.<br>UC-076 Monitorizar cumplimiento del servicio.<br>UC-088 Aplicar ajuste de frecuencia.<br>UC-089 Ampliar horario de la línea.<br>INF-005 LINEA.<br>INF-009 PASO_PLANIFICADO. |
| **Descripción** | El sistema deberá almacenar los horarios planificados de cada línea según el tipo de día y el periodo de vigencia. |
| **Datos específicos** | - Identificador del horario<br>- Línea<br>- Tipo de día<br>- Hora de salida<br>- Frecuencia en minutos<br>- Fecha de inicio de vigencia<br>- Fecha de fin de vigencia |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Los tipos de día posibles son LABORABLE, SABADO y FESTIVO. La frecuencia y la fecha de fin son opcionales. Cuando los controladores deciden ampliar el horario o la frecuencia de una línea, se modifica esta información. |

###### INF-009 — PASO_PLANIFICADO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-009 |
| **Nombre** | PASO_PLANIFICADO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 8, 19 y 20. Entrevista, apdos. 3.2 y 3.3. |
| **Referencias** | UC-004 Consultar información de la parada.<br>UC-012 Calcular itinerarios recomendados.<br>UC-049 Crear horario.<br>UC-050 Modificar horario.<br>UC-074 Comprobar estado del servicio.<br>UC-089 Ampliar horario de la línea.<br>INF-008 HORARIO.<br>INF-006 PARADA.<br>INF-017 REGISTRO_PASO. |
| **Descripción** | El sistema deberá almacenar la hora planificada de paso de cada horario por cada parada. |
| **Datos específicos** | - Identificador del paso<br>- Horario<br>- Parada<br>- Hora planificada |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Es la hora que se muestra en la ficha de la parada y la referencia para detectar retrasos al compararla con el paso real (INF-017). |

#### Tarjetas, tarifas y ventas

###### INF-010 — TIPO_TARJETA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-010 |
| **Nombre** | TIPO_TARJETA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.6. Pliego, pág. 18 (tipos de bonos y descuentos). |
| **Referencias** | UC-006 Consultar tarifas y bonos.<br>UC-016 Recargar tarjeta.<br>UC-017 Validar número de tarjeta.<br>UC-053 Crear tarifa.<br>UC-054 Modificar tarifa.<br>UC-057 Crear bono.<br>UC-058 Modificar bono.<br>UC-082 Dar de alta tarjeta.<br>UC-083 Modificar datos de la tarjeta.<br>INF-011 TARIFA.<br>INF-012 TARJETA.<br>INF-013 VENTA.<br>INF-036 BONO_TIPO_TARJETA. |
| **Descripción** | El sistema deberá almacenar los tipos de tarjeta o perfiles de viajero que determinan la tarifa aplicada. |
| **Datos específicos** | - Identificador del tipo de tarjeta<br>- Nombre<br>- Descripción |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los tipos posibles son NORMAL, ESTUDIANTE y SENIOR. Se ha separado en una entidad propia para que tarjetas, tarifas y ventas compartan los mismos tipos y se puedan añadir otros sin cambiar el modelo. |

###### INF-011 — TARIFA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-011 |
| **Nombre** | TARIFA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 8, 9 y 10. Entrevista, apdos. 3.4 y 3.6. |
| **Referencias** | UC-005 Consultar información de la línea.<br>UC-006 Consultar tarifas y bonos.<br>UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-016 Recargar tarjeta.<br>UC-052 Consultar listado de tarifas.<br>UC-053 Crear tarifa.<br>UC-054 Modificar tarifa.<br>UC-055 Eliminar tarifa.<br>UC-056 Consultar listado de bonos.<br>UC-057 Crear bono.<br>UC-058 Modificar bono.<br>UC-059 Eliminar bono.<br>INF-005 LINEA.<br>INF-010 TIPO_TARJETA.<br>INF-013 VENTA. |
| **Descripción** | El sistema deberá almacenar el precio del viaje en cada línea según el tipo de tarjeta. |
| **Datos específicos** | - Identificador de la tarifa<br>- Línea<br>- Tipo de tarjeta<br>- Precio<br>- Fecha de inicio de vigencia<br>- Fecha de fin de vigencia |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Las tarifas las modifican los gestores de líneas y los administradores. La vigencia permite conservar los precios anteriores. No hay transbordos integrados: en el planificador, cada cambio de línea es un billete nuevo. |

###### INF-012 — TARJETA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-012 |
| **Nombre** | TARJETA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 1 y 3.6. Pliego, págs. 17 y 21. |
| **Referencias** | UC-016 Recargar tarjeta.<br>UC-017 Validar número de tarjeta.<br>UC-071 Enviar aviso por SMS.<br>UC-081 Consultar listado de tarjetas.<br>UC-082 Dar de alta tarjeta.<br>UC-083 Modificar datos de la tarjeta.<br>UC-084 Dar de baja tarjeta.<br>UC-090 Consultar histórico de ventas.<br>INF-010 TIPO_TARJETA.<br>INF-013 VENTA. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las tarjetas únicas de transporte. |
| **Datos específicos** | - Número de tarjeta<br>- Tipo de tarjeta<br>- Saldo<br>- Teléfono para avisos por SMS<br>- Si el titular ha dado su consentimiento para recibir avisos por SMS<br>- Fecha de alta<br>- Si la tarjeta está activa |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | La tarjeta física solo se da de alta de forma presencial. El visitante la recarga online indicando su número, sin registrarse. El teléfono es un dato personal sujeto a la LOPD (su gestión está pendiente de confirmar). |

###### INF-013 — VENTA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-013 |
| **Nombre** | VENTA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 3.6, 3.7 y 4.2. Pliego, págs. 17 y 21. |
| **Referencias** | UC-003 Consultar vehículo en el mapa.<br>UC-016 Recargar tarjeta.<br>UC-085 Comunicar billetes vendidos.<br>UC-086 Calcular ventas diarias por línea.<br>UC-087 Decidir ajuste de frecuencia.<br>UC-090 Consultar histórico de ventas.<br>INF-012 TARJETA.<br>INF-005 LINEA.<br>INF-011 TARIFA.<br>INF-001 USUARIO.<br>INF-010 TIPO_TARJETA. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las ventas de billetes y a las recargas de tarjeta. |
| **Datos específicos** | - Identificador de la venta<br>- Tarjeta (si la hay)<br>- Línea (si es un billete)<br>- Tarifa aplicada (si es un billete)<br>- Conductor que la recopila (si es física)<br>- Tipo de tarjeta<br>- Fecha y hora<br>- Canal<br>- Tipo de operación<br>- Importe<br>- Referencia de la pasarela de pago (si es online) |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Los canales posibles son FISICA y ONLINE. Los tipos de operación posibles son BILLETE y RECARGA. Cada venta queda asociada al tipo de tarjeta. Se conserva todo el histórico por motivos fiscales y no se borra nunca. Las ventas de cada línea son la base del ajuste diario de frecuencias (INF-014). |

###### INF-014 — AJUSTE_FRECUENCIA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-014 |
| **Nombre** | AJUSTE_FRECUENCIA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 4.2 (proceso de ajuste diario de frecuencias). |
| **Referencias** | UC-043 Configurar umbrales de ventas.<br>UC-086 Calcular ventas diarias por línea.<br>UC-087 Decidir ajuste de frecuencia.<br>UC-088 Aplicar ajuste de frecuencia.<br>UC-089 Ampliar horario de la línea.<br>INF-005 LINEA.<br>INF-001 USUARIO.<br>INF-013 VENTA. |
| **Descripción** | El sistema deberá almacenar las decisiones diarias de los controladores sobre la frecuencia de cada línea según sus ventas. |
| **Datos específicos** | - Identificador del ajuste<br>- Línea<br>- Controlador que decide<br>- Fecha<br>- Total de ventas del día<br>- Umbral x<br>- Umbral y<br>- Decisión |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Si las ventas son menores que x se reducen los autobuses de la línea; si superan y se amplía el horario o la frecuencia. Las decisiones posibles son REDUCIR_VEHICULOS, AMPLIAR_FRECUENCIA y SIN_CAMBIOS. Los valores de x e y están pendientes de confirmar con el cliente, por eso se guardan con cada ajuste. |

###### INF-035 — BONO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-035 |
| **Nombre** | BONO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.6. Pliego, pág. 18 (tipos de bonos y descuentos). |
| **Referencias** | UC-006 Consultar tarifas y bonos.<br>UC-056 Consultar listado de bonos.<br>UC-057 Crear bono.<br>UC-058 Modificar bono.<br>UC-059 Eliminar bono.<br>INF-036 BONO_TIPO_TARJETA.<br>INF-010 TIPO_TARJETA. |
| **Descripción** | El sistema deberá almacenar los bonos y descuentos del transporte público que se informan en el portal. |
| **Datos específicos** | - Identificador del bono<br>- Nombre<br>- Descripción<br>- Precio (si lo tiene)<br>- Porcentaje de descuento (si lo tiene)<br>- Fecha de inicio de vigencia<br>- Fecha de fin de vigencia |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Un bono tiene un precio o un porcentaje de descuento. Los tipos de tarjeta a los que se aplica se recogen en INF-036 BONO_TIPO_TARJETA. |

###### INF-036 — BONO_TIPO_TARJETA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-036 |
| **Nombre** | BONO_TIPO_TARJETA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, pág. 18. |
| **Referencias** | UC-006 Consultar tarifas y bonos.<br>UC-056 Consultar listado de bonos.<br>UC-057 Crear bono.<br>UC-058 Modificar bono.<br>INF-035 BONO.<br>INF-010 TIPO_TARJETA. |
| **Descripción** | El sistema deberá almacenar a qué tipos de tarjeta se aplica cada bono. |
| **Datos específicos** | - Bono<br>- Tipo de tarjeta |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Un bono se puede aplicar a varios tipos de tarjeta y un tipo de tarjeta puede tener varios bonos. La clave primaria es la pareja bono-tipo de tarjeta. |

#### Explotación (SMET)

###### INF-015 — COCHERA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-015 |
| **Nombre** | COCHERA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 4.1. |
| **Referencias** | UC-061 Crear vehículo.<br>UC-062 Modificar vehículo.<br>UC-091 Registrar revisión diaria.<br>UC-094 Comprobar recarga de combustible.<br>UC-098 Consultar revisiones de vehículos.<br>INF-016 VEHICULO.<br>INF-021 REVISION_VEHICULO. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las cocheras donde se guardan los vehículos y se hace su inspección diaria. |
| **Datos específicos** | - Identificador de la cochera<br>- Nombre<br>- Dirección |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Cada vehículo se guarda en una cochera. Si el cliente confirma que solo hay una, esta entidad puede eliminarse. |

###### INF-016 — VEHICULO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-016 |
| **Nombre** | VEHICULO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 3.1 y 4.1. Pliego, págs. 1, 12 y 19. |
| **Referencias** | UC-001 Consultar mapa en tiempo real.<br>UC-002 Filtrar mapa por línea.<br>UC-003 Consultar vehículo en el mapa.<br>UC-060 Consultar listado de vehículos.<br>UC-061 Crear vehículo.<br>UC-062 Modificar vehículo.<br>UC-063 Eliminar vehículo.<br>UC-068 Comunicar incidencia.<br>UC-073 Enviar posición del vehículo.<br>UC-074 Comprobar estado del servicio.<br>UC-091 Registrar revisión diaria.<br>UC-092 Avisar al proveedor de combustible.<br>UC-094 Comprobar recarga de combustible.<br>UC-095 Solicitar cambio de neumático.<br>UC-097 Registrar cambio de neumático.<br>UC-098 Consultar revisiones de vehículos.<br>INF-004 OPERADOR.<br>INF-005 LINEA.<br>INF-015 COCHERA.<br>INF-033 ACTIVACION_ALARMA. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a los vehículos de los operadores y su posición en tiempo real. |
| **Datos específicos** | - Identificador del vehículo<br>- Operador<br>- Línea asignada (si la tiene)<br>- Cochera<br>- Matrícula<br>- Número de flota<br>- Capacidad<br>- Si está adaptado a personas con movilidad reducida<br>- Latitud actual<br>- Longitud actual<br>- Fecha y hora de la última posición<br>- Afluencia<br>- Si está apto para el servicio |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | La posición la envía el GPS embarcado y se muestra en el mapa en tiempo real. Al seleccionar un vehículo se ven su afluencia y las incidencias de su línea ese día. Cómo se mide la afluencia está pendiente de confirmar. |

###### INF-017 — REGISTRO_PASO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-017 |
| **Nombre** | REGISTRO_PASO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.3. Pliego, págs. 12, 14 y 15 (eventos de adelanto o retraso en el paso por parada). |
| **Referencias** | UC-073 Enviar posición del vehículo.<br>UC-074 Comprobar estado del servicio.<br>UC-075 Disparar alarma.<br>UC-076 Monitorizar cumplimiento del servicio.<br>INF-016 VEHICULO.<br>INF-009 PASO_PLANIFICADO. |
| **Descripción** | El sistema deberá almacenar el paso real de cada vehículo por las paradas para comprobar el cumplimiento de lo planificado. |
| **Datos específicos** | - Identificador del registro<br>- Vehículo<br>- Paso planificado con el que se compara<br>- Fecha y hora real de paso<br>- Desfase en minutos |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Hay retraso cuando el desfase supera los 4 minutos sobre lo planificado. Es la información que usa el SMET para mostrar el nivel de cumplimiento de los operadores. |

###### INF-018 — AVISO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-018 |
| **Nombre** | AVISO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2, 3.3 y 3.6. Pliego, pág. 12 (alarmas y eventos parametrizables). |
| **Referencias** | UC-005 Consultar información de la línea.<br>UC-007 Consultar avisos.<br>UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-069 Cancelar servicio de la línea.<br>UC-070 Generar aviso.<br>UC-071 Enviar aviso por SMS.<br>UC-075 Disparar alarma.<br>UC-077 Consultar listado de avisos.<br>UC-078 Publicar aviso.<br>UC-079 Modificar aviso.<br>UC-080 Retirar aviso.<br>INF-001 USUARIO.<br>INF-019 AVISO_LINEA.<br>INF-020 INCIDENCIA.<br>INF-033 ACTIVACION_ALARMA.<br>INF-034 ENVIO_SMS. |
| **Descripción** | El sistema deberá almacenar los avisos sobre el estado del servicio que se publican en el portal. |
| **Datos específicos** | - Identificador del aviso<br>- Usuario que lo crea<br>- Tipo<br>- Título<br>- Mensaje<br>- Fecha de inicio<br>- Fecha de fin<br>- Si se envía por SMS |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los publica el superadministrador o se generan automáticamente al saltar una alarma (INF-033 ACTIVACION_ALARMA) o al cancelarse un servicio. Las alarmas, con su condición, se recogen en INF-031 ALARMA. Los envíos por SMS se registran en INF-034 ENVIO_SMS. |

###### INF-019 — AVISO_LINEA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-019 |
| **Nombre** | AVISO_LINEA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.3. |
| **Referencias** | UC-005 Consultar información de la línea.<br>UC-007 Consultar avisos.<br>UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-069 Cancelar servicio de la línea.<br>UC-070 Generar aviso.<br>UC-071 Enviar aviso por SMS.<br>UC-075 Disparar alarma.<br>UC-077 Consultar listado de avisos.<br>UC-078 Publicar aviso.<br>UC-079 Modificar aviso.<br>UC-080 Retirar aviso.<br>INF-018 AVISO.<br>INF-005 LINEA. |
| **Descripción** | El sistema deberá almacenar a qué líneas afecta cada aviso. |
| **Datos específicos** | - Aviso<br>- Línea |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Un aviso puede afectar a varias líneas y una línea puede tener varios avisos. La clave primaria es la pareja aviso-línea. |

###### INF-020 — INCIDENCIA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-020 |
| **Nombre** | INCIDENCIA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2, 3.1 y 3.3. Pliego, págs. 7, 10 y 15. |
| **Referencias** | UC-009 Planificar viaje origen-destino.<br>UC-012 Calcular itinerarios recomendados.<br>UC-068 Comunicar incidencia.<br>UC-069 Cancelar servicio de la línea.<br>UC-072 Consultar incidencias.<br>UC-076 Monitorizar cumplimiento del servicio.<br>INF-005 LINEA.<br>INF-016 VEHICULO.<br>INF-001 USUARIO.<br>INF-018 AVISO. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las incidencias y accidentes que afectan al servicio. |
| **Datos específicos** | - Identificador de la incidencia<br>- Línea afectada<br>- Vehículo (si la hay)<br>- Conductor que la comunica (si la hay)<br>- Aviso emitido (si lo hay)<br>- Tipo<br>- Descripción<br>- Fecha y hora<br>- Si impide el servicio<br>- Si está resuelta |
| **Importancia** | Muy importante |
| **Estado** | Aceptado |
| **Comentarios** | Los tipos posibles son RETRASO, ACCIDENTE, PROBLEMA_RUTA, ALTERCADO, AVERIA y OTRA. La información que comunican los conductores se considera verídica. Si una incidencia impide el servicio, la línea se marca como cancelada y se emite un aviso. El planificador de rutas tiene en cuenta las incidencias informadas. |

###### INF-031 — ALARMA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-031 |
| **Nombre** | ALARMA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 2. Pliego, pág. 12 (alarmas y eventos parametrizables). |
| **Referencias** | UC-064 Consultar listado de alarmas.<br>UC-065 Crear alarma.<br>UC-066 Modificar alarma.<br>UC-067 Eliminar alarma.<br>UC-074 Comprobar estado del servicio.<br>UC-075 Disparar alarma.<br>UC-076 Monitorizar cumplimiento del servicio.<br>INF-001 USUARIO.<br>INF-032 ALARMA_LINEA.<br>INF-033 ACTIVACION_ALARMA. |
| **Descripción** | El sistema deberá almacenar las alarmas configuradas por los gestores de líneas, es decir, las condiciones sobre los datos de la explotación que se vigilan. |
| **Datos específicos** | - Identificador de la alarma<br>- Usuario que la crea<br>- Nombre<br>- Variable que se vigila<br>- Comparación<br>- Valor<br>- Si genera un aviso<br>- Si está activa |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Un ejemplo es un retraso de más de N minutos en el paso por una parada. Las líneas a las que se aplica se recogen en INF-032 ALARMA_LINEA y cada vez que salta se registra en INF-033 ACTIVACION_ALARMA. |

###### INF-032 — ALARMA_LINEA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-032 |
| **Nombre** | ALARMA_LINEA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, pág. 12. |
| **Referencias** | UC-064 Consultar listado de alarmas.<br>UC-065 Crear alarma.<br>UC-066 Modificar alarma.<br>UC-074 Comprobar estado del servicio.<br>INF-031 ALARMA.<br>INF-005 LINEA. |
| **Descripción** | El sistema deberá almacenar a qué líneas se aplica cada alarma. |
| **Datos específicos** | - Alarma<br>- Línea |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Una alarma se puede aplicar a varias líneas y una línea puede tener varias alarmas. La clave primaria es la pareja alarma-línea. |

###### INF-033 — ACTIVACION_ALARMA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-033 |
| **Nombre** | ACTIVACION_ALARMA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.3. Pliego, págs. 12 y 15. |
| **Referencias** | UC-074 Comprobar estado del servicio.<br>UC-075 Disparar alarma.<br>UC-076 Monitorizar cumplimiento del servicio.<br>INF-031 ALARMA.<br>INF-005 LINEA.<br>INF-016 VEHICULO.<br>INF-018 AVISO. |
| **Descripción** | El sistema deberá almacenar cada vez que se cumple la condición de una alarma. |
| **Datos específicos** | - Identificador de la activación<br>- Alarma<br>- Línea<br>- Vehículo (si lo hay)<br>- Aviso generado (si lo hay)<br>- Fecha y hora<br>- Si ha sido atendida |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Las activaciones se muestran en el panel de monitorización del gestor de líneas. Si la alarma genera aviso, se guarda la referencia al aviso publicado. |

###### INF-034 — ENVIO_SMS

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-034 |
| **Nombre** | ENVIO_SMS |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2 y 3.6. |
| **Referencias** | UC-070 Generar aviso.<br>UC-071 Enviar aviso por SMS.<br>UC-078 Publicar aviso.<br>INF-018 AVISO.<br>INF-012 TARJETA. |
| **Descripción** | El sistema deberá almacenar los envíos de avisos por SMS que se hacen a través del proveedor de SMS. |
| **Datos específicos** | - Identificador del envío<br>- Aviso enviado<br>- Fecha y hora<br>- Número de mensajes enviados<br>- Estado |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Los estados posibles son ENVIADO y FALLIDO. Los mensajes se envían a los teléfonos de las tarjetas activas cuyos titulares han dado su consentimiento (INF-012 TARJETA). |

#### Mantenimiento en cocheras

###### INF-021 — REVISION_VEHICULO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-021 |
| **Nombre** | REVISION_VEHICULO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 4.1 (proceso de mantenimiento diario en cocheras). |
| **Referencias** | UC-091 Registrar revisión diaria.<br>UC-092 Avisar al proveedor de combustible.<br>UC-093 Confirmar recarga de combustible.<br>UC-094 Comprobar recarga de combustible.<br>UC-095 Solicitar cambio de neumático.<br>UC-096 Confirmar entrega del neumático.<br>UC-097 Registrar cambio de neumático.<br>UC-098 Consultar revisiones de vehículos.<br>UC-099 Modificar revisión.<br>UC-100 Configurar nivel mínimo de combustible.<br>INF-016 VEHICULO.<br>INF-001 USUARIO.<br>INF-015 COCHERA.<br>INF-023 SOLICITUD_PROVEEDOR.<br>INF-037 CONFIGURACION. |
| **Descripción** | El sistema deberá almacenar las inspecciones diarias de neumáticos y combustible que hace el técnico de cocheras a cada vehículo. |
| **Datos específicos** | - Identificador de la revisión<br>- Vehículo revisado<br>- Técnico que la realiza<br>- Cochera<br>- Fecha y hora<br>- Si el combustible está bajo<br>- Si hay algún neumático en mal estado<br>- Observaciones |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | La inspección es ocular y se hace al llegar los autobuses a la cochera. Si el combustible está bajo o hay un neumático en mal estado, la revisión genera solicitudes a los proveedores (INF-023). |

###### INF-022 — PROVEEDOR_EXTERNO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-022 |
| **Nombre** | PROVEEDOR_EXTERNO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2 y 4.1. |
| **Referencias** | UC-092 Avisar al proveedor de combustible.<br>UC-093 Confirmar recarga de combustible.<br>UC-095 Solicitar cambio de neumático.<br>UC-096 Confirmar entrega del neumático.<br>INF-023 SOLICITUD_PROVEEDOR. |
| **Descripción** | El sistema deberá almacenar la información correspondiente a los proveedores externos a los que se avisa desde la cochera. |
| **Datos específicos** | - Identificador del proveedor<br>- Nombre<br>- Tipo<br>- Teléfono<br>- Correo electrónico |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Los tipos posibles son COMBUSTIBLE (Repsol), NEUMATICOS (Michelin) y MECANICO. |

###### INF-023 — SOLICITUD_PROVEEDOR

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-023 |
| **Nombre** | SOLICITUD_PROVEEDOR |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 4.1. |
| **Referencias** | UC-092 Avisar al proveedor de combustible.<br>UC-093 Confirmar recarga de combustible.<br>UC-094 Comprobar recarga de combustible.<br>UC-095 Solicitar cambio de neumático.<br>UC-096 Confirmar entrega del neumático.<br>UC-097 Registrar cambio de neumático.<br>INF-021 REVISION_VEHICULO.<br>INF-022 PROVEEDOR_EXTERNO. |
| **Descripción** | El sistema deberá almacenar los avisos que se hacen a los proveedores a raíz de una revisión y su resolución. |
| **Datos específicos** | - Identificador de la solicitud<br>- Revisión que la origina<br>- Proveedor avisado<br>- Motivo<br>- Fecha y hora del aviso<br>- Fecha y hora de llegada del proveedor<br>- Estado<br>- Si el técnico lo ha comprobado |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los estados posibles son AVISADO, EN_CAMINO y COMPLETADO. Con combustible bajo se avisa a Repsol, que recarga y avisa al técnico para que lo compruebe. Con un neumático en mal estado se avisa a la vez a Michelin y al mecánico, y la rueda no se cambia hasta que han llegado los dos. |

#### Contenidos

###### INF-024 — NOTICIA

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-024 |
| **Nombre** | NOTICIA |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2 y 3.5. Pliego, págs. 5, 6 y 17. |
| **Referencias** | UC-018 Consultar blog.<br>UC-019 Comentar noticia.<br>UC-022 Buscar contenidos.<br>UC-025 Consultar listado de noticias.<br>UC-026 Publicar noticia.<br>UC-027 Modificar noticia.<br>UC-028 Retirar noticia.<br>UC-033 Retirar comentario inapropiado.<br>UC-102 Consultar líneas y paradas más consultadas.<br>UC-103 Consultar contenidos más vistos.<br>INF-001 USUARIO.<br>INF-027 COMENTARIO.<br>INF-030 VISITA_CONTENIDO. |
| **Descripción** | El sistema deberá almacenar las noticias del blog de la comisión de transporte. |
| **Datos específicos** | - Identificador de la noticia<br>- Usuario que la publica<br>- Título<br>- Contenido<br>- Idioma<br>- Fecha de publicación<br>- Si está publicada |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Las noticias se publican al instante, sin aprobación previa, y admiten comentarios. El portal está en español, inglés, alemán y francés. |

###### INF-025 — FORO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-025 |
| **Nombre** | FORO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 2 y 3.5. Pliego, pág. 6. |
| **Referencias** | UC-020 Consultar foro.<br>UC-021 Comentar en tema del foro.<br>UC-022 Buscar contenidos.<br>UC-029 Consultar listado de temas del foro.<br>UC-030 Crear tema del foro.<br>UC-031 Modificar tema del foro.<br>UC-032 Eliminar tema del foro.<br>UC-033 Retirar comentario inapropiado.<br>INF-026 TEMA_FORO. |
| **Descripción** | El sistema deberá almacenar los foros del portal. |
| **Datos específicos** | - Identificador del foro<br>- Nombre<br>- Descripción |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Cada foro agrupa varios temas (INF-026). |

###### INF-026 — TEMA_FORO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-026 |
| **Nombre** | TEMA_FORO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.5. |
| **Referencias** | UC-020 Consultar foro.<br>UC-021 Comentar en tema del foro.<br>UC-022 Buscar contenidos.<br>UC-029 Consultar listado de temas del foro.<br>UC-030 Crear tema del foro.<br>UC-031 Modificar tema del foro.<br>UC-032 Eliminar tema del foro.<br>UC-033 Retirar comentario inapropiado.<br>INF-025 FORO.<br>INF-001 USUARIO.<br>INF-027 COMENTARIO.<br>INF-030 VISITA_CONTENIDO. |
| **Descripción** | El sistema deberá almacenar los temas de cada foro. |
| **Datos específicos** | - Identificador del tema<br>- Foro<br>- Usuario que lo crea<br>- Título<br>- Descripción<br>- Fecha de creación<br>- Si está abierto |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los temas solo los crea la agencia; los visitantes solo comentan. |

###### INF-027 — COMENTARIO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-027 |
| **Nombre** | COMENTARIO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 3.1 y 3.5. |
| **Referencias** | UC-004 Consultar información de la parada.<br>UC-018 Consultar blog.<br>UC-019 Comentar noticia.<br>UC-020 Consultar foro.<br>UC-021 Comentar en tema del foro.<br>UC-022 Buscar contenidos.<br>UC-033 Retirar comentario inapropiado.<br>INF-024 NOTICIA.<br>INF-026 TEMA_FORO.<br>INF-006 PARADA. |
| **Descripción** | El sistema deberá almacenar los comentarios que los visitantes hacen en las noticias, los temas del foro y las paradas. |
| **Datos específicos** | - Identificador del comentario<br>- Noticia (si es un comentario de noticia)<br>- Tema del foro (si es un comentario del foro)<br>- Parada (si es un comentario de parada)<br>- Texto<br>- Alias<br>- Fecha y hora<br>- Si es visible |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los comentarios son anónimos; el alias es opcional. Cada comentario pertenece a una sola noticia, tema o parada. El atributo de visibilidad permite ocultarlos si se decide moderarlos (pendiente de confirmar con el cliente). |

###### INF-028 — CONSULTA_ORIGEN_DESTINO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-028 |
| **Nombre** | CONSULTA_ORIGEN_DESTINO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdos. 3.4 y 3.8. Pliego, págs. 10, 18 y 21. |
| **Referencias** | UC-009 Planificar viaje origen-destino.<br>UC-010 Seleccionar origen o destino en el mapa.<br>UC-011 Localizar paradas cercanas.<br>UC-012 Calcular itinerarios recomendados.<br>UC-013 Ordenar itinerarios recomendados.<br>UC-014 Ver itinerario en el mapa.<br>UC-015 Imprimir itinerario.<br>UC-101 Consultar orígenes y destinos más consultados.<br>INF-006 PARADA. |
| **Descripción** | El sistema deberá almacenar las consultas origen-destino que los visitantes hacen al planificador de rutas. |
| **Datos específicos** | - Identificador de la consulta<br>- Parada de origen (si se eligió una parada)<br>- Parada de destino (si se eligió una parada)<br>- Fecha y hora de la consulta<br>- Origen<br>- Latitud y longitud del origen<br>- Destino<br>- Latitud y longitud del destino<br>- Fecha y hora del viaje<br>- Criterio de orden |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Los criterios de orden posibles son COSTE (por defecto) y HORA_LLEGADA. Las consultas son anónimas y se guardan para el módulo de estadísticas del superadministrador (orígenes y destinos más solicitados). Las rutas calculadas no se almacenan. |

###### INF-029 — LUGAR_INTERES

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-029 |
| **Nombre** | LUGAR_INTERES |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Pliego, págs. 20 y 21 (información turística, cultural y de ocio y lugares de interés general). |
| **Referencias** | UC-008 Consultar información turística y lugares de interés.<br>UC-009 Planificar viaje origen-destino.<br>UC-034 Consultar listado de lugares de interés.<br>UC-035 Crear lugar de interés.<br>UC-036 Modificar lugar de interés.<br>UC-037 Eliminar lugar de interés.<br>UC-103 Consultar contenidos más vistos.<br>INF-030 VISITA_CONTENIDO. |
| **Descripción** | El sistema deberá almacenar los lugares de interés que se muestran en la sección de turismo y que se pueden usar como destino en el planificador de rutas. |
| **Datos específicos** | - Identificador del lugar<br>- Nombre<br>- Categoría<br>- Descripción<br>- Dirección<br>- Latitud<br>- Longitud<br>- Foto |
| **Importancia** | Importante |
| **Estado** | Aceptado |
| **Comentarios** | Las categorías posibles son SANITARIO, SEGURIDAD, ADMINISTRACION, CULTURAL, OCIO y TURISTICO. Los da de alta el gestor de contenidos. Las líneas y paradas cercanas se calculan con las coordenadas, por lo que no se guarda ninguna relación con ellas. |

###### INF-030 — VISITA_CONTENIDO

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-030 |
| **Nombre** | VISITA_CONTENIDO |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 3.8. Pliego, pág. 21 (módulo de estadísticas). |
| **Referencias** | UC-004 Consultar información de la parada.<br>UC-005 Consultar información de la línea.<br>UC-008 Consultar información turística y lugares de interés.<br>UC-018 Consultar blog.<br>UC-020 Consultar foro.<br>UC-102 Consultar líneas y paradas más consultadas.<br>UC-103 Consultar contenidos más vistos.<br>INF-005 LINEA.<br>INF-006 PARADA.<br>INF-024 NOTICIA.<br>INF-026 TEMA_FORO.<br>INF-029 LUGAR_INTERES. |
| **Descripción** | El sistema deberá almacenar cada consulta que se hace a los contenidos del portal para las estadísticas de líneas, paradas y contenidos más consultados. |
| **Datos específicos** | - Identificador de la visita<br>- Línea consultada (si la hay)<br>- Parada consultada (si la hay)<br>- Noticia consultada (si la hay)<br>- Tema del foro consultado (si lo hay)<br>- Lugar de interés consultado (si lo hay)<br>- Tipo de contenido<br>- Fecha y hora |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | Solo se rellena la referencia del contenido consultado; el resto queda vacío. Los tipos de contenido posibles son LINEA, PARADA, NOTICIA, TEMA, LUGAR y PAGINA (otras páginas del portal). Las visitas son anónimas y solo las consulta el superadministrador. |

#### Configuración

###### INF-037 — CONFIGURACION

| **Campo** | **Contenido** |
|---|---|
| **Código** | INF-037 |
| **Nombre** | CONFIGURACION |
| **Versión** | 1.1 (Diciembre-2026) |
| **Autores** | Fernando Sastre Guil |
| **Fuentes** | Entrevista, apdo. 4.1. |
| **Referencias** | UC-091 Registrar revisión diaria.<br>UC-100 Configurar nivel mínimo de combustible.<br>INF-001 USUARIO.<br>INF-021 REVISION_VEHICULO. |
| **Descripción** | El sistema deberá almacenar los parámetros generales del portal que puede cambiar el superadministrador. |
| **Datos específicos** | - Identificador del parámetro<br>- Usuario que lo modificó por última vez<br>- Nombre<br>- Valor<br>- Descripción<br>- Fecha de la última modificación |
| **Importancia** | Poco importante |
| **Estado** | Aceptado |
| **Comentarios** | De momento guarda el nivel mínimo de combustible (en porcentaje) que se usa en la revisión diaria. Se ha hecho genérica para poder añadir otros parámetros sin cambiar el modelo. Se guarda el usuario que hizo el último cambio para saber quién lo modificó; solo el superadministrador puede cambiarla, algo que se controla con su rol (INF-003 USUARIO_ROL). |

---

## 5. Apéndices

### Contradicciones entre fuentes (resueltas)

- **C1 — Complementaria, resuelta.** Si un problema impide prestar el servicio, la línea se marca como cancelada y se emite un aviso. ENT describe la cancelación y ACL 4.2 precisa el aviso.
- **C2 — Complementaria, resuelta.** ENT menciona noticias, foros y blogs; ACL 6.4 delimita la búsqueda a blogs y foros. Las noticias se publican como entradas del blog.
- **C3 — Resuelta.** ENT asigna al Rol A la gestión de «foros/blog» y ACL 2.1 dice «crear y modificar fotos», que se interpreta como errata de «foros». El Rol A gestiona blog, noticias y foros; las fotos de las paradas las gestiona el gestor de líneas con el resto de la información de la parada (ENT; ACL 2.1, 3.3).
- **C4 — Complementaria, resuelta.** ENT sitúa la estimación en el mapa en tiempo real y ACL 3.4 precisa la llegada al destino. Las vistas deben identificar el punto al que corresponde la estimación.
- **C5 — Complementaria, resuelta.** ENT permite comentarios en el foro y ACL 6.1 añade comentarios en el blog; ambos canales se conservan (ENT; ACL 6.1–6.2).
- **C6 — Complementaria, resuelta.** Si las ventas de una línea superan y, se amplía su servicio: más autobuses diarios (ACL 4.4) y, si hace falta, un horario más amplio (NOT).
- **C7 — Resuelta.** Aunque ACL 1.1 contempla una o dos aplicaciones, NOT confirma la opción más reciente: una sola aplicación web responsive.

### Supuestos adoptados por el grupo

- **S1.** Umbrales de ventas: x e y (x < y) son parámetros configurables por línea que fija la AUTGC; el sistema compara con ellos las ventas diarias de cada línea. ACL 4.4 no da valores (ACL 4.4; NOT).
- **S2.** Transportes no ordinarios: el planificador combina las líneas con tramos a pie, en taxi y en tren, cuando haya servicio. El tiempo a pie y en taxi se estima por distancia, y el coste del taxi con una tarifa por kilómetro configurable (ENT; ACL 4.1, 5.3; PLI, pp. 18–19).
- **S3.** Comentarios: se publican al momento y sin moderación previa, igual que las noticias; el gestor de contenidos puede retirar los inapropiados (ENT; ACL 6.1–6.3).
- **S4.** Planificador: calcula los itinerarios con los horarios planificados y, cuando hay datos GPS del vehículo, muestra la hora estimada de llegada al destino (ENT; ACL 3.4, 5).
- **S5.** «Condiciones» de un itinerario: precio total, duración y hora de llegada al destino, número de transbordos (billetes necesarios), tramos a pie y avisos o incidencias activos en las líneas que usa (NOT, punto 1.º; PLI, pp. 18–19).
- **S6.** Afluencia: se estima con los billetes vendidos en el vehículo durante la expedición y se muestra en tres niveles: baja, media y alta (ENT).
- **S7.** Controladores y mecánicos: los controladores son personal del Dpto. de Control de la Explotación de la AUTGC; reciben el resumen diario de ventas y deciden el ajuste, y el gestor de líneas lo aplica en los horarios del sistema. Los mecánicos pertenecen al taller del Dpto. de Flota y Cocheras (NOT; organigrama).
- **S8.** Estadísticas: orígenes y destinos más consultados, líneas y paradas más consultadas, contenidos más vistos y número de consultas, filtrables por periodo (ENT; PLI, «Consultas estadísticas», p. 21).
- **S9.** Datos personales: el teléfono se registra con el consentimiento del titular al dar de alta la tarjeta, solo se usa para avisos del servicio y el titular puede cambiarlo o darlo de baja en un punto de venta. Los datos se tratan según la LOPD, como exige el pliego (ENT; ACL 8.1; PLI, p. 17).
- **S10.** Mantenimiento en cocheras: el técnico registra en el sistema el resultado de la revisión de cada vehículo; el sistema envía automáticamente los avisos a Repsol, a Michelin y al mecánico, y registra cuándo terminan la recarga y el cambio de neumático (ENT; ACL 10.1–10.3; NOT, punto 2.º).
- **S11.** Nivel mínimo de combustible: porcentaje del depósito configurable por la AUTGC; por debajo de él se avisa a Repsol (ENT; ACL 10.2).

Las referencias de este documento apuntan a las fuentes originales: ENT (respuesta de obtención de requisitos), ACL (aclaraciones del cliente), NOT (notas de la entrevista en clase con indicaciones del cliente/profesor) y PLI (pliego técnico). NOT no se interpreta como una decisión interna del grupo.

### Archivos del proyecto

| Archivo | Contenido |
|---|---|
| [`Organigrama.drawio.png`](Archivos_Proyecto/Organigrama.drawio.png) · [`organigrama.puml`](Archivos_Proyecto/organigrama.puml) | Organigrama ficticio de la AUTGC |
| [`glosario.md`](Archivos_Proyecto/glosario.md) | Glosario de términos |
| [`tabla_proyecto_RF.md`](Archivos_Proyecto/tabla_proyecto_RF.md) | Tablas de requisitos funcionales |
| [`BPMN_Mantenimiento_diario_cocheras.drawio.svg`](Archivos_Proyecto/BPMN_Mantenimiento_diario_cocheras.drawio.svg) | BPMN del mantenimiento diario en cocheras |
| [`BPMN_Ajuste_Diario_Frecuencia_De_Líneas.drawio.svg`](Archivos_Proyecto/BPMN_Ajuste_Diario_Frecuencia_De_L%C3%ADneas.drawio.svg) | BPMN del ajuste diario de frecuencia |
| [`DCU_INRE_final.vpp`](Archivos_Proyecto/DCU_INRE_final.vpp) · [`DCU_INRE_final.svg`](Archivos_Proyecto/DCU_INRE_final.svg) | Diagrama de casos de uso (Visual Paradigm) |
| [`tablas_casos_de_uso_v3.md`](Archivos_Proyecto/tablas_casos_de_uso_v3.md) | Tablas de actores y casos de uso |
| [`Diagrama entidad-relacion.svg`](Archivos_Proyecto/Diagrama%20entidad-relacion.svg) | Diagrama Entidad-Relación |
| [`ReadmeTablasIR.md`](Archivos_Proyecto/ReadmeTablasIR.md) | Tablas de requisitos de información |
