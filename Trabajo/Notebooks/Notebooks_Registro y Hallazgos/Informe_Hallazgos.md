# Informe de hallazgos, hipótesis, insights, conclusiones y recomendaciones

**Gestión de flota vehicular y eficiencia operativa** · Enero 2023 – junio 2026 · 180 vehículos, 5 bases

**Cómo leer las cifras.** Comparo siempre **enero–junio de cada año** (2026 llega hasta junio) y los costos están en **pesos de junio 2026**, con un factor interno de la empresa que no es un índice oficial.

---

## 1. La pregunta

**¿Por qué los costos crecen más rápido que la actividad y qué afecta la eficiencia de la flota?**

| Enero–junio | 2023 | 2026 | Variación |
|---|---|---|---|
| Viajes | 12.005 | 17.655 | +47,1 % |
| Kilómetros | 1,07 millones | 1,80 millones | +68,9 % |
| Toneladas transportadas | 50.318 | 61.102 | +21,4 % |
| Servicios | 14.096 | 19.208 | +36,3 % |
| **Gasto real** (millones de $) | 772,7 | 1.496,5 | **+93,7 %** |

La flota hace más, pero el gasto casi se duplica. Los kilómetros crecen mucho más que las toneladas: se recorre más para transportar relativamente menos.

---

## 2. Hallazgos

Un hallazgo es un hecho que muestran los datos.

**H1. El combustible explica el 85,3 % del aumento del gasto.** Pasó de 53,7 % a 69,0 % del gasto total. Detrás hay dos efectos: se cargaron **74 % más litros** y el litro cuesta **43 % más** a precios constantes ($1.806 → $2.577).

**H2. Cada vehículo no consume más.** Los litros cada 100 km se mantienen en 22,3 → 22,1. El combustible pesa más porque se recorren más km y porque el litro es más caro.

**H3. Operar cada kilómetro sale más caro:** de $725 a $831 por km (+14,6 %).

**H4. Más viajes van vacíos y menos llenos.** Los viajes sin carga pasan de 16,0 % a 22,4 %. La ocupación de la capacidad baja de 73,7 % a 67,1 %.

**H5. Cae la disponibilidad.** De 94,6 % a 89,2 % de las horas programadas. Las horas fuera de servicio pasan de 8.466 a 24.138.

**H6. Se duplican las entregas fuera de plazo:** de 7,1 % a 14,5 %.

**H7. Más entregas con incidencia, y más demoras cuando la hay.** Entregas con incidencia: 16,7 % → 23,0 %. De esas, llegan tarde 42,2 % → 63,1 %.

**H8. Las demoras se concentran en recorridos regionales:** 14,3 % tarde, contra 6,2 % en distribución urbana (todo el período).

**H9. El gasto en mantenimiento no acompaña el crecimiento.** El gasto en preventivo queda prácticamente igual (155,7 → 157,3 millones) y baja de 20,1 % a 10,5 % del gasto. La reparación correctiva sube de 118,8 a 176,4 millones (+48 %). Las órdenes correctivas pasan de 139 a 201.

**H10. El mantenimiento preventivo se cumple peor.** En fecha o antes: 58,4 % → 51,0 %. Atrasos de más de 7 días: 3,1 % → 7,9 %. Hay **134 pendientes vencidos** al 30/06/2026.

**H11. Los pesados son los más caros de operar.** Costo por km (todo el período): pesados $987, medianos $812, utilitarios $589. En los pesados el combustible es el 77,1 % del gasto.

**H12. Hay unidades que se alejan de lo esperable.** VEH0140 cuesta $1.049 por km contra $812 del promedio de los medianos (+29,2 %) y consume 5,6 litros cada 100 km más que su categoría. También se destacan VEH0086 y VEH0175.

**H13. Peajes y rubros chicos crecen.** Los peajes suben de 49,9 a 82,5 millones, pero explican solo el 4,5 % del aumento.

---

## 3. Insights

Un insight es lo que esos hechos significan juntos.

1. **El problema no es "manejar peor", es hacer más kilómetros con menos provecho.** Como el consumo por 100 km no cambia, ahorrar combustible pasa por recorrer menos kilómetros inútiles, no por cambiar cómo se maneja.
2. **Cada kilómetro rinde menos.** Más km, más viajes vacíos y menos ocupación: la flota crece en movimiento, no en carga útil.
3. **Una parte del costo es externa.** Una parte importante del aumento del combustible viene del precio del litro (+43 %), que la empresa no controla. La parte controlable es el volumen: cuántos km y cuántos vacíos.
4. **Se está gastando más en arreglar que en prevenir.** Con 69 % más km y el preventivo plano, el resultado visible es más correctivos, menos disponibilidad y más entregas tarde.
5. **Los problemas se encadenan.** Menos disponibilidad, más incidencias y más demoras se mueven juntos. La conexión entre ellos es una hipótesis, no una prueba.
6. **El problema no está repartido parejo.** Hay categorías (pesados), tipos de recorrido (regional) y unidades puntuales (VEH0140, VEH0086, VEH0175) que concentran el problema. Eso permite actuar con foco.

---

## 4. Hipótesis

No están demostradas: son explicaciones posibles que habría que comprobar.

| # | Hipótesis | En qué se apoya | Cómo comprobarla |
|---|---|---|---|
| 1 | Los viajes vacíos aumentan por reposicionamiento de unidades o por rutas de retorno sin carga. | Sube el % sin carga y los km crecen más que los viajes. | Ver cuántos viajes sin carga son retornos a base. |
| 2 | Un preventivo más atrasado produce más fallas y más tiempo fuera de servicio. | Preventivo cumple peor, y suben correctivos y horas fuera de servicio. | Comparar disponibilidad y reparaciones de unidades con y sin preventivo al día. |
| 3 | Las horas fuera de servicio se deben a reparaciones o esperas de repuestos. | En pesados, más reparaciones se asocian a menos disponibilidad (correlación -0,84). | Pedir el motivo de cada parada: hoy no tiene orden de trabajo asociada. |
| 4 | Las demoras regionales se deben a la distancia y a la falta de margen en los plazos prometidos. | 14,3 % tarde en regional contra 6,2 % urbano. | Revisar cómo se fija la fecha comprometida. |
| 5 | Las incidencias son en parte consecuencia de la demora. | Se registran a la misma hora que la entrega (99,9 %). | Registrar la incidencia cuando ocurre, con su causa. |
| 6 | Los pesados concentran el costo por su mayor consumo y recorrido. | Mayor costo por km y 77,1 % de gasto en combustible. | Comparar con consumos de referencia de fábrica. |

---

## 5. Conclusiones

1. El gasto real sube **93,7 %** y la actividad entre **21 % y 69 %**, según qué se mida. Los costos crecen más rápido que la actividad.
2. **El combustible explica el 85 % del aumento**, por más litros (acompañando los km) y un litro más caro. No por mayor consumo por vehículo.
3. **La flota es menos eficiente:** más viajes vacíos, menor ocupación y menor disponibilidad.
4. **El servicio al cliente empeora:** las entregas fuera de plazo se duplican, sobre todo en recorridos regionales.
5. **El mantenimiento preventivo se descuida** mientras crece la reparación correctiva. Es la pista más fuerte para explicar la caída de disponibilidad, aunque falta confirmarlo.
6. **El problema está concentrado:** en pesados, en recorridos regionales y en unas pocas unidades.
7. **Los datos tienen límites:** sin motivo de las paradas, sin causa de las incidencias y con un factor de ajuste interno, no se puede afirmar causalidad.

---

## 6. Recomendaciones

| Prioridad | Recomendación | Qué ataca | Indicador para seguirla |
|---|---|---|---|
| **Alta** | Revisar por qué hay más viajes sin carga y planificar retornos con carga o consolidar rutas. | H4, H1 | % de viajes sin carga; ocupación. |
| **Alta** | Regularizar los **134 preventivos vencidos** y fijar un plazo máximo de atraso. | H10, H5 | % de preventivo en fecha; pendientes vencidos. |
| **Alta** | Registrar el **motivo de cada hora fuera de servicio** y vincularlo con una orden de trabajo. | H5 | % de horas fuera de servicio con motivo. |
| **Media** | Revisar las unidades **VEH0140, VEH0086 y VEH0175** (costo por km y consumo). | H12 | Costo por km y litros cada 100 km de cada una. |
| **Media** | Revisar cómo se define la fecha de entrega comprometida en recorridos regionales. | H8 | % de entregas fuera de plazo en regional. |
| **Media** | Registrar las incidencias en el momento que ocurren y con su causa. | H7 | % de incidencias con causa registrada. |
| **Media** | Evaluar compras de combustible y contratos con proveedores, dado que el precio del litro sube 43 %. | H1 | Precio real del litro. |
| **Baja** | Pedir consumos de referencia de fábrica por modelo para evaluar los pesados. | H11 | Consumo contra referencia. |
| **Baja** | Corregir fechas con día y mes invertidos y unificar el criterio de datos. | Calidad de datos | Registros corregidos. |

**Seguimiento propuesto:** actualizar el tablero cada mes y mirar cuatro números: costo por km, % de viajes sin carga, disponibilidad y % de entregas fuera de plazo.

---

## 7. Límites de este análisis

- Los costos están a pesos de junio 2026 con un **factor interno**, no un índice oficial.
- Las incidencias no prueban la causa de la demora.
- Las horas fuera de servicio no tienen motivo registrado.
- El corte de 7 días para el preventivo es **un criterio propio**: el manual no define tolerancia.
- Algunas fechas parecen tener día y mes invertidos y no fueron corregidas.
- Que dos cosas se muevan juntas no significa que una cause la otra.
