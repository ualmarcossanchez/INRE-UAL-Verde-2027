# Casos de uso — Portal de transporte de Gran Canaria (SIIT + SMET)

Proyecto de *Ingeniería de Requisitos* (Universidad de Almería), grupo **INRE-UAL-Verde-2027**. Este documento reúne todas las tablas de actores y de casos de uso del proyecto.

**103 casos de uso** y **15 actores**.

## Diagrama de casos de uso

![Diagrama de casos de uso](DCU_unificado.png)

Fuente: [DCU_unificado.puml](DCU_unificado.puml)

## Equipo

| Integrante | Actores |
|---|---|
| Fernando Sastre Guil | Gestor de contenidos, Técnico de cocheras, Proveedor de combustible, Proveedor de neumáticos, Rol C |
| Emilio Murillo Cortés | Superadministrador, Conductor, Personal de punto de venta, GPS, Proveedor de SMS |
| Marcos Sánchez García | Visitante, Pasarela de pago, Controlador, Mecánico |
| Javier Zúñiga Carmona | Gestor de líneas |

### Descripción de los actores

### Actores del sistema

#### Visitante

| **Actor** | **Visitante (ACT 001)** |
|---|---|
| **Desc** | Cualquier persona que usa el portal sin registrarse, desde el ordenador, el móvil o un punto de información. |
| **Caract** | Consulta el mapa en tiempo real, las líneas, las paradas, las tarifas, los avisos, la información turística, el blog y el foro; usa el planificador de rutas, recarga su tarjeta de transporte indicando su número y comenta de forma anónima en el blog y en el foro. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Consultar mapa en tiempo real (UC-001); Consultar información de la línea (UC-005); Consultar tarifas y bonos (UC-006); Consultar avisos (UC-007); Consultar información turística y lugares de interés (UC-008); Planificar viaje origen-destino (UC-009); Recargar tarjeta (UC-016); Consultar blog (UC-018); Consultar foro (UC-020); Buscar contenidos (UC-022); Consultar información de la parada (UC-004). Fuente: Glosario: «Visitante» (ENT; ACL 1.2). |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

#### Gestor de contenidos (Rol A)

| **Actor** | **Gestor de contenidos (Rol A) (ACT 002)** |
|---|---|
| **Desc** | Rol de administración del Dpto. de Comunicación y Contenidos de la AUTGC. |
| **Caract** | Publica, modifica y retira las noticias del blog; crea, modifica y elimina los temas del foro; retira los comentarios inapropiados y mantiene los lugares de interés. |
| **Relaciones** | Rol C (ACT 004) hereda de él. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de noticias (UC-025); Consultar listado de temas del foro (UC-029); Retirar comentario inapropiado (UC-033); Consultar listado de lugares de interés (UC-034). Fuente: Glosario: «Gestor de contenidos (Rol A)» (ENT; ACL 2.1; C3). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

#### Gestor de líneas (Rol B)

| **Actor** | **Gestor de líneas (Rol B) (ACT 003)** |
|---|---|
| **Desc** | Rol de administración del Dpto. de Planificación de Líneas de la AUTGC. En las fuentes también se llama «técnico de líneas». |
| **Caract** | Mantiene las líneas, paradas, horarios, tarifas, bonos y vehículos; es el único que crea alarmas; consulta las incidencias, monitoriza el cumplimiento del servicio y aplica en el sistema el ajuste de frecuencia que deciden los controladores. |
| **Relaciones** | Rol C (ACT 004) hereda de él. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de líneas (UC-038); Consultar listado de paradas (UC-044); Consultar listado de horarios (UC-048); Consultar listado de tarifas (UC-052); Consultar listado de bonos (UC-056); Consultar listado de vehículos (UC-060); Consultar listado de alarmas (UC-064); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Aplicar ajuste de frecuencia (UC-088); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Gestor de líneas (Rol B)» (ENT; ACL 2.1, 2.2, 2.4); S7. |
| **Autor** | Javier Zúñiga Carmona  \|  **Fecha:** 11/12/2026  \|  **Versión:** 2.0 |

#### Rol C

| **Actor** | **Rol C (ACT 004)** |
|---|---|
| **Desc** | Rol de administración que reúne los permisos del gestor de contenidos y del gestor de líneas. |
| **Caract** | No tiene casos de uso propios: hace todo lo que hacen el Rol A y el Rol B. |
| **Relaciones** | Hereda de Gestor de contenidos (Rol A) (ACT 002). Hereda de Gestor de líneas (Rol B) (ACT 003). |
| **Referencias** | Por herencia: Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de noticias (UC-025); Consultar listado de temas del foro (UC-029); Retirar comentario inapropiado (UC-033); Consultar listado de lugares de interés (UC-034); Consultar listado de líneas (UC-038); Consultar listado de paradas (UC-044); Consultar listado de horarios (UC-048); Consultar listado de tarifas (UC-052); Consultar listado de bonos (UC-056); Consultar listado de vehículos (UC-060); Consultar listado de alarmas (UC-064); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Aplicar ajuste de frecuencia (UC-088); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Rol C» (ENT; ACL 2.1). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 14/12/2026  \|  **Versión:** 2.0 |

#### Superadministrador

| **Actor** | **Superadministrador (ACT 005)** |
|---|---|
| **Desc** | Rol de administración de nivel superior, en el Área de Sistemas de Información. En las aclaraciones aparece como «administrador». |
| **Caract** | Modifica horarios y tarifas, publica y retira avisos, noticias y temas del foro, consulta las incidencias, el cumplimiento y el histórico de ventas, configura el nivel mínimo de combustible y es el único con acceso al módulo de estadísticas. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Publicar noticia (UC-026); Retirar noticia (UC-028); Crear tema del foro (UC-030); Eliminar tema del foro (UC-032); Modificar horario (UC-050); Modificar tarifa (UC-054); Consultar incidencias (UC-072); Monitorizar cumplimiento del servicio (UC-076); Consultar listado de avisos (UC-077); Consultar histórico de ventas (UC-090); Configurar nivel mínimo de combustible (UC-100); Consultar orígenes y destinos más consultados (UC-101); Consultar líneas y paradas más consultadas (UC-102); Consultar contenidos más vistos (UC-103). Fuente: Glosario: «Superadministrador» (ENT; ACL 2.3, 2.4). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 07/12/2026  \|  **Versión:** 2.0 |

#### Controlador

| **Actor** | **Controlador (ACT 006)** |
|---|---|
| **Desc** | Persona del Dpto. de Control de la Explotación de la AUTGC (en las notas, «controladores de las Islas Canarias»). |
| **Caract** | Recibe cada día el resumen de billetes vendidos por línea y decide el ajuste de frecuencia. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Decidir ajuste de frecuencia (UC-087). Fuente: Glosario: «Controlador» (NOT); S7. |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 10/12/2026  \|  **Versión:** 2.0 |

#### Conductor

| **Actor** | **Conductor (ACT 007)** |
|---|---|
| **Desc** | Persona que conduce un vehículo; pertenece a una empresa operadora. |
| **Caract** | Comunica las incidencias del día, que se consideran verídicas, y comunica los billetes vendidos de forma física. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Comunicar incidencia (UC-068); Comunicar billetes vendidos (UC-085). Fuente: Glosario: «Conductor» (ENT; ACL 7.1, 7.2). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 09/12/2026  \|  **Versión:** 2.0 |

#### Técnico de cocheras

| **Actor** | **Técnico de cocheras (ACT 008)** |
|---|---|
| **Desc** | Persona especializada del Dpto. de Flota y Cocheras. |
| **Caract** | Hace la revisión diaria de cada vehículo al llegar a la cochera, comprueba la recarga de combustible y consulta y corrige las revisiones. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Registrar revisión diaria (UC-091); Comprobar recarga de combustible (UC-094); Consultar revisiones de vehículos (UC-098). Fuente: Glosario: «Técnico de cocheras» (ENT; ACL 10.1, 10.2). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 10/12/2026  \|  **Versión:** 2.0 |

#### Mecánico

| **Actor** | **Mecánico (ACT 009)** |
|---|---|
| **Desc** | Mecánico del taller del Dpto. de Flota y Cocheras (S7) que acude a la cochera cuando se le avisa. |
| **Caract** | Recibe el aviso de cambio de neumático y registra el cambio una vez que el neumático nuevo ha llegado. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Solicitar cambio de neumático (UC-095); Registrar cambio de neumático (UC-097). Fuente: Glosario: «Mecánico» (ENT; ACL 10.3); S7. |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

#### Personal de punto de venta

| **Actor** | **Personal de punto de venta (ACT 010)** |
|---|---|
| **Desc** | Personal del Área Comercial y Atención al Viajero que atiende los puntos de venta. |
| **Caract** | Da de alta las tarjetas de transporte de forma presencial, con el teléfono y el tipo de perfil del titular, y las modifica o da de baja. |
| **Relaciones** | No tiene relaciones de herencia. |
| **Referencias** | Iniciar sesión (UC-023); Cerrar sesión (UC-024); Consultar listado de tarjetas (UC-081). Fuente: Organigrama; glosario: «Punto de venta», «Tarjeta de transporte» (ENT; ACL 8). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 11/12/2026  \|  **Versión:** 2.0 |

#### Proveedor de combustible (Repsol)

| **Actor** | **Proveedor de combustible (Repsol) (ACT 011)** |
|---|---|
| **Desc** | Empresa externa que suministra el combustible. |
| **Caract** | Actor secundario: recibe el aviso de recarga, envía el camión de combustible y comunica que ha recargado. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Avisar al proveedor de combustible (UC-092); Confirmar recarga de combustible (UC-093). Fuente: Glosario: «Proveedor de combustible» (ENT; ACL 10.2). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

#### Proveedor de neumáticos (Michelin)

| **Actor** | **Proveedor de neumáticos (Michelin) (ACT 012)** |
|---|---|
| **Desc** | Empresa externa que suministra los neumáticos. |
| **Caract** | Actor secundario: recibe el pedido del neumático y comunica su entrega en la cochera. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Solicitar cambio de neumático (UC-095); Confirmar entrega del neumático (UC-096). Fuente: Glosario: «Proveedor de neumáticos» (ENT; ACL 10.3). |
| **Autor** | Fernando Sastre Guil  \|  **Fecha:** 13/12/2026  \|  **Versión:** 2.0 |

#### Pasarela de pago

| **Actor** | **Pasarela de pago (ACT 013)** |
|---|---|
| **Desc** | Servicio externo que cobra la recarga online de la tarjeta. |
| **Caract** | Actor secundario: autoriza o rechaza el cobro de las recargas. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Recargar tarjeta (UC-016). Fuente: Glosario: «Pasarela de pago» (ENT; PLI). |
| **Autor** | Marcos Sánchez García  \|  **Fecha:** 09/12/2026  \|  **Versión:** 2.0 |

#### Proveedor de SMS

| **Actor** | **Proveedor de SMS (ACT 014)** |
|---|---|
| **Desc** | Servicio externo que envía los avisos por SMS. |
| **Caract** | Actor secundario: entrega los avisos al teléfono asociado a cada tarjeta. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Enviar aviso por SMS (UC-071). Fuente: Glosario: «Proveedor de SMS» (ACL 8.1). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 14/12/2026  \|  **Versión:** 2.0 |

#### GPS

| **Actor** | **GPS (ACT 015)** |
|---|---|
| **Desc** | Dispositivo físico instalado en cada vehículo. |
| **Caract** | Envía la posición del vehículo, con la que se actualizan el mapa en tiempo real, las horas estimadas y el estado del servicio. |
| **Relaciones** | Actor externo al sistema. |
| **Referencias** | Enviar posición del vehículo (UC-073). Fuente: Glosario: «GPS» (ENT; ACL 3.5). |
| **Autor** | Emilio Murillo Cortés  \|  **Fecha:** 12/12/2026  \|  **Versión:** 2.0 |

### Descripción de los casos de uso

### Casos de uso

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
| **Flujo alternativo:** | 2.A. Un vehículo no envía datos desde hace tiempo: el sistema muestra su última posición con la hora a la que se recibió.<br>3.a.1. El visitante abre el filtro de líneas.<br>3.a.2. El sistema muestra el listado de líneas.<br>3.a.3. El visitante selecciona una o varias líneas.<br>3.a.4. El sistema muestra solo los vehículos, las paradas y el recorrido de esas líneas.<br>3.b.1. El visitante pulsa un vehículo en el mapa.<br>3.b.2. El sistema muestra la línea, el destino, la próxima parada y la hora estimada de llegada a ella, calculada con el GPS.<br>3.b.3. El sistema muestra la afluencia del vehículo (baja, media o alta), estimada con los billetes vendidos en la expedición.<br>3.b.4. El visitante pulsa la línea y el sistema muestra Consultar información de la línea (UC-005).<br>3.c.1. El visitante selecciona una parada en el mapa o la busca por nombre o código.<br>3.c.2. El sistema muestra su nombre, dirección, municipio, fotos y comentarios.<br>3.c.3. El sistema muestra las líneas que pasan por ella, con un enlace a cada una.<br>3.c.4. El sistema muestra las próximas horas planificadas de paso de cada línea. |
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
| **Flujo alternativo:** | 3.1. El visitante pulsa «Elegir en el mapa» junto al origen o el destino.<br>3.2. El sistema muestra el mapa.<br>3.3. El visitante pulsa un punto o una parada.<br>3.4. El sistema obtiene la dirección o la parada, rellena el campo y vuelve al formulario.<br>3.A. El origen o el destino es ambiguo o no se encuentra: el sistema muestra sugerencias para que el visitante elija una y se continúa en el paso 4.<br>3.B. El origen y el destino son el mismo punto: el sistema avisa y pide cambiar uno de los dos.<br>4.A. No hay paradas a una distancia razonable a pie: el sistema ofrece un tramo en taxi hasta la parada más cercana o cambiar el origen o el destino.<br>8.A. No existe ningún itinerario para la fecha y la hora indicadas: el sistema lo comunica y propone la siguiente salida disponible.<br>16.1. El visitante abre el selector de orden.<br>16.2. El sistema muestra los criterios: coste (por defecto), hora estimada de llegada al destino, duración total y número de transbordos.<br>16.3. El visitante elige «hora estimada de llegada».<br>16.4. El sistema reordena los itinerarios ya calculados, sin volver a calcularlos, de la llegada más temprana a la más tardía.<br>16.5. Si dos itinerarios llegan a la misma hora, el sistema pone primero el más barato y, si siguen empatados, el de menos transbordos.<br>16.6. El sistema indica en pantalla el criterio activo y vuelve a la lista de itinerarios.<br>18.a.1. El visitante pulsa «Ver en el mapa».<br>18.a.2. El sistema dibuja cada tramo con un color según el medio (línea, a pie, taxi o tren) y marca las paradas de transbordo.<br>18.a.3. El visitante hace zoom o se desplaza.<br>18.a.4. El visitante pulsa una parada y el sistema muestra Consultar información de la parada (UC-004).<br>18.b.1. El visitante pulsa «Imprimir».<br>18.b.2. El sistema genera una versión imprimible con los tramos, las horas, las paradas, el número de billetes y el coste.<br>18.b.3. El visitante imprime o descarga el documento. |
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
| **Flujo alternativo:** | 4.A. La tarjeta no existe o está dada de baja: el sistema lo indica y no continúa.<br>9.A. El visitante cancela: no se hace ningún cobro.<br>10.A. La pasarela rechaza el pago: el sistema lo indica y no modifica el saldo.<br>10.B. La pasarela no responde: el sistema cancela la operación y avisa de que no se ha cobrado nada. |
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
| **Flujo alternativo:** | 2.A. No hay noticias: el sistema lo indica.<br>4.1. El visitante pulsa «Comentar».<br>4.2. El sistema muestra un cuadro de texto.<br>4.3. El visitante escribe el comentario y confirma.<br>4.4. El sistema guarda el comentario y lo publica al momento debajo de la noticia. |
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
| **Flujo alternativo:** | 2.A. No hay temas: el sistema lo indica.<br>4.1. El visitante pulsa «Comentar».<br>4.2. El sistema muestra un cuadro de texto.<br>4.3. El visitante escribe el comentario y confirma.<br>4.4. El sistema guarda el comentario y lo publica al momento en el tema. |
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
| **Flujo alternativo:** | 2.A. No hay noticias: el sistema muestra el listado vacío.<br>2.1. Desde el listado de noticias (UC-025), el gestor de contenidos pulsa «Publicar noticia».<br>2.2. El sistema muestra un formulario con: título, texto, imágenes e idioma.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra noticia con el mismo título.<br>2.5. El sistema guarda la noticia y la publica en el blog al momento, sin proceso de aprobación y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Modificar noticia».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y actualiza la noticia en el blog y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la noticia (UC-025), el gestor de contenidos pulsa «Retirar noticia».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.4. El sistema comprueba que la noticia está publicada.<br>6.b.5. El sistema retira del blog, junto con sus comentarios, la noticia y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay temas del foro: el sistema muestra el listado vacío.<br>2.1. Desde el listado de temas del foro (UC-029), el gestor de contenidos pulsa «Crear tema del foro».<br>2.2. El sistema muestra un formulario con: título, descripción e idioma.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro tema del foro con el mismo título.<br>2.5. El sistema guarda el tema del foro y lo publica en el foro y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Modificar tema del foro».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el tema del foro (UC-029), el gestor de contenidos pulsa «Eliminar tema del foro».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina el tema del foro y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay lugares de interés: el sistema muestra el listado vacío.<br>2.1. Desde el listado de lugares de interés (UC-034), el gestor de contenidos pulsa «Crear lugar de interés».<br>2.2. El sistema muestra un formulario con: nombre, categoría (sanitario, seguridad, administración, cultural, ocio o turístico), descripción, dirección, coordenadas y fotos.<br>2.3. El gestor de contenidos introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro lugar de interés con el mismo nombre.<br>2.5. El sistema guarda el lugar de interés y lo muestra en la sección de turismo y en el planificador como posible destino y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Modificar lugar de interés».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de contenidos cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el lugar de interés (UC-034), el gestor de contenidos pulsa «Eliminar lugar de interés».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de contenidos confirma.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina el lugar de interés y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay líneas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de líneas (UC-038), el gestor de líneas pulsa «Crear línea».<br>2.2. El sistema muestra un formulario con: número, nombre, empresa operadora, parada inicial, parada final, itinerario de paradas, recorrido en el mapa y umbrales de ventas x e y.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra línea con el mismo número.<br>2.5. El sistema comprueba que todas las paradas del itinerario existen.<br>2.6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>2.7. El sistema comprueba que no hay paradas repetidas seguidas.<br>2.8. El sistema devuelve que el itinerario es correcto.<br>2.9. El sistema guarda la línea y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Modificar línea».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema comprueba que todas las paradas del itinerario existen.<br>6.a.6. El sistema comprueba que la primera y la última parada coinciden con la parada inicial y la final.<br>6.a.7. El sistema comprueba que no hay paradas repetidas seguidas.<br>6.a.8. El sistema devuelve que el itinerario es correcto.<br>6.a.9. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la línea (UC-038), el gestor de líneas pulsa «Eliminar línea».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba si la línea tiene horarios o ventas registradas.<br>6.b.5. El sistema elimina la línea y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otra línea con ese dato: el sistema lo indica. |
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
| **Flujo alternativo:** | 3.A. El gestor de líneas cancela: el sistema no guarda los cambios.<br>3.1. El gestor de líneas abre los umbrales de ventas de la línea.<br>3.2. El sistema muestra los valores actuales de x e y y la media de billetes vendidos de los últimos días.<br>3.3. El gestor de líneas introduce los nuevos valores y confirma.<br>3.4. El sistema comprueba que x es menor que y.<br>3.5. El sistema guarda los umbrales, que se usan desde el siguiente cálculo diario.<br>4.A. Algún dato no es correcto: el sistema lo indica y permite corregirlo. |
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
| **Flujo alternativo:** | 2.A. No hay paradas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de paradas (UC-044), el gestor de líneas pulsa «Crear parada».<br>2.2. El sistema muestra un formulario con: código, nombre, dirección postal, municipio, coordenadas y fotos.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra parada con el mismo código.<br>2.5. El sistema guarda la parada y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Modificar parada».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la parada (UC-044), el gestor de líneas pulsa «Eliminar parada».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que la parada no forma parte del itinerario de ninguna línea.<br>6.b.5. El sistema elimina la parada y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay horarios: el sistema muestra el listado vacío.<br>2.1. Desde el listado de horarios (UC-048), el gestor de líneas pulsa «Crear horario».<br>2.2. El sistema muestra un formulario con: línea, tipo de día (laborable, sábado o festivo), periodo de vigencia y expediciones, cada una con su hora de inicio y las horas planificadas de paso por cada parada.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro horario con la misma línea, tipo de día y periodo.<br>2.5. El sistema guarda el horario y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Modificar horario».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y publica en el portal un aviso de cambio de horario y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el horario (UC-048), el gestor de líneas pulsa «Eliminar horario».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que el horario no está vigente hoy.<br>6.b.5. El sistema elimina el horario y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay tarifas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de tarifas (UC-052), el gestor de líneas pulsa «Crear tarifa».<br>2.2. El sistema muestra un formulario con: línea, tipo de perfil (normal, estudiante o senior), precio y fecha de inicio.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra tarifa con la misma línea, tipo de perfil y fecha de inicio.<br>2.5. El sistema guarda la tarifa y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Modificar tarifa».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la tarifa (UC-052), el gestor de líneas pulsa «Eliminar tarifa».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que la tarifa no es la única vigente para esa línea y perfil.<br>6.b.5. El sistema elimina la tarifa y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay bonos y descuentos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de bonos y descuentos (UC-056), el gestor de líneas pulsa «Crear bono».<br>2.2. El sistema muestra un formulario con: nombre, descripción, tipos de perfil a los que se aplica, precio o descuento y vigencia.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro bono con el mismo nombre.<br>2.5. El sistema guarda el bono y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Modificar bono».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el bono (UC-056), el gestor de líneas pulsa «Eliminar bono».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina el bono y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay vehículos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de vehículos (UC-060), el gestor de líneas pulsa «Crear vehículo».<br>2.2. El sistema muestra un formulario con: matrícula, número de flota, empresa operadora, identificador del GPS, capacidad y si está adaptado a personas con movilidad reducida.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro vehículo con la misma matrícula.<br>2.5. El sistema guarda el vehículo y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Modificar vehículo».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el vehículo (UC-060), el gestor de líneas pulsa «Eliminar vehículo».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que el vehículo no está prestando servicio hoy.<br>6.b.5. El sistema elimina el vehículo y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 2.A. No hay alarmas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de alarmas (UC-064), el gestor de líneas pulsa «Crear alarma».<br>2.2. El sistema muestra un formulario con: nombre, condición (variable, comparación y valor; por ejemplo, retraso de más de N minutos en una parada), líneas a las que se aplica y si genera un aviso.<br>2.3. El gestor de líneas introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra alarma con el mismo nombre.<br>2.5. El sistema guarda la alarma, que el sistema empieza a evaluar con los datos de la explotación (UC-074) y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Modificar alarma».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El gestor de líneas cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la alarma (UC-064), el gestor de líneas pulsa «Eliminar alarma».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El gestor de líneas confirma.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema elimina la alarma y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 3.A. Falta el tipo o la descripción: el sistema lo indica.<br>3.1. El sistema marca como cancelada la expedición o la línea afectada.<br>3.2. El sistema cambia el estado del servicio a «cancelado».<br>3.3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>3.4. El sistema publica el aviso en el portal.<br>3.5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>3.6. El sistema envía el texto del aviso al proveedor de SMS.<br>3.7. El proveedor de SMS confirma el envío.<br>3.8. El sistema registra la fecha y el número de mensajes enviados.<br>3.9. El planificador de rutas deja de usar la línea mientras dure la cancelación. |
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
| **Flujo alternativo:** | 1.A. La incidencia solo afecta a una parte del recorrido: el sistema cancela solo las paradas de ese tramo. |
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
| **Flujo alternativo:** | 3.A. La alarma está configurada para no enviar SMS: el sistema solo publica el aviso en el portal. |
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
| **Flujo alternativo:** | 1.A. El identificador no corresponde a ningún vehículo: el sistema descarta los datos y lo registra.<br>1.B. No llegan datos de un vehículo durante un tiempo: el sistema lo marca como «sin señal». |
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
| **Flujo alternativo:** | 3.A. El desfase supera los 4 minutos: el sistema registra un retraso y lo muestra en el mapa.<br>4.1. El sistema registra la activación con la alarma, la línea, el vehículo y la hora.<br>4.2. El sistema la muestra en el panel de monitorización del gestor de líneas con aviso visual y acústico.<br>4.3. El sistema crea el aviso con las líneas y paradas afectadas, el motivo y la hora.<br>4.4. El sistema publica el aviso en el portal.<br>4.5. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>4.6. El sistema envía el texto del aviso al proveedor de SMS.<br>4.7. El proveedor de SMS confirma el envío.<br>4.8. El sistema registra la fecha y el número de mensajes enviados. |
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
| **Flujo alternativo:** | 1.A. La misma alarma ya está activa para esa expedición: el sistema no la repite y actualiza la hora. |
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
| **Flujo alternativo:** | 2.A. No hay avisos: el sistema muestra el listado vacío.<br>2.1. Desde el listado de avisos (UC-077), el superadministrador pulsa «Publicar aviso».<br>2.2. El sistema muestra un formulario con: título, texto, líneas y paradas afectadas, vigencia y si se envía por SMS.<br>2.3. El superadministrador introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otro aviso con el mismo título.<br>2.5. El sistema guarda el aviso y lo publica en el portal al momento y muestra un mensaje de confirmación.<br>4.A. Ninguno coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Modificar aviso».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El superadministrador cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de el aviso (UC-077), el superadministrador pulsa «Retirar aviso».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El superadministrador confirma.<br>6.b.4. El sistema comprueba que se puede quitar.<br>6.b.5. El sistema retira del portal el aviso y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 3.A. El superadministrador cancela: el sistema no guarda nada.<br>4.A. Falta un dato obligatorio o un dato no tiene el formato correcto: el sistema lo indica y permite corregirlo.<br>4.B. Ya existe otro aviso con ese dato: el sistema lo indica.<br>5.1. El sistema obtiene los teléfonos asociados a las tarjetas activas cuyos titulares dieron su consentimiento.<br>5.2. El sistema envía el texto del aviso al proveedor de SMS.<br>5.3. El proveedor de SMS confirma el envío.<br>5.4. El sistema registra la fecha y el número de mensajes enviados. |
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
| **Flujo alternativo:** | 2.A. No hay tarjetas: el sistema muestra el listado vacío.<br>2.1. Desde el listado de tarjetas (UC-081), el personal de punto de venta pulsa «Dar de alta tarjeta».<br>2.2. El sistema muestra un formulario con: número, titular, teléfono para avisos por SMS (con su consentimiento), tipo de perfil (normal, estudiante o senior) y saldo.<br>2.3. El personal de punto de venta introduce los datos y confirma.<br>2.4. El sistema comprueba que están los datos obligatorios y que no existe otra tarjeta con el mismo número.<br>2.5. El sistema guarda la tarjeta y muestra un mensaje de confirmación.<br>4.A. Ninguna coincide con el filtro: el sistema lo indica.<br>6.a.1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Modificar datos de la tarjeta».<br>6.a.2. El sistema muestra el formulario con los datos actuales.<br>6.a.3. El personal de punto de venta cambia los datos y confirma.<br>6.a.4. El sistema comprueba que los datos son correctos.<br>6.a.5. El sistema guarda los cambios y muestra un mensaje de confirmación.<br>6.b.1. Desde el detalle de la tarjeta (UC-081), el personal de punto de venta pulsa «Dar de baja tarjeta».<br>6.b.2. El sistema pide confirmación e indica las consecuencias.<br>6.b.3. El personal de punto de venta confirma.<br>6.b.4. El sistema comprueba si la tarjeta tiene saldo.<br>6.b.5. El sistema da de baja la tarjeta y muestra un mensaje de confirmación. |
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
| **Flujo alternativo:** | 6.A. El total de una línea está incompleto: el sistema lo marca para que el controlador lo tenga en cuenta.<br>7.A. El controlador no sigue lo que indican los umbrales: el sistema le pide el motivo y lo guarda. |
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
| **Flujo alternativo:** | 3.1. El gestor de líneas indica la nueva hora de inicio o de fin del servicio.<br>3.2. El sistema propone las expediciones nuevas con la misma frecuencia.<br>3.3. El gestor de líneas las revisa y confirma.<br>3.4. El sistema añade las expediciones al horario.<br>4.A. El horario no es coherente: el sistema lo indica y no guarda. |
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
| **Flujo alternativo:** | 4.a.1. El sistema genera el aviso con el vehículo, la cochera y el nivel de combustible.<br>4.a.2. El sistema envía el aviso a Repsol.<br>4.a.3. Repsol acusa recibo.<br>4.a.4. El sistema registra la hora del aviso y la muestra al técnico de cocheras.<br>4.b.1. El sistema genera la solicitud con el vehículo, la cochera y las características del neumático.<br>4.b.2. El sistema pide el neumático a Michelin.<br>4.b.3. El sistema avisa al mecánico para que acuda a la cochera.<br>4.b.4. El sistema registra la solicitud como pendiente de la llegada del neumático y del mecánico.<br>4.A. Ocurren las dos cosas: se ejecutan los dos casos de uso y el vehículo queda no apto hasta que se resuelvan. |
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
| **Flujo alternativo:** | 2.A. No hay revisiones: el sistema lo indica.<br>4.1. Desde el detalle de la revisión (UC-098), el técnico de cocheras pulsa «Modificar».<br>4.2. El sistema muestra los datos actuales.<br>4.3. El técnico de cocheras los corrige y confirma.<br>4.4. El sistema guarda los cambios y vuelve a comparar el combustible y los neumáticos. |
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
