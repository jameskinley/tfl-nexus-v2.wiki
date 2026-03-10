# TfL Nexus API


# Transport for London Network Intelligence API

A comprehensive RESTful API for analyzing, routing, and monitoring the Transport for London network 
with real-time disruption tracking, intelligent journey planning, and network health reporting.

## Key Features

* **Intelligent Journey Planning**: True REST resource-based journey queries
* **Real-time Disruptions**: Automatic polling and storage of service disruptions
* **Network Analysis**: Graph-based network analysis and visualization
* **Crowding Information**: Real-time crowding data for stations and lines
* **AI-Powered Reports**: Optional LLM-generated network status summaries
* **HATEOAS Support**: Hypermedia links for API discoverability

## RESTful Design

This API follows REST principles with:
- Resources identified by URLs
- Standard HTTP methods (GET, POST, PUT, DELETE)
- Hypermedia links (HATEOAS) for navigation
- Consistent response formats with metadata
- Proper status codes

## Data Sources

All data is sourced from the official Transport for London (TfL) Unified API.
    

## 🌍 Base URL


| URL | Description |
|-----|-------------|


# 🛠️ APIs

## GET `/journeys/{origin}/to/{destination}`

> **Get Journey Between Stations**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| origin | string | True |  |
| destination | string | True |  |
| time |  | False | Time in HH:MM format or ISO 8601 |
| strategy | string | False |  |
| alternatives | boolean | False | Include alternative route strategies |
| max_changes |  | False | Maximum number of line changes |
| accessible | boolean | False | Wheelchair accessible routes only |
| avoid_lines |  | False | Comma-separated line IDs to avoid |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_JourneyData_](#resourceresponse_journeydata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/journeys`

> **List Available Routing Strategies**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_RoutingStrategyData_](#collectionresponse_routingstrategydata_)
 |
## GET `/lines`

> **List All Lines**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| mode |  | False | Filter by transport mode |
| page | integer | False | Page number |
| per_page | integer | False | Items per page |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_LineData_](#collectionresponse_linedata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/lines/{line_id}`

> **Get Line Details**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| line_id | string | True | Line ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_LineData_](#resourceresponse_linedata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/lines/{line_id}/stations`

> **Get Stations on Line**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| line_id | string | True | Line ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_StationData_](#collectionresponse_stationdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/lines/{line_id}/disruptions`

> **Get Disruptions for Line**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| line_id | string | True | Line ID |
| active | boolean | False | Filter active disruptions only |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_DisruptionData_](#collectionresponse_disruptiondata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/stations`

> **List or Search Stations**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| q |  | False | Search query for station name |
| line_id |  | False | Filter by line ID |
| mode |  | False | Filter by transport mode |
| page | integer | False | Page number |
| per_page | integer | False | Items per page |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_StationData_](#collectionresponse_stationdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/stations/{station_id}`

> **Get Station Details**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| station_id | string | True | Station ID or name |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_StationData_](#resourceresponse_stationdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/stations/{station_id}/lines`

> **Get Lines Serving Station**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| station_id | string | True | Station ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_LineData_](#collectionresponse_linedata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/stations/{station_id}/crowding`

> **Get Station Crowding Data**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| station_id | string | True | Station ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_CrowdingData_](#collectionresponse_crowdingdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/stations/{station_id}/connections`

> **Get Connected Stations**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| station_id | string | True | Station ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_StationData_](#collectionresponse_stationdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/disruptions`

> **List All Disruptions**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| active | boolean | False | Filter active disruptions only |
| line_id |  | False | Filter by line ID |
| category |  | False | Filter by disruption category |
| severity |  | False | Filter by severity |
| start_date |  | False | Filter disruptions from this date (ISO format) |
| page | integer | False | Page number |
| per_page | integer | False | Items per page |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_DisruptionData_](#collectionresponse_disruptiondata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/disruptions/{disruption_id}`

> **Get Disruption Details**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| disruption_id | string | True | Disruption ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_DisruptionData_](#resourceresponse_disruptiondata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/disruptions/{disruption_id}/affected-stations`

> **Get Stations Affected by Disruption**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| disruption_id | string | True | Disruption ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_StationData_](#collectionresponse_stationdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## POST `/reports`

> **Generate Network Report**






### 📦 Request Body 

[CreateReportRequest](#createreportrequest)

### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 201 | Successful Response | [ResourceResponse_ReportData_](#resourceresponse_reportdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/reports`

> **List Network Reports**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| start_date |  | False | ISO format start date |
| end_date |  | False | ISO format end date |
| report_type |  | False | Filter by report type |
| page | integer | False | Page number |
| per_page | integer | False | Items per page |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_ReportData_](#collectionresponse_reportdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/reports/{report_id}`

> **Get Report Details**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| report_id | integer | True | Report ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_ReportData_](#resourceresponse_reportdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## DELETE `/reports/{report_id}`

> **Delete Report**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| report_id | integer | True | Report ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 204 | Successful Response |  |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/network/topology`

> **Get Network Topology Metrics**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_NetworkTopologyData_](#resourceresponse_networktopologydata_)
 |
## GET `/network/topology/visualization`

> **Get Network Topology Visualization**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response |  |
## GET `/network/crowding`

> **Get Network-Wide Crowding Data**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_CrowdingData_](#collectionresponse_crowdingdata_)
 |
## GET `/data-imports`

> **List Data Import Jobs**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_DataImportJobData_](#collectionresponse_dataimportjobdata_)
 |
## POST `/data-imports`

> **Start Data Import Job**






### 📦 Request Body 

[CreateDataImportRequest](#createdataimportrequest)

### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 201 | Successful Response | [ResourceResponse_DataImportJobData_](#resourceresponse_dataimportjobdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/data-imports/{job_id}`

> **Get Data Import Job Status**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| job_id | string | True |  |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_DataImportJobData_](#resourceresponse_dataimportjobdata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/system/health`

> **Health Check**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_HealthData_](#resourceresponse_healthdata_)
 |
## GET `/system/statistics`

> **Get System Statistics**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_SystemStatisticsData_](#resourceresponse_systemstatisticsdata_)
 |
## GET `/disruption-categories`

> **List Disruption Categories**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_DisruptionCategoriesData_](#resourceresponse_disruptioncategoriesdata_)
 |
## GET `/modes`

> **List Transport Modes**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [CollectionResponse_ModeData_](#collectionresponse_modedata_)
 |
## GET `/modes/{mode_id}`

> **Get Transport Mode Details**




### 🔗 Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| mode_id | string | True | Mode ID |


### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | [ResourceResponse_ModeData_](#resourceresponse_modedata_)
 |
| 422 | Validation Error | [HTTPValidationError](#httpvalidationerror)
 |
## GET `/`

> **API Root**






### ✅ Responses

| Status Code | Description | Component |
|-------------|-------------|-----------|
| 200 | Successful Response | ... |
---

# 📋 Components



## CollectionResponse_CrowdingData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_DataImportJobData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_DisruptionData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_LineData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_ModeData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_ReportData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_RoutingStrategyData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CollectionResponse_StationData_



| Field | Type | Description |
|-------|------|-------------|
| data | array |  |
| meta |  |  |
| links |  |  |


## CreateDataImportRequest



| Field | Type | Description |
|-------|------|-------------|
| full_refresh | boolean |  |


## CreateReportRequest



| Field | Type | Description |
|-------|------|-------------|
| report_type | string |  |


## CrowdingData



| Field | Type | Description |
|-------|------|-------------|
| station_id | string |  |
| line_id |  |  |
| crowding_level |  |  |
| capacity_percentage |  |  |
| timestamp | string |  |
| lat |  |  |
| lon |  |  |


## DataImportJobData



| Field | Type | Description |
|-------|------|-------------|
| id | string |  |
| status | string |  |
| started_at |  |  |
| completed_at |  |  |
| error |  |  |
| progress_message |  |  |


## DisruptionCategoriesData



| Field | Type | Description |
|-------|------|-------------|
| categories | array |  |


## DisruptionData



| Field | Type | Description |
|-------|------|-------------|
| id | string |  |
| line_id | string |  |
| type | string |  |
| category | string |  |
| category_description |  |  |
| summary |  |  |
| description |  |  |
| additional_info |  |  |
| created |  |  |
| last_update |  |  |
| is_active | boolean |  |
| affected_stops_count | integer |  |


## HTTPValidationError



| Field | Type | Description |
|-------|------|-------------|
| detail | array |  |


## HealthData



| Field | Type | Description |
|-------|------|-------------|
| status | string |  |
| message | string |  |


## JourneyData



| Field | Type | Description |
|-------|------|-------------|
| origin |  |  |
| destination |  |  |
| requested_time | string |  |
| strategy | string |  |
| primary_route |  |  |
| alternatives | array |  |


## JourneyRoute



| Field | Type | Description |
|-------|------|-------------|
| total_time_minutes | number |  |
| total_stops | integer |  |
| changes | integer |  |
| segments | array |  |
| has_disruptions | boolean |  |
| disruption_warnings | array |  |


## LineData



| Field | Type | Description |
|-------|------|-------------|
| id | string |  |
| name | string |  |
| mode | string |  |


## Link



| Field | Type | Description |
|-------|------|-------------|
| href | string |  |
| method | string |  |
| rel |  |  |


## Links



| Field | Type | Description |
|-------|------|-------------|
| self |  |  |


## ModeData



| Field | Type | Description |
|-------|------|-------------|
| id | string |  |
| name | string |  |
| is_tfl_service | boolean |  |
| is_scheduled_service | boolean |  |


## NetworkTopologyData



| Field | Type | Description |
|-------|------|-------------|
| nodes | integer |  |
| edges | integer |  |
| average_degree | number |  |
| connected_components | integer |  |
| network_health | string |  |


## PaginationMeta



| Field | Type | Description |
|-------|------|-------------|
| total | integer |  |
| count | integer |  |
| page | integer |  |
| per_page | integer |  |
| total_pages | integer |  |


## ReportData



| Field | Type | Description |
|-------|------|-------------|
| id | integer |  |
| timestamp | string |  |
| report_type | string |  |
| summary | string |  |
| total_disruptions | integer |  |
| active_lines_count | integer |  |
| affected_lines_count | integer |  |
| graph_connectivity_score |  |  |
| average_reliability_score |  |  |


## ResourceResponse_DataImportJobData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_DisruptionCategoriesData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_DisruptionData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_HealthData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_JourneyData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_LineData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_ModeData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_NetworkTopologyData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_ReportData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_StationData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## ResourceResponse_SystemStatisticsData_



| Field | Type | Description |
|-------|------|-------------|
| data |  |  |
| links |  |  |


## RouteSegment



| Field | Type | Description |
|-------|------|-------------|
| station |  |  |
| line |  |  |
| arrival_time |  |  |
| departure_time |  |  |
| wait_time_minutes | number |  |


## RoutingStrategyData



| Field | Type | Description |
|-------|------|-------------|
| name | string |  |
| description | string |  |
| priority | string |  |


## StationData



| Field | Type | Description |
|-------|------|-------------|
| id | string |  |
| name | string |  |
| lat |  |  |
| lon |  |  |
| modes | array |  |


## SystemStatisticsData



| Field | Type | Description |
|-------|------|-------------|
| lines | integer |  |
| routes | integer |  |
| stations | integer |  |
| schedules | integer |  |
| disruptions | integer |  |
| last_updated |  |  |


## ValidationError



| Field | Type | Description |
|-------|------|-------------|
| loc | array |  |
| msg | string |  |
| type | string |  |
| input |  |  |
| ctx | object |  |
