pms-stay-registration-view-service

Objective

pms-stay-registration-view-service is the backend-for-frontend/view-service for the Stay Registration frontend.

It exposes frontend-oriented APIs for two user experiences:

* admin reservation management
* public guest intake flow

This service does not own business data. It orchestrates calls to pms-stay-registration-service using pms-stay-registration-client.

Service Type

View-service / BFF.

Tech Stack

* Go
* OpenAPI
* Docker
* pms-stay-registration-client

Template

This service is based on:

go-printos-backend-quickstart

The implementation should preserve the template conventions around:

* api/openapi.yml
* api/controllers
* api/models/logical
* internal/business
* internal/entities
* app/server
* config
* Dockerfile

Responsibilities

This service is responsible for:

* exposing APIs tailored to the frontend
* separating frontend needs from internal domain API design
* preparing admin reservation views
* preparing guest intake views
* validating guest-intake tokens through the domain backend
* hiding internal fields from guest users
* forwarding OCR and parse-text requests to the domain backend
* forwarding person create/update requests to the domain backend
* forwarding export requests to the domain backend

Non-Responsibilities

This service must not:

* connect to MongoDB
* contain Mongo repositories
* own domain data
* implement OCR
* parse DNI, NIE or passport data
* store uploaded documents itself
* implement final police TXT export logic
* contain React frontend code

Downstream Dependency

This service calls:

pms-stay-registration-service

But it should call it through:

pms-stay-registration-client

Frontend API Areas

Health:

* GET /health

Admin routes:

* GET /api/admin/reservations
* GET /api/admin/reservations/{reservationId}
* POST /api/admin/reservations
* PUT /api/admin/reservations/{reservationId}
* GET /api/admin/reservations/{reservationId}/persons
* POST /api/admin/reservations/{reservationId}/persons
* PUT /api/admin/persons/{personId}
* DELETE /api/admin/persons/{personId}
* POST /api/admin/reservations/{reservationId}/ocr
* POST /api/admin/reservations/{reservationId}/parse-text
* POST /api/admin/reservations/{reservationId}/intake-token
* POST /api/admin/exports/police-txt

Guest intake routes:

* GET /api/guest-intake/{token}
* GET /api/guest-intake/{token}/persons
* POST /api/guest-intake/{token}/persons
* POST /api/guest-intake/{token}/ocr
* POST /api/guest-intake/{token}/parse-text

Rules

* Admin endpoints may expose richer reservation/person/document data.
* Guest-intake endpoints must expose only data allowed for the token.
* Guest users must not be able to list all reservations.
* Guest users must not be able to generate exports.
* Guest users must not be able to change reservation status.
* Guest users can only add persons/documents to the reservation linked to their token.
* All domain operations must go through pms-stay-registration-service.

Environment Variables

* PORT=8080
* STAY_REGISTRATION_SERVICE_URL=http://pms-stay-registration-service:8081
* CORS_ALLOWED_ORIGINS=http://localhost:5173

Local Development

Run pms-stay-registration-service first, then start this service.

Example:

PORT=8080 STAY_REGISTRATION_SERVICE_URL=“http://localhost:8081” go run ./app/server

Architecture Rule

This service prepares APIs for the UI. It does not own data and does not talk directly to MongoDB.
