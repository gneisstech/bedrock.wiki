# 1. Catalog

## APIs

1. Auth

## Dataset

1. Customer
2. Pricing
3. IoT
  
# 2. Open Standards

## Core Domains

1. Energy: Lighting/Heating/Cooling - “efficiency”? 
2. Location: Navigator/Assets/ - SDK
3. Data: Mapping/Ontology/ - API, SDK & Analytics
  
## Supporting Domains

1. Telemetry
 
# 3. Docs

## Design 

### Architecture Decision Records (ADRs)

### 1. RFC - Languages, SDK's, Libraries & Frameworks

* [Programming Language Rankings: June 2020](https://redmonk.com/sogrady/2020/07/27/language-rankings-6-20/)
1 JavaScript
2 Python
3 Java
4 PHP
5 C++
5 C#
7 Ruby
7 CSS
9 TypeScript
10 C
11 Swift
11 Objective-C
13 R
14 Scala
15 Go
15 Shell
17 PowerShell
18 Perl
19 Kotlin
20 Rust

* https://octoverse.github.com/ 
1 JavaScript
2 Python
3 Java
4 TypeScript
5 C#
6 PHP
7 C++
8 C
9 Shell
10 Ruby
 
SDK's, Libraries & Frameworks:

1. JavaScript/TypeScript/CSS:
2. Python:
3. Java: 
Spring - https://spring.io/blog/2021/03/11/announcing-spring-native-beta 
4. C#:
5. Shell:
6. Go:

Ruby?

### 2. RFC - Infrastructure/Platform

* RFC - Domain Registrar vendors and policies

* RFC - DNS Zone management vendors and policies

* RFC - DevOps Process Universal Developer/Engineer access

* RFC - Open Source Queueing & Databases
1. Kafka
2. Redis
3. Cassandra
4. PostgreSQL
5. Time Series

:heart: https://backstage.io/ Developer Templates

Mapping:

1. Application Development - Build an ecosystem, not a wilderness
* https://github.com/gneisstech/bedrock/wiki/Dev

2. Software Templates - Standards can set you free
* https://github.com/gneisstech/bedrock/wiki/CICD
* https://github.com/gneisstech/bedrock/wiki/Observability 

3. Tech Docs - Easy to Write, Maintain, Find & Use
* https://github.com/gneisstech/bedrock/wiki/Learn
* https://github.com/gneisstech/bedrock/wiki/Radar

4. Infrastructure - Manage your services, not clusters

# 4. Environments

Dev Like https://dev.to/jgoux/preview-environments-per-pull-request-using-aws-cdk-and-github-actions-bfi | https://www.gitpod.io/ ?

## Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).
  * https://gitlab.com/gitlab-org/charts/gitlab/-/blob/master/doc/architecture/architecture.md
  * https://charts.gitlab.io/ | https://docs.gitlab.com/charts/  
 
## Charts

- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO:**

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

- Time Series DB

# 5. Observability

“Observability is a measure of how well internal states of a system can be inferred from knowledge of its external outputs”. Kalman, 1960. Source: https://twitter.com/adrianco

[Observability — A 3-Year Retrospective](https://thenewstack.io/observability-a-3-year-retrospective/)

## SRE 

* Status pages
  * status.[ dev.azure | gitlab | gitpod | aws.amazon | cloud.google ].com  

* Cloud
  * https://cloud.google.com/blog/products/operations/on-the-road-to-sre-with-cloud-operations-sandbox

## OpenTelemetry - Languages, SDK's, Libraries & Frameworks

### .NET

https://www.softwarepark.cc/blog/2021/1/29/tracing-io-in-net-core

