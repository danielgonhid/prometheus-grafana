# 4. Monitorización de varios servidores

Hasta ahora Prometheus solo recogía las métricas de su propia máquina (`debian212`, 172.26.2.62). Vamos a añadir dos servidores más, dos contenedores LXC de Proxmox con Debian 13:

| Servidor | IP |
|---|---|
| Zaragoza | 172.26.2.112 |
| Palermo | 172.26.2.212 |

En los servidores que queremos vigilar no se instala Prometheus. Basta con instalar **Node Exporter**, que publica las métricas del sistema en el puerto `9100`. Prometheus se conecta desde `debian212` a recogerlas.

## Instalar Node Exporter en cada servidor

En Zaragoza:

```bash
apt update && apt install prometheus-node-exporter
```

![Node Exporter en Zaragoza](../img/4-monitorizacion-varios-servidores/1-instalacionNodeZaragoza.png)

Y lo mismo en Palermo:

![Node Exporter en Palermo](../img/4-monitorizacion-varios-servidores/2-instalacionNodeExporterPalermo.png)

El paquete arranca el servicio solo. Podemos comprobar que responde desde `debian212` con `curl http://172.26.2.112:9100/metrics`.

## Añadir los servidores a Prometheus

En `debian212` editamos `/etc/prometheus/prometheus.yml` y añadimos un job por cada servidor al final de `scrape_configs`:

```yaml
  - job_name: zaragoza
    static_configs:
      - targets: ['172.26.2.112:9100']
        labels:
          instance: 'zaragoza'

  - job_name: palermo
    static_configs:
      - targets: ['172.26.2.212:9100']
        labels:
          instance: 'palermo'
```

![Edición de prometheus.yml](../img/4-monitorizacion-varios-servidores/3-EdicionArchivoYML.png)

Con la etiqueta `instance` cambiamos el nombre con el que aparece el servidor. Sin ella, la instancia sería `172.26.2.112:9100`. Con ella aparece como `zaragoza`, que se entiende mejor en Grafana.

> Otra forma de hacerlo es un **único job con varios targets**, como en [`prometheus-2.yml`](FicherosPrometheus/prometheus-2.yml). Así, en Grafana se cambia de servidor solo con el desplegable *Instance*. Con un job por servidor, como aquí, primero se elige el *Job*.

## Comprobar el fichero

Pasamos `yamllint` al fichero:

![yamllint](../img/4-monitorizacion-varios-servidores/4-comprobacionYML.png)

Salen varios errores, pero son **de estilo** y casi todos vienen del fichero que trae Debian: líneas de más de 80 caracteres, sangría, falta de `---`... Con `yamllint -d relaxed` todos pasan a ser avisos (*warnings*). Lo que de verdad importa es que Prometheus entienda el fichero, y eso se comprueba con `promtool`:

```bash
promtool check config /etc/prometheus/prometheus.yml
```

![promtool check config](../img/4-monitorizacion-varios-servidores/5-checkPrometheus.png)

Si da `SUCCESS`, reiniciamos Prometheus para que cargue la nueva configuración:

```bash
systemctl restart prometheus
```

## Comprobar los targets en Prometheus

En la web de Prometheus vamos a **Status → Targets**. Deben aparecer los 4 jobs (`node`, `palermo`, `prometheus` y `zaragoza`) en estado **UP**:

![Targets en Prometheus](../img/4-monitorizacion-varios-servidores/6-targetsPrometheus.png)

> El Prometheus que trae Debian no incluye la interfaz web moderna, así que en la página principal solo sale un aviso. Hay que entrar en la interfaz clásica (**Use classic web UI**) o ir directamente a `http://172.26.2.62:9090/classic/targets`.

## Ver los servidores en Grafana

En Grafana no hay que tocar nada. El dashboard **Node Exporter Full** lee todo lo que tiene Prometheus, así que los jobs nuevos ya aparecen en el desplegable **Job**:

![Jobs en Grafana](../img/4-monitorizacion-varios-servidores/7-grafanaJobs.png)

Si elegimos `palermo`, el dashboard muestra sus métricas. *Instance* sale como `palermo` por la etiqueta que pusimos en `prometheus.yml`, y *Nodename* como `Palermo`, que es el hostname del contenedor:

![Dashboard de Palermo](../img/4-monitorizacion-varios-servidores/8-dashboardPalermo.png)

Y lo mismo con `zaragoza`:

![Dashboard de Zaragoza](../img/4-monitorizacion-varios-servidores/9-dashboardZaragoza.png)
