# 02 — Carga de datos de ejemplo

## 1. Abrir OpenSearch Dashboards

Abrir el navegador y navegar a:

```
http://localhost:5601
```

---

## 2. Cargar el dataset oficial de ejemplo

1. En la pantalla de inicio hacer clic en **"Add sample data"**
2. Cargar los tres datasets disponibles haciendo clic en **"Add data"** en cada uno:

| Dataset | Índice creado | Descripción |
|---|---|---|
| Sample web logs | `opensearch_dashboards_sample_data_logs` | Logs de un servidor web (principal del taller) |
| Sample eCommerce orders | `opensearch_dashboards_sample_data_ecommerce` | Pedidos de tienda online |
| Sample flight data | `opensearch_dashboards_sample_data_flights` | Datos de vuelos |

### Verificar que los datos se cargaron

Desde la terminal:

```bash
curl http://localhost:9200/opensearch_dashboards_sample_data_logs/_count
```

Respuesta esperada:

```json
{
  "count": 14074,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
```

---

## 3. Cargar un documento adicional de forma manual

El dataset adicional se cargó manualmente usando la herramienta **Dev Tools** de OpenSearch Dashboards (menú izquierdo → ícono de llave inglesa).

### Crear el índice con un documento propio

```
PUT /desarrolladores-colombia/_doc/1
{
  "nombre": "Ricardo Sandoval",
  "rol": "Full Stack Developer",
  "habilidades": ["Java", "Spring Boot", "React", "MySQL", "Docker"],
  "ciudad": "Bogotá",
  "experiencia_anos": 1,
  "nivel_ingles": "C1",
  "fecha_ingreso": "2025-01-15",
  "activo": true
}
```

### Verificar que se creó correctamente

```
GET /desarrolladores-colombia/_doc/1
```

Respuesta esperada:

```json
{
  "_index": "desarrolladores-colombia",
  "_id": "1",
  "_version": 1,
  "found": true,
  "_source": {
    "nombre": "Ricardo Sandoval",
    "rol": "Full Stack Developer",
    ...
  }
}
```

### Agregar un segundo documento al índice

```
PUT /desarrolladores-colombia/_doc/2
{
  "nombre": "Ana García",
  "rol": "Data Engineer",
  "habilidades": ["Python", "Spark", "Kafka", "PostgreSQL"],
  "ciudad": "Medellín",
  "experiencia_anos": 3,
  "nivel_ingles": "B2",
  "fecha_ingreso": "2024-03-10",
  "activo": true
}
```

### Consultar todos los documentos del índice

```
GET /desarrolladores-colombia/_search
```

---

## 4. Crear el index pattern

Antes de visualizar los datos en el dashboard, OpenSearch Dashboards necesita un index pattern que le indique qué índice usar y cuál es el campo de tiempo.

1. Ir a **Stack Management** → **Index Patterns** → **Create index pattern**
2. Nombre: `opensearch_dashboards_sample_data_logs`
3. Time field: `timestamp`
4. Guardar

> **Importante:** seleccionar `timestamp` y no `@timestamp`. El dataset de logs de ejemplo usa el campo `timestamp` como campo de tiempo principal.
