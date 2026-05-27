# 04 — Faceted Search

La búsqueda facetada permite filtrar resultados combinando múltiples criterios al mismo tiempo, similar a los filtros de un sitio de e-commerce (precio + marca + categoría).

---

## Desde OpenSearch Dashboards (Discover)

1. Menú izquierdo → **Discover**
2. Verificar que el índice seleccionado sea `opensearch_dashboards_sample_data_logs`

### Filtro 1 — Solo errores 404

Clic en **+ Add filter**:
- Field: `response.keyword`
- Operator: `is`
- Value: `404`
- Clic en **Save**

### Filtro 2 — Solo tráfico desde Estados Unidos

Clic en **+ Add filter**:
- Field: `geo.dest`
- Operator: `is`
- Value: `US`
- Clic en **Save**

### Resultado combinado

Con los dos filtros activos se ven únicamente los logs con error 404 provenientes de Estados Unidos. Esto es faceted search: múltiples facetas aplicadas simultáneamente que se combinan con lógica AND.

Los filtros se pueden activar y desactivar individualmente haciendo clic en el toggle de cada uno, lo que permite comparar los resultados con y sin cada filtro.

---

## Desde Dev Tools (query DSL)

El mismo resultado se puede lograr directamente en el motor de búsqueda usando la API REST.

### Filtro simple por código de respuesta

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "query": {
    "term": {
      "response.keyword": "404"
    }
  }
}
```

### Filtro combinado (respuesta 404 Y país US)

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "response.keyword": "404" } },
        { "term": { "geo.dest.keyword": "US" } }
      ]
    }
  }
}
```

### Faceted search con agregaciones

Las agregaciones permiten agrupar y contar documentos por categorías, que es la base del faceted search a nivel de API.

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "por_respuesta": {
      "terms": {
        "field": "response.keyword"
      }
    },
    "por_pais": {
      "terms": {
        "field": "geo.dest.keyword",
        "size": 10
      }
    },
    "por_host": {
      "terms": {
        "field": "host.keyword"
      }
    }
  }
}
```

**Qué devuelve:** el conteo de documentos agrupado por código de respuesta, por país de destino y por host, todo en una sola consulta. Cada grupo es una faceta.

### Ejemplo de respuesta

```json
{
  "aggregations": {
    "por_respuesta": {
      "buckets": [
        { "key": "200", "doc_count": 12891 },
        { "key": "404", "doc_count": 801 },
        { "key": "503", "doc_count": 382 }
      ]
    },
    "por_pais": {
      "buckets": [
        { "key": "CN", "doc_count": 3285 },
        { "key": "US", "doc_count": 2714 },
        { "key": "IN", "doc_count": 1847 }
      ]
    }
  }
}
```
