# Self-Driving Lab

Software for automating laboratory experiments: connecting instruments and computers, queuing tasks, and analyzing results.

Developed at the Laser Technologies Group, Lawrence Berkeley National Laboratory.

## Repositories

### Orchestration

| Repo | Language | Description |
| --- | --- | --- |
| [gantry-manager](https://github.com/Self-Driving-Lab/gantry-manager) | Python | Central computer for monitoring the whole system and queuing tasks across networked lab computers |
| [labnode](https://github.com/Self-Driving-Lab/labnode) | Python | Node service that connects a lab computer to the central system |

### Hardware control

| Repo | Language | Description |
| --- | --- | --- |
| [lab-devices](https://github.com/Self-Driving-Lab/lab-devices) | Python | Interfaces for controlling lab instruments |
| [KinesisStages](https://github.com/Self-Driving-Lab/KinesisStages) | C# | Control for Thorlabs Kinesis motion stages |

### Analysis

| Repo | Language | Description |
| --- | --- | --- |
| [dropletTraining](https://github.com/Self-Driving-Lab/dropletTraining) | Python | PyTorch model that detects the surface baseline in droplet images for contact angle measurement |
| [DiamondHardness](https://github.com/Self-Driving-Lab/DiamondHardness) | Python | Analysis for diamond hardness experiments |
