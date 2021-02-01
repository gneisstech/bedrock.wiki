# Development

![FOUR KEYS](https://cdn.thenewstack.io/media/2019/08/3ffd3515-screen-shot-2019-08-22-at-7.43.52-am.png)

Open Software Design - A lot of Ideas & Templates from [Spotify](https://engineering.atspotify.com/2020/04/21/how-we-use-backstage-at-spotify/), [Backstage Open Source](https://engineering.atspotify.com/2020/09/24/cloud-native-computing-foundation-accepts-backstage-as-a-sandbox-project/), [Upmo CTO](https://twitter.com/ceilfors/status/1313783840029192193) & [Upmo](https://upmo.com/dev/)

## Radar

https://github.com/zalando/tech-radar

https://storage.googleapis.com/wf-techradar-prod/index.html

## Design 

https://github.com/plantuml-stdlib/C4-PlantUML

### 1. Strategic

### 2. Tactical

## ADRs

- [Original Article](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

- [Template](https://github.com/npryce/adr-tools)

## Operations

- [Public Post-mortems](https://github.com/danluu/post-mortems)

- [Template](https://sre.google/sre-book/example-postmortem/)

- [Status Pages](https://marquez.co/statusfy?ref=aceforth)

## Backstage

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

