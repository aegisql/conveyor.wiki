# Conveyor Service (REST + Dashboard)

`conveyor-service` is a Spring Boot application exposing conveyor operations over REST and a web dashboard.

Module: `conveyor-service`

## Version

This page documents the 1.7.2 release behavior.

## Run

```bash
mvn -pl conveyor-service -Dspring-boot.run.profiles=demo spring-boot:run
```

Default demo credentials:

* `rest/rest` - REST API role (`ROLE_REST_USER`)
* `viewer/viewer` - dashboard viewer (`ROLE_DASHBOARD_VIEWER`)
* `admin/admin` - REST + dashboard admin/viewer

## Key configuration

Main settings are under `conveyor.service`:

* `upload-dir` (default `./upload`)
* `upload-enable` (default `true`)
* `oauth2-login-enable` (default `true`)
* `dashboard.default-watch-history-limit`
* `dashboard.default-conveyor-history-limit`
* `dashboard.default-ttl`
* `dashboard.default-request-ttl`

When `upload-enable=false`:

* upload and delete are disabled in backend
* upload/delete API calls return `403` with `errorCode=FORBIDDEN`
* dashboard Admin tab hides upload/delete controls and shows an admin message
* controlled reload stays available

When `oauth2-login-enable=false` in `prod`:

* built-in OAuth2 browser login is disabled
* JWT resource server auth and HTTP Basic remain active
* allows replacing login flow with corporate IAM/AIM integration

In Conveyor Details, **Upload Dir** is shown as configured (for example `./upload`), not expanded to absolute path.

## Security model

* `POST /part/**`, `POST /static-part/**`, `POST /command/**` require `ROLE_REST_USER`.
* Dashboard pages and watch APIs require dashboard roles.
* WebSocket watch endpoint uses `/ws/watch` and dashboard auth session.
* In `prod`, OAuth2 login can be turned on/off with `conveyor.service.oauth2-login-enable`.

## REST endpoints

### Part loader

* `POST /part/{conveyor}/{id}/{label}`
* `POST /part/{conveyor}/{label}` (foreach mode)

Request body is mapped from `Content-Type` and conveyor meta info.

Supported query params include:

* `ttl`
* `creationTime`
* `expirationTime`
* `priority`
* `requestTTL`
* any extra params are forwarded as part properties

### Static part loader

* `POST /static-part/{conveyor}/{label}`

Static-part specifics:

* no `id`, `ttl`, `creationTime`, `expirationTime`
* optional `priority`
* `delete=true` removes static part and does not require body
* `requestTTL` supported
* extra params are forwarded as static-part properties

### Command loader

* `POST /command/{conveyor}/{id}/{command}`
* `POST /command/{conveyor}/{command}` (foreach mode)

Commands:

* `cancel`
* `completeExceptionally`
* `addProperties`
* `timeout`
* `reschedule`
* `create` (ID mode only)
* `peek`
* `peekId`

Rules:

* `peek` and `peekId` require `requestTTL`
* `reschedule` requires `ttl` or `expirationTime`
* `completeExceptionally` takes plain-text message in request body
* in foreach mode, unsupported commands are rejected

## Watch APIs

* `GET /api/dashboard/watch` - list active watches for user
* `POST /api/dashboard/watch/cancel` - cancel by `watchId` or `(conveyor, correlationId/foreach)`
* `POST /api/dashboard/watch/history-limit` - update foreach watch history limit

Part/command APIs accept watch flags:

* `watchResults=true` (or `watch=true`)
* `watchLimit=<positive int>`

Watch events are delivered via WebSocket at:

* `/ws/watch`

Event types include `RESULT`, `SCRAP`, `PING`, and `CANCELED`.

## Time input formats

Duration fields (`ttl`, `requestTTL`):

* milliseconds as integer: `1000`
* value + time unit: `30 SECONDS`, `1 MINUTES`

Date/time fields (`creationTime`, `expirationTime`):

* epoch millis: `1771185490587`
* ISO instant/offset/zoned/local forms
* RFC-1123 text
* if timezone is missing, server default timezone is used
