# Grafana Cloud Synthetic Monitoring Project

## Project Overview

This project implements synthetic monitoring using Grafana Cloud to monitor the availability, reachability and response performance of a publicly accessible website.

## Monitoring Configuration

- Monitoring platform: Grafana Cloud
- Check type: HTTP/API Endpoint
- Job name: website-uptime-monitor
- Target URL: https://google.com
- HTTP method: GET
- Valid status code: 200
- Probe locations: Multiple global probe locations
- Frequency: 60 seconds
- Timeout: 10 seconds

## Validation

The HTTP check validates the response status code and confirms that the target responds successfully.

An optional response body regular-expression validation can also be configured.

## Dashboard Monitoring

Grafana Cloud is used to monitor:

- Uptime
- Reachability
- Response latency
- HTTP response status
- SSL certificate information

## Alerting

An alert rule named Website-Uptime-Failure-Alert is configured to detect unsuccessful HTTP probes.

The alert is designed to notify the monitoring team when the monitored website becomes unavailable.

## Probe Location Strategy

Multiple probe locations are selected to simulate requests from geographically distributed users.

This helps identify location-specific connectivity or performance problems.

## Frequency Strategy

A 60-second monitoring interval was selected to provide regular monitoring without unnecessarily increasing check frequency.

## Conclusion

Grafana Cloud Synthetic Monitoring provides automated monitoring of website availability, response performance and reachability.

The configured check, dashboard and alert rule help identify availability issues and support proactive monitoring.
