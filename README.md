# monitor-environment

Stack base de observabilidad desplegado con Docker Compose: Prometheus, Loki, Promtail y Grafana, con Alertmanager y exporters incluidos en el compose. Recopila métricas internas del stack y logs del host; los dashboards y las alertas quedan pendientes de configurar.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/bi0punk/monitor-environment/actions/workflows/ci.yml/badge.svg)](https://github.com/bi0punk/monitor-environment/actions/workflows/ci.yml)

## Contenido

- [Características](#características)
- [Arquitectura](#arquitectura)
- [Stack](#stack)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Instalación](#instalación)
- [Uso](#uso)
- [Configuración](#configuración)
- [Tests / CI](#tests--ci)
- [Roadmap](#roadmap)
- [Licencia](#licencia)

## Características

- Prometheus con scrape de sus propias métricas y de Loki y Promtail (métricas internas del stack).
- Agregación de logs con Loki + Promtail (lee `/var/log/*log` del host).
- Grafana con datasources de Prometheus y Loki autoaprovisionados; **no** incluye dashboards JSON.
- Alertmanager incluido en el compose, pero sin reglas de alerta ni rutas de notificación activas.
- Node Exporter, cAdvisor y Blackbox Exporter están definidos en el compose pero **no** están conectados a Prometheus todavía.
- Health checks de los contenedores Prometheus, Grafana, Loki y Alertmanager.
- Stack orquestado con Docker Compose.

## Arquitectura

```mermaid
flowchart TD
    LOGS[/var/log] -->|lee| PROMTAIL[Promtail<br/>:9080]
    PROMTAIL -->|push logs| LOKI[Loki<br/>:3100]
    PROM[Prometheus<br/>:9091 host / :9090 cont] -->|scrape| PROM
    PROM -->|scrape| LOKI
    PROM -->|scrape| PROMTAIL
    PROM -->|datasource| GRAF[Grafana<br/>:3000]
    LOKI -->|datasource| GRAF
    NODE[Node Exporter<br/>:9100] -.->|sin scrape| PROM
    CAD[cAdvisor<br/>:8080] -.->|sin scrape| PROM
    BLACK[Blackbox Exporter<br/>:9115] -.->|sin scrape| PROM
    ALERT[Alertmanager<br/>:9093] -.->|sin reglas ni rutas| PROM
```

Prometheus solo consulta los tres targets definidos en `prometheus/prometheus.yml`. Los exporters y Alertmanager arrancan, pero no reciben tráfico de Prometheus.

## Stack

| Servicio | Puerto (host) | Descripción |
|----------|---------------|-------------|
| Prometheus | 9091 | Scrapea `prometheus`, `loki` y `promtail` (contenedor: 9090) |
| Grafana | 3000 | Datasources aprovisionados; sin dashboards incluidos |
| Loki | 3100 | Almacenamiento/consulta de logs |
| Promtail | — | Envía `/var/log` a Loki |
| Alertmanager | 9093 | Incluido, sin reglas de alerta ni notificaciones activas |
| cAdvisor | 8080 | Incluido, no scrapeado por Prometheus |
| Node Exporter | 9100 | Incluido, no scrapeado por Prometheus |
| Blackbox Exporter | 9115 | Incluido, sin módulos ni scrape configurados |

## Estructura del repositorio

```
monitor-environment/
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/datasource.yml
│       └── dashboards/dashboard.yml
├── loki/
│   └── loki-config.yaml
├── promtail/
│   └── promtail-config.yaml
├── alertmanager/
│   └── alertmanager.yml
├── docker-compose.yml
├── init.sh
├── tests/test_smoke.py
├── .env.example
└── LICENSE
```

## Instalación

Requisitos: Docker Engine 24+ y Docker Compose v2.

```bash
git clone https://github.com/bi0punk/monitor-environment.git
cd monitor-environment
cp .env.example .env
# Editar .env y definir una GF_ADMIN_PASSWORD segura
bash init.sh   # opcional: regenera las configuraciones por defecto
```

## Uso

```bash
# (Opcional) Regenerar archivos de configuración por defecto
bash init.sh

# Iniciar toda la pila (requiere .env con GF_ADMIN_PASSWORD)
docker compose up -d

# Ver logs
docker compose logs -f

# Detener
docker compose down
```

Acceder a Grafana en `http://localhost:3000` con el password definido en `GF_ADMIN_PASSWORD` (ver Configuración). Los datasources Prometheus y Loki ya están configurados, pero no hay dashboards preinstalados: usa **Explore** o importa/crea los tuyos. Prometheus está en `http://localhost:9091`.

## Configuración

Variables de entorno (ver `.env.example`):

| Variable             | Default             | Descripción                    |
|----------------------|---------------------|--------------------------------|
| `GF_ADMIN_PASSWORD`  | (obligatoria)       | Password admin de Grafana (`:?` exige que esté definida) |

El script `init.sh` regenera los archivos de configuración por defecto: `prometheus.yml`, `grafana/provisioning/*`, `loki-config.yaml`, `promtail-config.yaml` y `alertmanager.yml`. Sobrescribe cambios manuales en esos archivos.

## Tests / CI

```bash
GF_ADMIN_PASSWORD=test docker compose config -q  # validar sintaxis de compose
pip install pytest ruff && pytest -q  # tests unitarios
```

CI — GitHub Actions (`.github/workflows/ci.yml`) sobre Python 3.11 con `uv`, en cada push y PR:

- `ruff check .`.
- `pytest -q`.

## Roadmap

- [ ] Conectar Node Exporter, cAdvisor y Blackbox Exporter a Prometheus.
- [ ] Reglas de alerta en Prometheus y rutas reales en Alertmanager.
- [ ] Auto-descubrimiento de servicios via Docker labels.
- [ ] Alertas por Slack/Email pre-configuradas.
- [ ] Exportación de dashboards como JSON.
- [ ] TLS/SSL para servicios expuestos.

## Licencia

MIT — ver [LICENSE](LICENSE).