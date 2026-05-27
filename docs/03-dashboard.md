# 03 — Dashboard y visualizaciones

Todas las visualizaciones se crearon desde **Visualize** en OpenSearch Dashboards usando el índice `opensearch_dashboards_sample_data_logs`.

---

## Visualización 1 — Respuestas HTTP (gráfico de barras)

Muestra la distribución de códigos de respuesta HTTP (200, 404, 503, etc.) en los logs.

**Pasos:**
1. Visualize → Create visualization → **Bar**
2. Seleccionar índice `opensearch_dashboards_sample_data_logs`
3. En el panel derecho:
   - **Metrics** → Y-Axis → Aggregation: `Count`
   - **Buckets** → X-Axis → Aggregation: `Terms` → Field: `response.keyword`
4. Clic en **Update**
5. Guardar como `Respuestas HTTP`

**Qué muestra:** cuántos logs hay por cada código de respuesta HTTP. Permite identificar rápidamente qué porcentaje del tráfico son errores.

---

## Visualización 2 — Total de visitas (métrica)

Muestra el número total de registros de log en el rango de fechas seleccionado.

**Pasos:**
1. Visualize → Create visualization → **Metric**
2. Seleccionar índice `opensearch_dashboards_sample_data_logs`
3. En el panel derecho:
   - **Metrics** → Metric → Aggregation: `Count`
4. Clic en **Update**
5. Guardar como `Total de visitas`

**Qué muestra:** el conteo total de peticiones recibidas, útil como KPI principal del dashboard.

---

## Visualización 3 — Tráfico en el tiempo (gráfico de líneas)

Muestra la evolución del volumen de tráfico a lo largo del tiempo.

**Pasos:**
1. Visualize → Create visualization → **Line**
2. Seleccionar índice `opensearch_dashboards_sample_data_logs`
3. En el panel derecho:
   - **Metrics** → Y-Axis → Aggregation: `Count`
   - **Buckets** → X-Axis → Aggregation: `Date Histogram` → Field: `timestamp` → Interval: `Auto`
4. Clic en **Update**
5. Guardar como `Tráfico en el tiempo`

**Qué muestra:** picos y valles de tráfico en el tiempo, útil para detectar patrones o anomalías.

---

## Creación del dashboard

1. Menú izquierdo → **Dashboard** → **Create dashboard**
2. Clic en **Add**
3. Agregar las tres visualizaciones:
   - `Respuestas HTTP`
   - `Total de visitas`
   - `Tráfico en el tiempo`
4. Ajustar el tamaño de cada panel arrastrando desde la esquina inferior derecha
5. Guardar como `Dashboard de Logs - Taller OpenSearch`

---

## Resultado

El dashboard combina las tres visualizaciones en una sola pantalla, permitiendo tener una vista general del comportamiento del servidor web de un vistazo.
