## Objective

The goal of this test was to benchmark the Decision Engine service and establish expected performance metrics under controlled conditions.

## Test Setup

* Load: 160 requests per second (RPS)

* Duration: 10 minutes

* Total Requests Sent: 960,000

* CPU Target: Approximately 1 core usage

* Environment: Standardised hardware and deployment configuration.

## Results

- Throughput: ~159.34 requests per second

- Total Requests Processed: 956,040

- CPU Usage: ~1 core consistently

- Latency Metrics:

> - TP90 (90th percentile): 0.263 seconds

> - TP95 (95th percentile): 0.366 seconds

> - TP99 (99th percentile): 0.785 seconds

 
<img width="883" alt="image" src="https://github.com/user-attachments/assets/16a0d025-e49e-4654-b826-cd10766392a3" />

<img width="900" alt="image" src="https://github.com/user-attachments/assets/54e64b1a-d58e-4007-8d89-6cc1e610fab0" />

## Observations

- The service maintained near-target throughput with minimal deviation (~0.4%).

- CPU usage remained stable at approximately 1 core throughout the test duration.

- Latency metrics across high percentiles (TP90, TP95, TP99) remained within acceptable operational thresholds, ensuring responsiveness even under sustained load.

## Conclusion

Based on the above results, the Decision Engine service can be expected to handle approximately 160 RPS sustainably using ~1 CPU core, while maintaining latency characteristics suitable for high-throughput transaction routing systems.