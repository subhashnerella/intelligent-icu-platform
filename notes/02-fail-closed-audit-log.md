# Fail-closed audit logging for clinical dashboards

A clinical study must be able to answer one question at any time: *who looked at which patient's data, and when?* Our dashboards have to answer it for every page view. This note describes how the [data service](https://github.com/subhashnerella/i2cu-data-service) makes that guarantee, and where an application-level guarantee ends.

## Where identity comes from

Clinicians sign in with the university's single sign-on, through a Shibboleth service provider in front of the app. nginx checks the session on every request. It then sets an `X-Auth-User` header before forwarding `/api/*` to the data service. Any `X-Auth-User` sent by the browser is overwritten, so a browser can never choose its own identity.

The data service never sees the browser directly: it publishes no port, and nginx reaches it over a private Docker network. Account management lives under `/internal/*`, and nginx forwards only `/api/*`, so those routes cannot be reached from a browser whatever else goes wrong.

## Two rules, both fail closed

One middleware wraps every `/api` request:

1. **No user, no data.** A request without `X-Auth-User` did not come through nginx. It gets a 403, and the refusal itself is logged.
2. **No audit, no data.** If the audit entry cannot be written, the response is replaced with a 503: "The access log is unavailable". The data is computed, but the user never sees it.

Sign-in follows the same principle: a sign-in that cannot be recorded does not happen. Sign-out is the one exception, because refusing to sign someone out is worse than losing a log line. That lost entry still appears in the UI's own log.

## What an entry contains, and what it leaves out

Each entry records:

- the time, the user, the action (`acuity`, `pain`, `patient-list`, …)
- the patient and the date viewed
- the HTTP status, the client address, the path and the query

It never records the response: no scores, no names. The log is append-only, since the code only ever inserts.

A new dashboard is audited without any change to it. An unknown `/api` path is recorded as `other`, with the full path beside it, and the classifier can be taught its name later. Leaving a new endpoint out of the log would need a deliberate change.

## Making the log readable

One dashboard page makes several requests, so the raw log has several lines per page view. The admin report groups requests into **views**: one person, one patient, requests no more than 10 minutes apart. Requests that name no patient, such as "what is the latest prediction date?", join the view they occur in. All of these rules are pure functions with unit tests.

```bash
python -m app.admin audit --patient DEMO-01 --since 30d
python -m app.admin audit --user jdoe --csv > report.csv
```

## What the application can't guarantee

"Append-only" is a promise about this code. Someone with direct write access to the database could still edit the log, so the promise is only as strong as the controls around the database: authentication, separate roles for writing and reading the log, and network isolation. An application-level audit log complements those controls; it doesn't replace them.
