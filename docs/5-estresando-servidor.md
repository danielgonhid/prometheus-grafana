# 5. Estresando al servidor

Estresar un servidor es someterlo a una carga extrema de trabajo (RAM, CPU, disco o red) para comprobar que la monitorización lo detecta y ver cómo se refleja en Grafana.

Lo hacemos en **Zaragoza** (172.26.2.112) y no en `debian212`, porque ahí corren Prometheus y Grafana. `debian212` tiene unos 1,2 GB de RAM libres y 2,5 GB de disco libre, así que las pruebas del enunciado (1200 MB de RAM y 2 GB de disco) lo dejarían casi sin recursos. Así, si algo falla, solo cae un contenedor de prueba y seguimos viéndolo todo desde Grafana.

Recursos de Zaragoza: 1 CPU, 512 MB de RAM y 8 GB de disco.

## Preparar el dashboard

En **Node Exporter Full** elegimos el job `zaragoza` y cambiamos:

- Rango de tiempo: **Last 5 minutes**
- Refresco: **5s**

Así vemos los cambios casi en tiempo real.

![Dashboard preparado](../img/5-estresando-servidor/1-grafanaPreparado.png)

## Instalar stress-ng

`stress-ng` es la versión *Next Generation* de la herramienta `stress`:

```bash
apt update && apt install stress-ng
```

![Instalación de stress-ng](../img/5-estresando-servidor/2-instalacionStress.png)

## Estresar la RAM

El enunciado usa 1200 MB, pero Zaragoza solo tiene 512 MB, así que lo bajamos a 300 MB:

```bash
stress-ng --vm 1 --vm-bytes 300M --vm-hang 0 --timeout 120s
```

- `--vm 1`: arranca 1 proceso.
- `--vm-bytes 300M`: reserva 300 MB.
- `--vm-hang 0`: **la clave**. El proceso reserva la memoria una vez y se queda dormido sin soltarla hasta el final. Sin esta opción entra en un bucle de reservar y liberar memoria, y lo que se dispara es la CPU, no la RAM.
- `--timeout 120s`: la prueba dura 2 minutos, tiempo de sobra para que Grafana la dibuje.

![stress-ng RAM](../img/5-estresando-servidor/3-stressRam.png)

En *Memory Basic* la memoria usada (amarillo) sube de unos 50 MB a unos 350 MB y se queda plana mientras dura la prueba:

![Grafana RAM](../img/5-estresando-servidor/4-grafanaRam.png)

## Estresar la CPU

Primero vemos cuántos núcleos tiene la máquina y lanzamos un proceso por núcleo:

```bash
nproc        # devuelve 1
stress-ng --cpu $(nproc) --timeout 60s
```

Con un proceso por núcleo no hay cola de espera: cada núcleo está ocupado al 100 % con su proceso.

![stress-ng CPU](../img/5-estresando-servidor/5-stressCpu.png)

En *CPU Basic* el uso sube al 100 % durante el minuto que dura la prueba y luego vuelve a bajar:

![Grafana CPU](../img/5-estresando-servidor/6-grafanaCpu.png)

## Estresar el disco

```bash
stress-ng --hdd 1 --hdd-bytes 2G --timeout 60s
```

| Opción | Qué hace |
|---|---|
| `--hdd 1` | Crea 1 proceso que lee, escribe y sincroniza en disco. |
| `--hdd-bytes 2G` | Escribe hasta 2 GB en ficheros temporales. |
| `--timeout 60s` | La prueba dura 60 segundos. |

![stress-ng disco](../img/5-estresando-servidor/7-stressDisco.png)

En *Disk Space Used Basic* se ve cómo `stress-ng` va llenando el disco con ficheros temporales: la ocupación de `/` sube de un ~18 % a un ~43 %. Al terminar la prueba los borra y la ocupación vuelve a bajar:

![Grafana disco](../img/5-estresando-servidor/8-grafanaDisco.png)

La carga del disco también se puede ver en la sección **Storage Disk** del dashboard, que tiene dos medidas:

- **IOPS**: cantidad de operaciones por segundo (por ejemplo, "lee 2000 bloques/s").
- **Throughput**: cantidad de datos por segundo (por ejemplo, "lee 800 MB/s").

## Estresar la red

### Dentro de la propia máquina

```bash
stress-ng --netdev 1 --timeout 60s
```

![stress-ng netdev](../img/5-estresando-servidor/9-stressNetdev.png)

`--netdev` estresa la interfaz de red y su driver **dentro de la propia máquina**. No hay tráfico hacia otras máquinas, así que los MB/s reales apenas suben. Lo que sube es la cantidad de paquetes y el trabajo de la pila TCP/IP (interrupciones, colas, *softIRQ*):

| Métrica | ¿Sube con `--netdev`? |
|---|---|
| Network Traffic (paquetes) | Sí, hay muchos paquetes internos en la pila TCP/IP |
| Network Saturation | Sí, suben los softIRQ, las colas de red y los descartes |
| MB/s reales | No, porque no hay tráfico real |

En *Network Traffic Basic* solo se nota un pequeño aumento, de unos pocos kb/s a unos 40 kb/s:

![Grafana netdev](../img/5-estresando-servidor/10-grafanaPaquetes.png)

### Entre dos máquinas con iperf3

Para generar tráfico real usamos `iperf3`, que mide la velocidad de la red entre dos equipos. Lo instalamos en Zaragoza y en Palermo (`apt install iperf3`).

Zaragoza hace de **servidor**: escucha en el puerto TCP `5201` y espera a que un cliente le envíe tráfico.

```bash
iperf3 -s
```

![iperf3 servidor](../img/5-estresando-servidor/11-iperfServidor.png)

Palermo hace de **cliente** y envía tráfico a Zaragoza durante 60 s (por defecto serían 10):

```bash
iperf3 -c 172.26.2.112 -t 60
```

![iperf3 cliente](../img/5-estresando-servidor/12-iperfCliente.png)

En Grafana, el tráfico recibido (*Rx eth0*) de Zaragoza sube hasta casi **50 Gb/s**:

![Grafana iperf3](../img/5-estresando-servidor/13-grafanaIperf.png)

> Una velocidad tan alta (unos 47 Gbit/s) solo es posible porque Zaragoza y Palermo son contenedores en el **mismo host Proxmox**. El tráfico no sale a la red física, va por el puente virtual en memoria. Entre máquinas físicas veríamos la velocidad real del enlace, por ejemplo 1 Gbit/s.
