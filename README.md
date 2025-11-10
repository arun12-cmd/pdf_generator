#Generate and serve monthly & yearly partner report PDFs via a secure FastAPI backend integrated with Google Cloud and HubSpot CRM.

Overview

The Partner Reports API provides secure REST endpoints for accessing monthly and yearly report PDFs generated from analytics data stored in BigQuery and PostgreSQL.

It is designed for automated integration with HubSpot CRM, where each partner’s PDF report can be viewed or downloaded via a short-lived signed URL from Google Cloud Storage (GCS).

Features

1. Serve monthly and yearly partner reports (JSON + signed PDF URL).
2. Secure API authentication via HubSpot API key (X-HubSpot-Api-Key).
3. Cloud-native design using Google Cloud Run, Cloud SQL, and Cloud Storage.
4. Low-latency (<100 ms) responses for cached or existing reports.
5. Stores report metadata (partner_id, month, URL) in PostgreSQL.
6.Automatically scalable and cost-efficient (≈$40/m
