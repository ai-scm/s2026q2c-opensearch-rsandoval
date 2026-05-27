# 05 — Exploración de la API REST

OpenSearch expone una API REST completa en `http://localhost:9200`. Todas las consultas se pueden hacer directamente desde la terminal con `curl` o desde la herramienta **Dev Tools** en OpenSearch Dashboards.

---

## Desde la terminal (curl)

### Obtener 1 documento

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_search?size=1" | python3 -m json.tool
```

Devuelve un único documento del índice en formato JSON. Útil para explorar la estructura de los datos.

**Campos relevantes del documento:**
- `agent` — navegador o cliente que hizo la petición
- `clientip` — IP del cliente
- `response` — código de respuesta HTTP
- `host` — servidor que recibió la petición
- `timestamp` — fecha y hora del log
- `geo.dest` — país de destino del tráfico
- `bytes` — tamaño de la respuesta en bytes

---

### Contar todos los documentos

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_count" | python3 -m json.tool
```

Respuesta:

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

### Ver la estructura del índice (mapping)

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_mapping" | python3 -m json.tool
```

Devuelve todos los campos del índice con su tipo de dato (`keyword`, `text`, `date`, `long`, `float`, etc.). Útil para saber qué campos están disponibles para filtrar y agregar.

---

### Ver la configuración del índice (settings)

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_settings" | python3 -m json.tool
```

Devuelve la configuración técnica del índice: número de shards, réplicas, versión de creación, etc.

---

### Filtrar por host específico

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "term": {
        "host.keyword": "artifacts.opensearch.org"
      }
    }
  }' | python3 -m json.tool
```

Devuelve solo los logs del host `artifacts.opensearch.org`.

---

### Faceted search con agregaciones

```bash
curl -X GET "http://localhost:9200/opensearch_dashboards_sample_data_logs/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "size": 0,
    "aggs": {
      "por_host": {
        "terms": {
          "field": "host.keyword"
        }
      },
      "por_response": {
        "terms": {
          "field": "response.keyword"
        }
      }
    }
  }' | python3 -m json.tool
```

`"size": 0` indica que no se quieren documentos individuales en la respuesta, solo los resultados de las agregaciones.

---

## Desde Dev Tools en OpenSearch Dashboards

Dev Tools permite ejecutar las mismas consultas sin necesidad de `curl`, con una sintaxis más limpia.

### Obtener 1 documento

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 1
}
```

### Contar documentos

```
GET opensearch_dashboards_sample_data_logs/_count
```

### Ver mapping

```
GET opensearch_dashboards_sample_data_logs/_mapping
```

### Ver settings

```
GET opensearch_dashboards_sample_data_logs/_settings
```

### Filtro por host

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "query": {
    "term": {
      "host.keyword": "artifacts.opensearch.org"
    }
  }
}
```

### Faceted search con agregaciones

```
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "por_host": {
      "terms": {
        "field": "host.keyword"
      }
    },
    "por_response": {
      "terms": {
        "field": "response.keyword"
      }
    }
  }
}
```

---

## Diferencia entre `curl` y Dev Tools

| Aspecto | curl (terminal) | Dev Tools (UI) |
|---|---|---|
| Dónde se ejecuta | Terminal del sistema | Navegador en localhost:5601 |
| Sintaxis | JSON compacto en una línea | JSON formateado multi-línea |
| Autenticación | Se pasa con `-u usuario:password` | La maneja automáticamente |
| Uso típico | Scripts, automatización, CI/CD | Exploración interactiva, desarrollo |
