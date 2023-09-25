# Docker Compose Configuration for Prometheus and Grafana Monitoring Tools

This Docker Compose configuration sets up three services, with a primary focus on Prometheus and Grafana as our monitoring tools:

1. **app**: This service builds an image from the Dockerfile in the current context. It maps port 8000 inside the container to port 8000 on the host, facilitating communication with the application. Additionally, it mounts the current directory to `/app` within the container, ensuring that code and resources are accessible.

2. **prometheus**: This service employs the `prom/prometheus:latest` image and designates it the container name "prometheus." It plays a crucial role in monitoring and data collection. The service mounts a local Prometheus configuration file, located at `./resources/prometheus.yml`, into the container at `/etc/prometheus/prometheus.yml`. Furthermore, it maps port 9090 inside the container to port 9090 on the host, allowing easy access to the Prometheus web interface.

3. **grafana**: Our Grafana service uses the official Grafana image and serves as a powerful visualization and dashboarding tool. It maps port 3000 inside the container to port 3000 on the host, enabling access to the Grafana user interface. To preserve Grafana's data and configuration, a volume is mounted from `./data/grafana` to `/var/lib/grafana` within the container. Additionally, this service has a dependency on the `prometheus` service, ensuring that Prometheus is initiated before Grafana, facilitating seamless integration between data collection and visualization.

This Docker Compose file simplifies the process of creating a development environment tailored for monitoring and visualization with Prometheus and Grafana.

# Sample Prometheus Configuration (`prometheus.yml`)
# This assumes that your Prometheus instance can access this application on localhost:8080

```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'django-app'
    metrics_path: '/metrics'
    scrape_interval: 1s
    static_configs:
      - targets: ['192.168.100.3:8000'] # Replace with the IP and port of your Django application

  - job_name: 'other-app'
    metrics_path: '/metrics'
    scrape_interval: 15s
    static_configs:
      - targets: ['192.168.100.3:9182'] # Replace with the address where your other application is running



