# Requisitos funcionales

| **Versión:** | 1.0 (Diciembre-2026) |
|---|---|
| **Autores:** | Javier Zúñiga Carmona |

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

## Información al viajero

#### RF-01 — Mapa en tiempo real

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

#### RF-02 — Afluencia de los vehículos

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

#### RF-03 — Información de las líneas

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

#### RF-04 — Información de las paradas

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

#### RF-05 — Consulta de tarifas y bonos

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

#### RF-06 — Consulta de avisos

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

#### RF-07 — Información turística y lugares de interés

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

## Planificador de rutas

#### RF-08 — Planificación de viajes origen-destino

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

#### RF-09 — Ordenación de los itinerarios recomendados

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

#### RF-10 — Visualización e impresión del itinerario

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

## Recarga y ventas

#### RF-11 — Recarga online de la tarjeta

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

## Blog, foro y buscador

#### RF-12 — Blog y comentarios de noticias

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

#### RF-13 — Foro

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

#### RF-14 — Buscador de contenidos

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

## Administración

#### RF-15 — Acceso del personal por roles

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

## Administración de contenidos

#### RF-16 — Gestión de noticias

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

#### RF-17 — Gestión de temas del foro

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

#### RF-18 — Retirada de comentarios inapropiados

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

#### RF-19 — Gestión de lugares de interés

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

## Red de transporte

#### RF-20 — Gestión de líneas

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

#### RF-21 — Umbrales de ventas por línea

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

#### RF-22 — Gestión de paradas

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

#### RF-23 — Gestión de horarios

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

#### RF-24 — Gestión de tarifas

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

#### RF-25 — Gestión de bonos y descuentos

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

#### RF-26 — Gestión de vehículos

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

## Explotación (SMET)

#### RF-27 — Gestión de alarmas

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

#### RF-28 — Comunicación de incidencias y cancelación del servicio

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

#### RF-29 — Consulta de incidencias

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

#### RF-30 — Seguimiento por GPS y estado del servicio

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

#### RF-31 — Activación de alarmas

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

#### RF-32 — Monitorización del cumplimiento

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

#### RF-33 — Gestión de avisos y envío por SMS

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

## Ventas y frecuencias

#### RF-34 — Gestión de tarjetas de transporte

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

#### RF-35 — Registro de billetes vendidos de forma física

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

#### RF-36 — Resumen diario de ventas y decisión de ajuste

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

#### RF-37 — Aplicación del ajuste de frecuencia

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

#### RF-38 — Histórico de ventas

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

## Mantenimiento en cocheras

#### RF-39 — Revisión diaria de los vehículos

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

#### RF-40 — Recarga de combustible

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

#### RF-41 — Cambio de neumáticos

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

#### RF-42 — Consulta y corrección de revisiones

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

#### RF-43 — Nivel mínimo de combustible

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

## Estadísticas

#### RF-44 — Estadísticas de uso del portal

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
