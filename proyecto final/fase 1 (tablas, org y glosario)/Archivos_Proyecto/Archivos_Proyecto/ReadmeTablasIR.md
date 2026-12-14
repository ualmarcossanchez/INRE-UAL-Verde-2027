# Requisitos de información — Portal de transporte de Gran Canaria

Tablas de requisitos de información del proyecto de *Ingeniería de Requisitos* (Universidad de Almería), grupo **INRE-UAL-Verde-2027**. Hay una tabla por cada entidad del diagrama Entidad-Relación del proyecto de Visual Paradigm (`Diagrama clases project.vpp`, diagrama `esquema_proyecto`), siguiendo la plantilla usada en los supuestos de lab1.

Las fuentes se citan así:
- **Pliego**: pliego de condiciones técnicas del SIIT y el SMET, con la página (por ejemplo, *Pliego, pág. 8*).
- **Entrevista**: resultados de la entrevista con el cliente del 30/11/2026, con el apartado (por ejemplo, *Entrevista, apdo. 3.4*).

Los casos de uso se citan con su código actual (UC-001 a UC-103), el de las tablas de casos de uso del proyecto (`tablas_casos_de_uso_v3.md`).

## Diagrama Entidad-Relación

![Diagrama Entidad-Relación](DB_proyecto.png)

## Índice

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

---

## Usuarios y roles

#### INF-001 — USUARIO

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

#### INF-002 — ROL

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

#### INF-003 — USUARIO_ROL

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

---

## Red de transporte

#### INF-004 — OPERADOR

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

#### INF-005 — LINEA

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

#### INF-006 — PARADA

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

#### INF-007 — ITINERARIO_PARADA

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

#### INF-008 — HORARIO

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

#### INF-009 — PASO_PLANIFICADO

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

---

## Tarjetas, tarifas y ventas

#### INF-010 — TIPO_TARJETA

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

#### INF-011 — TARIFA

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

#### INF-012 — TARJETA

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

#### INF-013 — VENTA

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

#### INF-014 — AJUSTE_FRECUENCIA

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

#### INF-035 — BONO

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

#### INF-036 — BONO_TIPO_TARJETA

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

---

## Explotación (SMET)

#### INF-015 — COCHERA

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

#### INF-016 — VEHICULO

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

#### INF-017 — REGISTRO_PASO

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

#### INF-018 — AVISO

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

#### INF-019 — AVISO_LINEA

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

#### INF-020 — INCIDENCIA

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

#### INF-031 — ALARMA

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

#### INF-032 — ALARMA_LINEA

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

#### INF-033 — ACTIVACION_ALARMA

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

#### INF-034 — ENVIO_SMS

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

---

## Mantenimiento en cocheras

#### INF-021 — REVISION_VEHICULO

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

#### INF-022 — PROVEEDOR_EXTERNO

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

#### INF-023 — SOLICITUD_PROVEEDOR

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

---

## Contenidos

#### INF-024 — NOTICIA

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

#### INF-025 — FORO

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

#### INF-026 — TEMA_FORO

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

#### INF-027 — COMENTARIO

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

#### INF-028 — CONSULTA_ORIGEN_DESTINO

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

#### INF-029 — LUGAR_INTERES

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

#### INF-030 — VISITA_CONTENIDO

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

---

## Configuración

#### INF-037 — CONFIGURACION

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
