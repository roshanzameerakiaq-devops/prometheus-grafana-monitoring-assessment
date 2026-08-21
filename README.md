# Prometheus & Grafana Monitoring Assessment

## Overview
This project implements a monitoring solution using Prometheus, Node Exporter, and Grafana.

## Components
- Prometheus – metrics collection
- Node Exporter – Linux system metrics
- Grafana – visualization and alerting

## Prometheus
Prometheus is configured using `prometheus.yml` with scrape targets for Prometheus and Node Exporter.

## PromQL Queries

### CPU Usage
```promql
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
100 * (1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}))
rate(node_network_receive_bytes_total{device!="lo"}[5m])
rate(node_network_transmit_bytes_total{device!="lo"}[5m])
node_load1
