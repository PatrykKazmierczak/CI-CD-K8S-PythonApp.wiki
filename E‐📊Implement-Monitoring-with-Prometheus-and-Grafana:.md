This Docker Compose configuration sets up three services. We are focusing on prometheus/grafan our monitoring tools:

**app**: This service builds an image from the Dockerfile in the current context, maps port 8000 inside the container to port 8000 on the host, and mounts the current directory to `/app` within the container.

**prometheus**: This service uses the `prom/prometheus:latest` image, assigns it the container name "prometheus," mounts a local Prometheus configuration file `./resources/prometheus.yml` into the container at `/etc/prometheus/prometheus.yml`, and maps port 9090 inside the container to port 9090 on the host.

**grafana**: This service uses the Grafana image, maps port 3000 inside the container to port 3000 on the host, and mounts a volume from `./data/grafana` to `/var/lib/grafana` within the container. It also depends on the `prometheus` service, ensuring that Prometheus is started before Grafana.

You can use this Docker Compose file to easily set up a development environment with Prometheus and Grafana for monitoring and visualization.
