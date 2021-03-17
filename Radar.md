A technology radar is an opinionated guide to a set of emerging technologies. The popular format originated at [Thoughtworks](https://www.thoughtworks.com/radar) and has been adopted by dozens of companies including Spotify, Zalando, AOE, Porsche and Intuit. 

The key idea is to place solutions at one of three levels:

**ADOPT** — We feel strongly that the industry should be adopting these items. We use them when appropriate in our projects. 

Technologies we have high confidence in to serve our purpose, also in large scale. Technologies with a usage culture in production environment, low risk and recommended to be widely used.

**TRIAL** —  Worth pursuing. It’s important to understand how to build up this capability. Enterprises can try this technology on a project that can handle the risk. 

Technologies that we have seen work with success in project work to solve a real problem; first serious usage experience that confirm benefits and can uncover limitations. TRIAL technologies are slightly more risky; some engineers in our organization walked this path and will share knowledge and experiences.

**ASSESS** — Worth exploring with the goal of understanding how it will affect your enterprise. 

Technologies that are promising and have clear potential value-add for us; technologies worth to invest some research and prototyping efforts in to see if it has impact. ASSESS technologies have higher risks; they are often brand new and highly unproven in our organization. You will find some engineers that have knowledge in the technology and promote it, you may even find teams that have started a prototyping effort.

**HOLD** — Proceed with caution. 

Technologies not recommended to be used for new projects. Technologies that we think are not (yet) worth to (further) invest in. HOLD technologies should not be used for new projects, but usually can be continued for existing projects.

### We use them when appropriate in our projects. 

1. Microsoft - https://www.microsoft.com/ | https://azure.microsoft.com/ | 

### TRIAL

1. SRE - https://www.datadoghq.com/ | 
2. Collaboration - https://miro.com/ | https://www.smartsheet.com/ | https://www.productplan.com/ | 
3. Design - https://zeplin.io/ | https://www.adobe.com/ | 
4. Security - https://www.blackducksoftware.com/ | https://neuvector.com/ | 

### ASSESS

1. [Platform Ecosystem](https://github.com/gneisstech/bedrock/issues/33)
2. https://www.microsoft.com/en-us/microsoft-viva/overview | 
3. https://www.notion.so/ | https://www.atlassian.com/ | 
4. https://www.figma.com/ | 
5. https://lightstep.com/ | https://www.honeycomb.io/ | 
6. https://octopus.com/ | https://www.jetbrains.com/space/ | https://github.com/features | https://about.gitlab.com/releases/gitlab-com/#container-scanning-engine-clair

----

* Public Tech Radars: 
  * https://upmo.com/dev/radar/
  * https://github.com/zalando/tech-radar
  * https://storage.googleapis.com/wf-techradar-prod/index.html
  * https://radar.cncf.io/

## Data

1. Use-Cases

* [IoT devices, cloud platforms, Machine Learning & Office API's](https://www.youtube.com/watch?v=u5oTz1e5qqE) 

* "Planet"

  * https://www.overstory.ai/ | https://www.amazon.science/latest-news/creating-a-digital-twin-of-the-earth-with-computer-vision 

* "Buildings"
  * [Smart Building - Bosch Singapore campus: smart building concept turned reality](https://www.youtube.com/watch?v=n5aTeQkBBew)
  * [Smart Building - Google Using Cloud IoT and AI ](https://www.youtube.com/watch?v=Zz6jkLYkzSQ)
  * [Smart Retail - How Walmart Leverages IoT to Keep Your Ice Cream Frozen](https://corporate.walmart.com/newsroom/2021/01/14/how-walmart-leverages-iot-to-keep-your-ice-cream-frozen)

2. Data - Digital twins represent **connected devices** like tools, cars, machines, sensors, and other web-enabled things in the cloud in a reusable and abstracted way.

Let's start w/ metadata ...
 
* https://brickschema.org/
* https://rise.cs.berkeley.edu/projects/xbos/ 
* https://anylog.co/ | http://dbmsmusings.blogspot.com/2019/12/its-time-to-rethink-how-we-share-data.html
![Linux Foundation](https://www.edgexfoundry.org/cmsfiles/image/Platform/edgex-focused-at-the-iot-edge-2.jpg)
* [Open Source EdgeX Foundry](https://docs.edgexfoundry.org/1.3/)
  * 5G - https://en.wikipedia.org/wiki/5G
  * BLE - https://en.wikipedia.org/wiki/Bluetooth_Low_Energy
  * ZIGBEE - https://zigbeealliance.org/
  * BACNET - http://www.bacnet.org/
  * MODBUS - https://modbus.org/ 
  * MQTT - https://mqtt.org/
* Sensors for Web - https://web.dev/generic-sensor/
    
* Azure - https://docs.microsoft.com/en-us/azure/digital-twins/
  * https://techcommunity.microsoft.com/t5/internet-of-things/realestatecore-a-smart-building-ontology-for-digital-twins-is/ba-p/1914794
  * https://github.com/Azure/opendigitaltwins-dtdl/blob/master/DTDL/v2/dtdlv2.md 
  * https://azure.microsoft.com/en-us/blog/azure-digital-twins-now-generally-available-create-iot-solutions-that-model-the-real-world/ 

* Google 
  * https://github.com/google/digitalbuildings 
  * https://linkedbuildingdata.net/ldac2020/files/presentations/LDAC2020_IND6_CharbelKaed.pdf

* Carnegie Mellon University (CMU) Software Engineering Institute (SEI) key emerging technologies 2020 https://resources.sei.cmu.edu/library/asset-view.cfm?assetid=650822
1. Advanced computing
2. The Smarter edge
3. Digital twins
4. AI
5. Extended reality
6. Data privacy, trust, ethics

* Curated Digital Twin Knowledge Repository - https://digitaltwin.io/

## Cloud & Edge

- https://www.cncf.io/blog/

- Linux Foundation - [LF Edge](https://www.linuxfoundation.org/en/press-release/the-linux-foundation-launches-new-lf-edge-to-establish-a-unified-open-source-framework-for-the-edge/)
  * https://stateoftheedge.com/
    * https://wiki.lfedge.org/display/LE/LF+Edge
    * https://github.com/lf-edge/edge-containers
    * https://www.edgexfoundry.org/software/platform/

  * [LF AI & Data](https://lfaidata.foundation/)
  
- Kube
  * https://docs.google.com/document/d/1We-pRDV9LDFo-vd9DURCPC5-Bum2FvjHUGZ1tacGmk8/edit#

## Telemetry

* What is OpenTelemetry? - https://opentelemetry.lightstep.com/
* Specification - https://github.com/open-telemetry/opentelemetry-specification
* Microservices - https://github.com/lightstep/hipster-shop#see-telemetry-data-in-lightstep

## SRE

- [Public Post-mortems](https://github.com/danluu/post-mortems)

- [Template](https://sre.google/sre-book/example-postmortem/)

- [Status Pages](https://marquez.co/statusfy?ref=aceforth)

## Developer Experience Products

* **Application centric** approach- https://kubevela.io/
* **Open Software Design** - [Upmo Dev](https://upmo.com/dev/)
-> Suggest reading [full thread from Upmo CTO](https://twitter.com/ceilfors/status/1313783840029192193)
* **Data**, a lot of going on - https://www.amundsen.io/ ; https://dagster.io/ ; </>
* Backstage, An open platform for building **developer portals** - https://engineering.atspotify.com/2020/09/24/cloud-native-computing-foundation-accepts-backstage-as-a-sandbox-project/ 
* GitHub - https://githubuniverse.com/ & https://github.com/features
* GitLab - https://about.gitlab.com/company/#about-us
* Sourcegraph, universal **code search** - https://about.sourcegraph.com/about/


