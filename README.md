# Kafka Infrastructure

Infrastructure-as-code for provisioning and operating Apache Kafka, managed with Terraform and Helm on Azure/Kubernetes.

## Status

Early setup — repository scaffolding only. Architecture and modules will be added incrementally.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform) >= 1.5
- [Helm](https://helm.sh/) >= 3
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/) (`az`), logged in to the target subscription
- `kubectl`, configured against the target cluster

## Repository Structure

```
.
├── terraform/    # Cloud infrastructure (networking, cluster, managed services)
├── helm/         # Kafka/Schema Registry/Connect chart values and overlays
└── docs/         # Architecture notes and runbooks
```

(Directories are added as their content lands — none are scaffolded yet.)

## Getting Started

```bash
git clone git@github.com:DSvobodnikov/Kafka_Infrastructure_setup.git
cd Kafka_Infrastructure_setup
```

Further setup instructions will be added as the Terraform and Helm layouts are introduced.

## Contributing

Standard PR flow: branch, commit, open a pull request against `main`.
