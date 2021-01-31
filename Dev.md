Open Software Design - Lot of Ideas & Templates from here https://upmo.com/dev/

[Backstage](https://backstage.io/docs/overview/what-is-backstage) may be a good platform to leverage 

```
git clone https://github.com/backstage/backstage.git
cd contrib/chart/backstage
```

Edit backstage-mydomain.yaml 

```
appConfig:
  app:
    baseUrl: https://backstage.mydomain.com
    title: Backstage
  backend:
    baseUrl: https://backstage.mydomain.com
    cors:
      origin: https://backstage.mydomain.com
  lighthouse:
    baseUrl: https://backstage.mydomain.com/lighthouse-api
  techdocs:
    storageUrl: https://backstage.mydomain.com/api/techdocs/static/docs
    requestUrl: https://backstage.mydomain.com/api/techdocs
```

```
helm dependency update
helm install -f backstage-mydomain.yaml --namespace demos --create-namespace backstage .
```

For Reference https://backstage.io/docs/getting-started/deployment-helm 

## Radar

https://github.com/zalando/tech-radar

https://storage.googleapis.com/wf-techradar-prod/index.html

## Design 

https://github.com/plantuml-stdlib/C4-PlantUML

### Strategic

### Tactical

## ADR's

- [Original Article](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

- [Template](https://github.com/npryce/adr-tools)

## Operations

- [Public Post-mortems](https://github.com/danluu/post-mortems)

- [Template](https://sre.google/sre-book/example-postmortem/)

- [Status Pages](https://marquez.co/statusfy?ref=aceforth)

