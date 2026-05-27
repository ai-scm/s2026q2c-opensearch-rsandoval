# 01 — Instalación de Docker y OpenSearch

## 1. Instalar Docker en Ubuntu

```bash
# Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install -y ca-certificates curl gnupg lsb-release

# Agregar la clave GPG oficial de Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Agregar el repositorio de Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Permitir usar Docker sin sudo

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Verificar la instalación

```bash
docker --version
docker compose version
```

---

## 2. Ajuste de memoria del sistema (obligatorio para OpenSearch)

OpenSearch requiere que el valor `vm.max_map_count` sea al menos 262144. Sin esto el contenedor no arranca.

```bash
# Aplicar el cambio en la sesión actual
sudo sysctl -w vm.max_map_count=262144

# Hacer el cambio permanente (sobrevive reinicios)
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

---

## 3. Crear el proyecto

```bash
mkdir ~/taller-opensearch
cd ~/taller-opensearch
```

---

## 4. Archivo docker-compose.yml

Se usó la versión **3.6.0** de OpenSearch con seguridad deshabilitada para entorno de desarrollo local.

```yaml
services:
  opensearch:
    image: opensearchproject/opensearch:3.6.0
    container_name: opensearch
    environment:
      - cluster.name=opensearch-cluster
      - node.name=opensearch-node1
      - discovery.type=single-node
      - OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g
      - DISABLE_SECURITY_PLUGIN=true
      - bootstrap.memory_lock=true
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    volumes:
      - opensearch-data:/usr/share/opensearch/data
    ports:
      - "9200:9200"
      - "9600:9600"
    networks:
      - opensearch-net
    restart: unless-stopped

  opensearch-dashboards:
    image: opensearchproject/opensearch-dashboards:3.6.0
    container_name: opensearch-dashboards
    ports:
      - "5601:5601"
    environment:
      - OPENSEARCH_HOSTS=["http://opensearch:9200"]
      - DISABLE_SECURITY_DASHBOARDS_PLUGIN=true
    depends_on:
      - opensearch
    networks:
      - opensearch-net
    restart: unless-stopped

volumes:
  opensearch-data:

networks:
  opensearch-net:
    driver: bridge
```

> **Nota:** `DISABLE_SECURITY_PLUGIN=true` deshabilita SSL y autenticación. Solo usar en entornos de desarrollo local, nunca en producción.

---

## 5. Levantar los contenedores

```bash
docker compose up -d
```

La primera vez descarga las imágenes (puede tardar varios minutos según la velocidad de internet). Para verificar que están corriendo:

```bash
docker ps
```

Resultado esperado: dos contenedores activos, `opensearch` y `opensearch-dashboards`.

---

## 6. Verificar que OpenSearch responde

```bash
curl http://localhost:9200
```

Respuesta esperada:

```json
{
  "name" : "opensearch-node1",
  "cluster_name" : "opensearch-cluster",
  "version" : {
    "number" : "3.6.0",
    ...
  }
}
```

Si aparece `Connection refused`, esperar 30 segundos y volver a intentar. Para revisar los logs del contenedor:

```bash
docker logs opensearch
```
