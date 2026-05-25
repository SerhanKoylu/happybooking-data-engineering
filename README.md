# HappyBooking Data Engineering Project

## Projectoverzicht

Dit project heeft als doel een modern end-to-end dataplatform voor HappyBooking te bouwen met behulp van Microsoft Fabric.

Het platform verzamelt data uit meerdere bronnen, waaronder batchdatasets, streaming events en externe API’s. De data wordt verwerkt en getransformeerd naar analytics-ready datasets voor rapportage en dashboards.

---

## Architectuur

Batch Data (Kaggle)
Streaming Data (Docker → Eventstream)
API Data (Weer- en Valuta-API’s)

↓ Ingestion

Microsoft Fabric Lakehouse

↓ Transformatie

Bronze Layer → Silver Layer → Gold Layer

↓ Analytics

Power BI Dashboard

---

## Tech Stack

- Microsoft Fabric
- Lakehouse
- Eventstream
- PySpark
- SQL
- Power BI
- REST API’s
- Docker

---

## Databronnen

### Batch Data
- Hotelreserveringsdataset van Kaggle

### Streaming Data
- Real-time boekingevents vanuit Docker via Eventstream

### API Data
- Weer API
- Valuta wisselkoers API
