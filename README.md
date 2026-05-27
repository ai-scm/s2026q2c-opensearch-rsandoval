# s2026q2c-opensearch-rsandoval

Taller práctico de OpenSearch con instalación local, ingesta de datos de ejemplo, creación de dashboard con visualizaciones y exploración de la API REST.

**Autor:** Ricardo Sandoval  
**Semillero:** 2026 Q2  
**Fecha:** Mayo 2026

---

## Contenido del repositorio

```
s2026q2c-opensearch-rsandoval/
├── README.md                   ← este archivo
├── docker-compose.yml          ← configuración de los contenedores
├── docs/
│   ├── 01-instalacion.md       ← instalación de Docker y OpenSearch
│   ├── 02-carga-datos.md       ← ingesta del dataset de ejemplo
│   ├── 03-dashboard.md         ← creación de visualizaciones y dashboard
│   ├── 04-faceted-search.md    ← búsqueda facetada con filtros
│   └── 05-api-rest.md          ← consultas directas a la API REST
└── screenshots/                ← capturas de pantalla del dashboard
```

---

## Requisitos previos

- Ubuntu 22.04 o superior
- Docker Engine y Docker Compose Plugin instalados
- Mínimo 4 GB de RAM disponibles
- Puerto 9200 y 5601 libres

---

## Levantar el entorno

```bash
# Ajuste de memoria requerido por OpenSearch
sudo sysctl -w vm.max_map_count=262144

# Clonar el repositorio
git clone https://github.com/<org>/s2026q2c-opensearch-rsandoval.git
cd s2026q2c-opensearch-rsandoval

# Levantar los contenedores
docker compose up -d

# Verificar que están corriendo
docker ps
```

Una vez levantado:

| Servicio | URL |
|---|---|
| OpenSearch (motor) | http://localhost:9200 |
| OpenSearch Dashboards (UI) | http://localhost:5601 |

---

## Detener el entorno

```bash
docker compose down
```

Para borrar también los datos almacenados:

```bash
docker compose down -v
```

---

## Documentación paso a paso

1. [Instalación](docs/01-instalacion.md)
2. [Carga de datos](docs/02-carga-datos.md)
3. [Dashboard y visualizaciones](docs/03-dashboard.md)
4. [Faceted Search](docs/04-faceted-search.md)
5. [API REST](docs/05-api-rest.md)
