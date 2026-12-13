# Proyecto integrador · Gestión de flota vehicular
## Notebook 01 · Limpieza y normalización carpeta: 01_MAESTROS
Objetivo: dejar cada tabla lista para analizar sin modificar los datos originales.
Regla: Trabajo/ es de solo lectura; todo lo limpio se guarda en data_procesados/.

## A- Tabla VEHICULOS 
se le realizo el control de : nulos,duplicado,formatos,unicos,espacios.

## B- Tabla TALLERES 
se le realizo el control de : nulos,duplicado,formatos,unicos,espacios.

## - Tabla PARAMETROS_MATENIMIENTOS 
NO ES UNA TABLA DE REGISTROS

## C - Tabla INDICES_ACTUALIZACION
se le realizo el control de : nulos,duplicado,formatos,unicos,espacios, ENCONTRANDO una anomalia en el periodo 2023-03.

## D- Tabla CONDUCTORES 
se le realizo el control de : nulos,duplicado,formatos,unicos,espacios.

## E- Tabla CLIENTES
se le realizo el control de : nulos,duplicado,formatos,unicos,espacios.

# CARPETA 01_MAESTROS  
Empecé limpiando los 7 archivos de esta carpeta porque son la base para después poder filtrar y cruzar toda la operación en Power BI. Por suerte, los listados principales (vehiculos, conductores, clientes, talleres e indices_actualizacion) estaban muy prolijos, sin datos vacíos ni códigos repetidos.
Lo que hice:
• Prolijidad en textos y fechas: Le saqué los espacios de más a todos los textos y columnas, y pasé las fechas (como fecha_incorporacion) a formato fecha real para poder calcular antigüedades. Dejé las tablas enteras sin dividirlas porque así rinden mejor en Power BI.
• Los dos JSON: A bases_operativas.json lo convertí en tabla plana para tener el listado de las 5 bases listo para exportar. A parametros_mantenimiento.json no lo exporté como tabla porque no son datos para cruzar, sino las reglas de trabajo de la empresa (horarios y topes de kilómetros para el servicie), así que lo dejé cargado como diccionario en Python para usarlo directo en mis cálculos.

# CARPETA: 02_SERVICIOS_VIAJES:

## A- Tabla Incidencias operativas
• Fechas mezcladas: Al pasar fecha_incidencia a formato fecha, saltaron 79 nulos porque venían escritas con distintos formatos. Volví a cargar el archivo y usé format="mixed" en pd.to_datetime() asistido con AI cuando me estanco en algun punto, logrando recuperar las 79 fechas sin perder datos.
• Textos y nulos: Limpié los espacios extra y completé los pocos vacíos en tipo_incidencia, descripcion y estado con "No Especificado" . Dejé vacíos los 50 nulos de id_entrega porque corresponden a incidencias generales del viaje y no a una entrega puntual.

## B - Tabla sevicios_comerciales

Limpié esta tabla porque me sirve para medir cuánto creció la demanda real de los clientes y compararla contra los gastos. Al revisarla, no tenía registros repetidos, así que me enfoqué en ordenar los formatos y los espacios en blanco:
• Fechas y textos: Pasé fecha_solicitud y fecha_compromiso a formato fecha real usando format="mixed" para asegurarme de no perder ningún registro, y limpié los espacios de más en todas las columnas.
• Unificación de textos (destino, origen, estado, tipo_carga): Detecté inconsistencias en la escritura (palabras mezcladas entre minúsculas, mayúsculas y con o sin mayúscula inicial, especialmente en origen y destino). Estandaricé todo con .str.title() para que Power BI no divida una misma ciudad o categoría en dos grupos distintos.
• Manejo de nulos: Completé los textos vacíos (origen, destino, estado y tipo_carga) con "No Especificado" para poder filtrarlos sin problemas en Power BI. En cambio, dejé vacíos los 70 nulos de peso_solicitado_kg (sin poner ceros) para no bajar de forma falsa el promedio de carga por servicio, y mantuve los nulos de id_cliente e id_base_responsable como NaN para no alterar los cruces con las tablas maestras.

## C Tabla Servicios_viajes

Revisé esta tabla puente porque es la que me permite conectar cada pedido comercial con el viaje real en el que se transportó. Al auditarla, encontré 0 filas duplicadas y todas las claves de relación (id_relacion, id_servicio, id_viaje) completas, así que solo tuve que limpiar espacios extra en los textos y decidir qué hacer con los 808 valores vacíos de peso_asignado_kg. Opté por dejarlos como nulos (NaN) y no rellenarlos con cero para no falsear el cálculo promedio de carga transportada por viaje.

## D Tabla viajes

Limpié esta tabla para poder medir los kilómetros reales y qué tan cargados van los camiones. Al revisar los más de 101 mil registros, acomodé tres cosas:
• Fechas y horarios: Pasé las columnas de salida y llegada (previstas y reales) a formato fecha y hora usando format="mixed", y confirmé que no se perdiera ningún dato (0 nulos).
• Ciudades desparejas: Vi que origen y destino tenían ciudades escritas distinto (mayúsculas, minúsculas y espacios de más). normalize y saqué espacios sobrantes en todos los textos para que Power BI no divida una misma ciudad en dos.
• Datos vacíos: Como faltaban muy pocos datos, puse "NO ESPECIFICADO" en los textos vacíos. Dejé vacíos  los nulos de id_conductor e id_base_origen para no romper las relaciones con las tablas maestras en Power BI, y tampoco toqué los números vacíos de kilómetros y carga para no falsear los promedios.

## E Tabla entregas

Para cerrar esta carpeta limpié entregas.csv, clave para ver si entregamos a tiempo y con la carga completa. No tenía filas repetidas ni claves vacías, así que acomodé 2cosas:
• Fechas y textos: Pasé fecha_compromiso y fecha_entrega a formato fecha real (format="mixed"), y normalicé destino, estado y en_plazo sacando espacios de más y normalizando para unificar los nombres de las ciudades.
• Nulos: Puse "NO ESPECIFICADO" en los textos vacíos, pero dejé como NaN los pocos nulos de peso_previsto y peso_entregado (sin poner texto ni ceros) para no romper el formato numérico ni falsear los promedios de carga.

# CARPETA 02_SERVICIOS_VIAJES CONCLUSION:
Con esto ya tengo lista toda la parte comercial y de viajes para poder cruzarla en Power BI. En general las cinco tablas venían sin datos repetidos, así que mi trabajo estuvo en emprolijarlas:
• Fechas y textos: Unifiqué todas las fechas usando format="mixed" para no perder registros y normalize quite espacios extra los textos como origen y destino, que venían escritos muy desparejos.
• Datos vacíos: Completé los textos faltantes con "No Especificado", pero dejé vacíos (NaN) los números (kilómetros y kilos) y los códigos opcionales para no falsear los promedios ni romper las relaciones entre tablas.

# CARPETA 03_COMBUSTIBLE_ODOMETRO
## tabla: carga_combustible
• Fechas y normalización de textos e IDs: Pasé fecha_carga a formato fecha real (format="mixed") sin perder registros. Además, normalicé las palabras escritas con mezcla de mayúsculas y minúsculas y saqué los espacios de más, tanto en los textos (tipo_combustible, tipo_carga) como en los códigos ID (id_carga, id_vehiculo, id_proveedor), para asegurar que Power BI cruce bien todos los datos sin dejar registros huérfanos.
• Datos vacíos: Rellené los pocos textos faltantes (tipo_combustible y tipo_carga) con "NO ESPECIFICADO" para poder filtrarlos. En cambio, dejé vacíos (NaN) los números faltantes (litros, precios, importes y odómetro) para no falsear los promedios de consumo, y tampoco toqué los nulos de id_proveedor para no romper las relaciones entre tablas.

## tabla: lecturas_odometro
Seguí con esta tabla porque me permite reconstruir los kilómetros reales que hace cada camión y cruzarlos contra los litros cargados. Como no tenía duplicados y los códigos principales (id_lectura, id_vehiculo) y la fecha venían completos, acomodé lo siguiente:
• Fechas y normalización: Pasé fecha_lectura a formato fecha real usando format="mixed" sin perder ningún dato, y normalicé tanto los textos (origen_lectura) como los códigos ID pasando todo a mayúsculas y quitando espacios extra para asegurar buenos cruces en Power BI.
• Datos vacíos: Rellené los 263 vacíos de origen_lectura con "NO ESPECIFICADO" para tenerlos identificados en los filtros. En cambio, dejé vacíos (NaN) los 177 nulos de odometro_km para no romper el cálculo de kilómetros entre lecturas consecutivas, y mantuve sin tocar los 264 nulos de id_operacion_referencia porque es normal que existan controles periódicos de odómetro que no estén ligados a un viaje o taller puntual.
 
 # CARPETA 03_COMBUSTIBLE_ODOMETRO CONCLUSION:
 Con estas dos tablas (carga_combustible.csv y lecturas_odometro.csv) ya limpias, dejo lista toda la parte de control de combustible y kilometraje para llevar a Power BI. En ambos archivos seguí el mismo criterio: pasé las fechas a formato real (format="mixed") sin perder registros, normalicé en mayúsculas y sin espacios extra tanto los textos como los códigos ID para asegurar buenos cruces, y manejé los vacíos con cuidado (poniendo "NO ESPECIFICADO" solo en los textos y dejando como NaN los números y claves opcionales para no falsear los promedios de consumo ni romper las relaciones).

 # CARPETA 04_MANTENIMIENTO
 ## Tabla: detalle_ordenes_trabajo
 • Granularidad (un dato clave): Noté que un mismo id_orden aparece varias veces (una fila por cada repuesto o mano de obra cobrada). Lo dejé anotado para tener mucho cuidado de no cruzar esta tabla directo con ordenes_trabajo sin agrupar antes, así no sumo dos veces el mismo costo.
• Normalización de textos e IDs: Saqué los espacios extra y pasé todo a mayúsculas en las columnas de texto (tipo_concepto, descripcion) y en los códigos ID (id_detalle_orden, id_orden) para evitar que Power BI divida categorías iguales o deje cruces sueltos.
• Datos vacíos: Completé los textos faltantes con "NO ESPECIFICADO" para poder filtrarlos, pero dejé vacíos (NaN) los números faltantes (cantidad, importe_ars) sin poner ceros para no alterar los promedios de gasto.

## Tabla: ordenes_trabajo
Limpié esta tabla para ver las entradas reales de los camiones al taller y separar los gastamos en servicio programado frente a roturas imprevistas. No tenía filas repetidas y las fechas venían completas, así que acomodé esto:
• Fechas y textos: Pasé fecha_apertura y fecha_cierre a formato fecha real (format="mixed") sin perder datos, y unifiqué en mayúsculas y sin espacios extra tanto los textos como los códigos ID para que Power BI cruce todo bien.
• Datos vacíos: Rellené los pocos textos vacíos (tipo_orden, fallo_o_tarea, criticidad, estado) con "NO ESPECIFICADO". En cambio, dejé vacíos (NaN) los 3 nulos de odometro_ingreso_km para no falsear promedios, los 9 de id_taller y los 1.140 de id_programacion (que tienen total sentido porque son roturas imprevistas sin turno previo).

## Tabla: programacion_mantenimiento
Seguí con esta tabla porque me permite ver si los mantenimientos preventivos se están cumpliendo en tiempo y forma. No tenía filas repetidas y las claves principales (id_programacion, id_vehiculo) y la fecha venían completas, pero al revisar los nulos saltó un dato muy importante:
•# Un hallazgo clave en la planificación: Descubrí que la columna odometro_objetivo_km está 100% vacía (las 3.053 filas en nulo). Esto demuestra que la empresa hoy agenda los mantenimientos preventivos únicamente por fecha calendario (fecha_objetivo) y no está llevando un control por kilometraje recorrido.
• Fechas y normalización: Pasé fecha_objetivo a formato fecha real (format="mixed") sin perder registros, y unifiqué en mayúsculas y sin espacios extra tanto los textos (tipo_tarea, estado) como los códigos ID.
• Datos vacíos: Rellené los pocos textos vacíos (4 filas) con "NO ESPECIFICADO", pero dejé vacíos (NaN) los 140 nulos de id_orden_realizada porque justamente representan los servicios programados que nunca se ejecutaron o siguen pendientes.

# CARPETA 04_MANTENIMIENTO CONCLUSION:
Con esto dejo listas las tres tablas de taller y mantenimiento (ordenes_trabajo, detalle_ordenes_trabajo y programacion_mantenimiento). En todas unifiqué fechas, textos y códigos ID en mayúsculas para que Power BI cruce todo sin problemas, y respeté la lógica operativa en los nulos (dejando vacíos los id_programacion en roturas imprevistas y los id_orden_realizada en servicios pendientes). Además, me llevo dos alertas clave para el análisis: tener cuidado de agrupar detalle_ordenes_trabajo antes de cruzarla para no duplicar costos, y reportar que la empresa no está registrando el kilometraje objetivo al programar los servicios preventivos.

# CARPETA 05_DISPONIBILIDAD:
## Tabla: historial_estados_vehiculos
Limpié esta tabla porque me permite reconstruir la línea de tiempo de cada camión y ver cuánto tiempo estuvo operativo frente a las horas que pasó parado en el taller. Al revisar los 112.792 registros, vi que no tenía filas duplicadas y que tanto las claves principales (id_estado, id_vehiculo) como las fechas venían completas, así que acomodé esto:
• Fechas y normalización: Pasé fecha_inicio y fecha_fin a formato fecha y hora real (format="mixed") sin perder datos, y normalicé en mayúsculas y sin espacios extra tanto la columna estado como los códigos ID para asegurar buenos cruces en Power BI.
• Datos vacíos: Rellené los 410 vacíos de estado con "NO ESPECIFICADO" para poder filtrarlos sin problemas. En cambio, dejé vacíos (NaN) los 108.736 nulos de id_orden porque tienen total lógica de negocio: ese campo solo se completa en los 4.056 registros donde el vehículo entró a reparación, quedando vacío cuando el camión está disponible o viajando.

## Tabla: jornadas_operativas
Revisé esta tabla porque me indica cuántas horas programadas tiene cada camión por período para trabajar (un dato clave para calcular el porcentaje real de disponibilidad). Al auditar los 7.560 registros (que corresponden a los 180 vehículos a lo largo de 42 meses), vi que venía súper limpia:
• Sin vacíos ni duplicados: Confirmé que tenía 0 filas repetidas y 0 valores nulos en todas sus columnas.
• Fechas y prolijidad: Pasé fecha_inicio y fecha_fin a formato fecha real usando format="mixed" sin perder ningún registro, y normalicé en mayúsculas y sin espacios extra tanto periodicidad como los códigos ID (id_jornada, id_vehiculo) para asegurar buenos cruces en Power BI.

# CARPETA 05_DISPONIBILIDAD CONCLUSION:

Con historial_estados_vehiculos.csv y jornadas_operativas.csv ya limpias, dejo lista toda la parte de tiempos operativos de la flota para llevar a Power BI. En ambas tablas unifiqué fechas, textos y códigos ID en mayúsculas, y respeté la lógica operativa de los datos vacíos (dejando nulos los id_orden en historial_estados cuando el camión no está en el taller). Así ya puedo cruzar las horas programadas contra las horas reales de inmovilización por mantenimiento.

# CARPETA 06_COSTOS
## Tabla: gastos_operativos

Seguí con esta tabla porque es la más importante para responder la gran duda de la empresa: ver cómo subieron los gastos entre 2023 y 2026 y qué rubros nos están saliendo más caros. Al revisar los 90.475 registros, no había filas repetidas y las fechas venían completas, pero al auditar los códigos ID encontré un error clave:
* **Un hallazgo clave en `id_base`:** Al revisar los valores únicos de los códigos, descubrí que aparecían 10 bases distintas en vez de 5, porque varias estaban cargadas en minúscula (`bas01`, `bas02`, etc.). Pasé todos los IDs y textos a mayúsculas y les saqué espacios extra, logrando unificar las 5 bases reales para que Power BI no me deje ningún gasto suelto sin asignar.
* **Fechas y datos vacíos:** Pasé `fecha_gasto` a formato fecha real (`format="mixed"`) sin perder ningún registro para poder cruzarla después con `indices_actualizacion` y descontar la inflación. Además, completé los 242 vacíos de `categoria_costo` con `"NO ESPECIFICADO"`, pero dejé vacíos (`NaN`) los 212 `id_base` faltantes y los 151 importes vacíos (`importe_ars`) para no inventar relaciones ni bajar de forma falsa el gasto promedio.


## Tabla: referencias_costos
## CARPETA 06_COSTOS CONCLUSION;

Para terminar con toda la limpieza de datos, revisé `referencias_costos.csv`, que es la tabla puente 1 a 1 que me indica de dónde nació cada uno de los 90.475 gastos (si vino de un viaje, de una carga de combustible o de una orden de taller). Al auditarla, confirmé que venía súper prolija: tenía 0 filas repetidas y 0 valores nulos en todas sus columnas. Solo me encargué de pasar a mayúsculas y sacar espacios extra tanto en `tipo_origen` como en todos los códigos ID (`id_referencia_costo`, `id_gasto`, `id_origen`) para asegurar cruces limpios en Power BI.

Con esto doy por cerrada la carpeta  y toda la etapa de limpieza y normalización de las 6 carpetas del proyecto, dejando las tablas listas, consistentes y sin pérdida de información para empezar con los cálculos y el tablero.
