# Kochi Metro Unified Ticketing

A metro ticketing and last-mile mobility coordination system.

The system combines metro journeys with shared EV feeder services. Passengers are grouped by destination and route compatibility, subject to vehicle capacity, maximum waiting time, and detour constraints.

It consists of two independent React applications and a Flask REST API, backed by SQLite/PostgreSQL persistence.

> **Codex Nightline**
>
> Developed during Codex Nightline, an AI build sprint hosted with Kochi Metro Rail Limited at Vyttila Metro Station.
>
> Selected as one of the **Top 10 finalists from 100 curated builders**.
>
> The `product-made-in-competition` branch contains the original sprint implementation. Further development takes place on `main`.

**Prototype limitations**

- Stations, destinations, pickup zones, routes, fares, vehicles, and driver records use representative prototype data.
- The AWS backend is maintained for demonstration purposes and may be stopped after the hackathon.

---

## Applications

| Directory | Description |
|---|---|
| `passenger-portal` | Passenger booking, QR digital passes, trip tracking, and emergency SOS. |
| `driver-portal` | Driver availability, cluster assignment, passenger OTP verification, navigation, and wallet. |
| `backend` | Flask REST API, authentication, access control, clustering, fare calculation, and SOS dispatch. |

## Live Applications

| Application | URL | Function |
|---|---|---|
| Passenger Portal | [kochi-metro-booking.vercel.app](https://kochi-metro-booking.vercel.app/) | Metro and EV feeder booking, trip tracking, and SOS. |
| Driver Portal | [driverportal-rho.vercel.app](https://driverportal-rho.vercel.app/) | Driver operations, passenger verification, routing, and earnings. |
| OCC Monitor | [Passenger Admin](https://kochi-metro-booking.vercel.app/admin) / [Driver Admin](https://driverportal-rho.vercel.app/admin) | Operations monitoring, emergency alerts, revenue metrics, and queue management. |

---

## Operations Control Center

The `/admin` interface provides operational monitoring for the prototype.

### Emergency monitoring

- Receives passenger SOS alerts.
- Displays incident IDs, passenger information, assigned driver, vehicle number plate, GPS route corridor, and destination.
- Provides emergency dispatch controls.

### Network monitoring

- Passenger booking metrics.
- Revenue distribution.
- Driver payouts and KMRL revenue share.
- Fleet utilization and corridor demand.

### Queue management

- `Wipe Passenger Queue` clears uncompleted prototype bookings.
- The server-side cleanup utility is available at `backend/clear_queue.py`.

---

## Architecture

```text
                  Client Applications
                          |
             +------------+------------+
             |                         |
             v                         v
      Passenger Portal           Driver Portal
        React / Vite               React / Vite
             |                         |
             +------------+------------+
                          |
                  HTTP Authorization
                  Bearer HMAC-SHA256
                          |
                          v
                 Flask REST API
                          |
          +---------------+----------------+
          |               |                |
          v               v                v
      Fare Engine     Cluster Engine    SOS Dispatcher
          |               |                |
          +---------------+----------------+
                          |
                          v
                    SQLite Database
                        (orbit)
                          |
          +---------------+----------------+
          |               |                |
        drivers        clusters          bookings
                          |
                   idempotency_keys
                          |
                      sos_alerts
```

The backend handles authentication, authorization, booking creation, fare calculation, passenger grouping, driver assignment, trip state transitions, and emergency dispatch.

Both client applications communicate with the same API.

---

## Functionality

### Passenger Portal

**Authentication**
- Token-based session authentication.
- Demo password: `123`.

**Journey booking**
- Standard metro ticket.
- Unified metro and shared EV feeder booking.
- Destination-based exit station resolution.

Example destination mappings:

| Destination | Exit station |
|---|---|
| Infopark / SmartCity | Vyttila |
| Lulu Mall | Edappally |
| Fort Kochi | MG Road |

**Fare calculation**

The fare breakdown consists of:

- Metro fare.
- Last-mile base fare.
- Distance charge.
- 15% shared cluster discount.

The commercial distribution model is:

- 75% driver.
- 15% KMRL.
- 10% operations.

**Booking and trip management**
- Live driver availability.
- Idempotent booking creation using `Idempotency-Key`.
- Cryptographically random four-digit passenger verification OTP.
- Trip lifecycle tracking:
  `driver_assigned` → `arriving` → `arrived` → `in_transit` → `completed`.
- QR digital pass.
- Live trip sharing.
- Browser GPS-based emergency SOS.

### Driver Portal

**Driver availability**
- `AVAILABLE`
- `BUSY`
- `OFFLINE`

Supported vehicle classes:

- Sedan EV — 4 seats.
- SUV Feeder — 6 seats.

**Cluster assignment**

Drivers receive clusters matching their vehicle class and capacity.

Cluster information includes:

- Route.
- Passenger count.
- ETA.
- Pickup bay.
- Detour buffer.
- Match score.

**Trip operations**

```text
Accept Cluster
      |
      v
Signal En Route
      |
      v
Signal Arrived
      |
      v
Verify Passenger OTP
      |
      v
Start Trip
      |
      v
Complete Trip
      |
      v
Settle Fare
```

Additional functionality:

- Google Maps navigation to the assigned pickup bay.
- Driver wallet.
- Chronological ride history.
- 75% last-mile fare credit after trip completion.
- Operating guidelines covering pickup zones, OTP verification, detour limits, cashless payouts, and emergency procedures.
- 24/7 helpline: `1800-425-0370`.

### Backend and Routing

**Passenger grouping**

Passengers travelling along compatible urban corridors are grouped into shared clusters.

The clustering engine enforces the following constraints:

| Constraint | Value |
|---|---:|
| Maximum waiting time | 10 minutes |
| Maximum detour | 15 minutes |
| Pickup zone capacity | 2 |

Pickup zones are distributed across Zones A, B, C, and D.

**Cluster management**

- In-flight driver assignments are preserved when new bookings arrive.
- Clusters are filtered by vehicle class and available capacity.
- Unassigned prototype bookings older than five minutes expire automatically.
- Stale cluster cleanup is supported through the API.

**Fare engine**

Fare calculation and revenue distribution are performed server-side. Client-provided fare and payout values are not trusted.

---

## Security

The backend implements role-based access control and token-based authentication.

| Mechanism | Implementation |
|---|---|
| Authentication | HMAC-SHA256 bearer tokens |
| Authorization | Role-based access control |
| Booking ownership | IDOR protection |
| Passenger verification | Random four-digit OTP |
| Duplicate booking prevention | Idempotency keys |
| Fare integrity | Server-side calculation |
| Payout integrity | Server-side calculation |
| Identity integrity | Server-verified passenger and driver IDs |

Additional protections:

- Passengers can access only their own bookings.
- Unauthorized cross-account access returns `403 Forbidden`.
- Passenger OTPs are not exposed through cluster feeds.
- The universal OTP backdoor (`4721`) has been removed.
- Client-side identity, fare, and payout modifications are not accepted as authoritative values.

---

## API

All endpoints are exposed through the Flask REST API.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/login` | Public | Passenger, driver, or admin authentication. |
| GET | `/api/stations` | Public | Metro stations and pickup zones. |
| POST | `/api/journeys/quote` | Public | Fare quote and driver availability. |
| POST | `/api/bookings` | Passenger | Create an idempotent booking. |
| GET | `/api/bookings/:id` | Owner / Admin | Retrieve booking information. |
| POST | `/api/bookings/:id/cancel` | Owner / Admin | Cancel booking and recalculate cluster fare. |
| GET | `/api/clusters` | Driver / Admin | Retrieve eligible clusters. |
| POST | `/api/clusters/clear-stale` | Driver / Admin | Clear stale prototype clusters. |
| POST | `/api/clusters/:id/accept` | Driver | Claim an available cluster. |
| POST | `/api/clusters/:id/arriving` | Driver | Mark driver as en route. |
| POST | `/api/clusters/:id/arrived` | Driver | Mark arrival at pickup bay. |
| POST | `/api/clusters/:id/start-trip` | Driver | Verify OTP and start trip. |
| POST | `/api/clusters/:id/complete` | Driver / Admin | Complete trip and settle fare. |
| POST | `/api/clusters/:id/cancel-driver` | Driver / Admin | Cancel driver assignment. |
| POST | `/api/sos` | Passenger | Submit emergency alert with GPS telemetry. |
| GET | `/api/admin/metrics` | Admin | Retrieve operational and revenue metrics. |
| GET | `/api/admin/sos-alerts` | Admin | Retrieve emergency incidents. |
| POST | `/api/admin/clear-all` | Admin | Clear uncompleted bookings and clusters. |

---

## Prototype Data Cleanup

To clear active passenger queues and reset drivers on the server:

```bash
sudo python3 /opt/kmrl-orbit/backend/clear_queue.py
```

This utility is intended for prototype demonstration cleanup.

---

## Development

### Requirements

- Python
- Node.js
- npm

### Backend

```bash
cd backend

python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt

# Integration tests
python test_api.py

# Development server
flask --app app run --port 8000 --debug
```

### Passenger Portal

```bash
cd passenger-portal
npm install
npm run dev
```

### Driver Portal

```bash
cd driver-portal
npm install
npm run dev
```

---

## Demo Access

All demo accounts use the password `123`.

| Portal | Credentials |
|---|---|
| Passenger | Any passenger name |
| Driver | Driver name, e.g. `Rakesh Kumar` or `Anil Varma` |
| Admin | Username: `Admin` |

The admin dashboard is also accessible directly through `/admin` on either application domain.
