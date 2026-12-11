# GTFS

### Use imported GTFS IDs in GTFS RT
If we the producer of record for GTFS, so Google and Transit use our Static link that looks like:
https://passio3.com/{agency}/passioTransit/gtfs/google_transit.zip
If yes, then uncheck ‘Use imported GTFS IDs in GTFS RT’.
If no, then check ‘Use imported GTFS IDs in GTFS RT’ checked and verify that consumers are using the correct GTFS link.


### GTFS Version history
As stored in feed_info.txt

| Version |What Changed |
| --- | --- |
| 2025-02-19      |  Added vehicle information to tripUpdates     |
| 2025-02-28      |  Added support for feed_start_date, feed_end_date and feed_version in feed_info.txt     |
| 2026-09-17      |  Added optional GTFS-Flex export, see below     |


### GTFS-Flex export
Off by default, enabled per account with the ‘Enable GTFS-Flex export’ setting.

Exported: locations.geojson with one ‘area_{geofenceId}’ feature per service area geofence, and the location_id, start_pickup_drop_off_window and end_pickup_drop_off_window fields in stop_times.txt.

A flex trip keeps its own trip_id, so its stop_times rows join to the trip ids GTFS-RT uses. GTFS-RT publishes a trip that serves fixed stops (see below), and a deviated fixed route does. With this export on, its stop_times rows are service areas, not the fixed stops its trip updates reference, so the two feeds disagree until deviated fixed routes are exported as fixed stops with deviation zones between them (#4899). On a route with the ‘On-demand’ route setting, its stop_times rows list every service area of the route group as a pickup row (no drop off), then every service area again as a drop off row (no pickup), sorted by geofence id. A consumer can travel from any row to any later row, so a rider can book between any two service areas in both directions and within one service area. A single service area gives the two rows of the GTFS-Flex ‘on-demand service within a single zone’ pattern on every route.

GTFS-Flex forbids overlapping zones with the same pickup or drop off type in one trip, so on an ‘On-demand’ route the overlapping service areas of a route group are merged into one ‘area_{geofenceId}_{geofenceId}’ location, named ‘{name} / {name}’.

Other routes with several service areas, e.g. a deviated fixed route, keep one stop_times row per service area, sorted by geofence id, with pickup and drop off on every row.

Not exported yet: booking_rules.txt (#7052) and continuous_pickup / continuous_drop_off (#7051). The service Booking Rules fields are stored but do not reach the feed.

Only route group services with a service area geofence produce flex stop times. When the feed exports none, the three stop_times.txt fields are omitted and locations.geojson is left out of google_transit.zip. The locations.geojson endpoint answers 404.


### GTFS-RT and on-demand services
Vehicle positions and trip updates only include trips that serve fixed stops. If a trip serves fixed stops, someone may be waiting at one and needs to see the bus. On-demand trips are left out: every stop on one is a rider's pickup or drop off, and a public feed, archived by third parties, would show where riders live or travel (#7681, #7890).

A trip is published when:

1. its route has at least 2 fixed stops, meaning active route stops with ‘GTFS’ on, on stops that stops.txt lists (not archived, announcement only, LED only or yard), and
2. if ‘On-demand’ is checked on the route, the trip also has a timed schedule, the stop_sequence stop_times.txt uses.

The second check is there because Passio Connect and paratransit routes carry a list of stops riders book from, but their trips have no timepoints. An untimed fixed loop (‘On-demand’ not checked) is still published.

A left out trip gets no vehicle position and no stop time updates. The bus on it still counts, so a bus on a one stop deadhead gets trip updates for the published trips next in its block.

Service areas are not checked. A deviated fixed route needs a service with a service area on its route group to dispatch deviations, and its buses stay in the feed. ‘Enable GTFS-Flex export’ has no effect here, but see the GTFS-Flex section for deviated fixed routes. Service alerts are not filtered.

## GTFS Realtime Validator

Passio hosts a GTFS Realtime validator at **https://gtfs.passio3.com**. It checks an agency's live GTFS Realtime feeds against the agency's static GTFS and reports anything that breaks the GTFS Realtime spec or the best practices that consumers like Google Maps and Transit app expect.

Use it when:

- An agency or a consumer reports that realtime arrivals or vehicles are missing or wrong in a third party app
- You have changed routes, trips, or GTFS settings and want to confirm the realtime feeds still line up with the static feed
- You want to check a feed before sharing it with a new consumer

The validator is the open source [GTFS Realtime Validator from MobilityData](https://github.com/MobilityData/gtfs-realtime-validator). The full list of rules it checks is in [RULES.md](https://github.com/MobilityData/gtfs-realtime-validator/blob/master/RULES.md).

### Feed URLs

Replace `{agency}` with the agency's Passio username.

| Feed | URL |
| --- | --- |
| Static GTFS | `https://passio3.com/{agency}/passioTransit/gtfs/google_transit.zip` |
| Trip Updates | `https://passio3.com/{agency}/passioTransit/gtfs/realtime/tripUpdates` |
| Vehicle Positions | `https://passio3.com/{agency}/passioTransit/gtfs/realtime/vehiclePositions` |
| Service Alerts | `https://passio3.com/{agency}/passioTransit/gtfs/realtime/serviceAlerts` |

If the agency's consumers use an imported GTFS rather than the Passio static link (see **Use imported GTFS IDs in GTFS RT** on the [GTFS](#use-imported-gtfs-ids-in-gtfs-rt) page), use that imported GTFS zip URL in Step 1 instead. Validating against the wrong static feed will report a large number of false trip and stop ID errors.

### Running a validation

1. Open **https://gtfs.passio3.com**.
2. **Step 1:** paste the static GTFS zip URL into **GTFS feed**.
    - Leave **Run GTFS validation** unchecked unless you also want the static feed checked. It adds time before realtime checks start.
    - Check **Use shapes.txt for GTFS-realtime rules** to also flag vehicles that are far from their route shape.
3. **Step 2:** paste the Trip Updates URL into **GTFS-Realtime Feed 1**.
4. To check Vehicle Positions or Service Alerts in the same session, click **Add Feed** and paste the next URL.
5. Leave **Interval (seconds)** at 10. This is how often the validator fetches each realtime feed.
6. Click **Start**.

The validator downloads the static GTFS, then begins fetching the realtime feeds on the interval you set. Each realtime feed gets its own monitor page, linked from the home page while the session runs.

**Leave the tab open.** Validation only runs while the page is open. Many problems only show up at certain times of day, so run it for at least 15 to 30 minutes during active service. Running it when no vehicles are in service will show few or no results.

### Reading the results

Each monitor page has three parts.

**Summary** shows **Http requests** (how many times the feed was fetched) and **Unique responses** (how many of those fetches returned new data). If unique responses stays far below http requests, the feed is not updating as often as it is being fetched.

**The rules table** lists every rule that has been triggered:

| Column | Meaning |
| --- | --- |
| ID | Rule ID, for example `E003`. Look it up in RULES.md for a full explanation. |
| Title | Short description of the problem |
| Severity | **ERROR** breaks the spec and may cause consumers to reject data. **WARNING** is a best practice issue that may hurt rider experience. |
| Last iteration / Last time | When the rule was last triggered |
| Count | How many times it has been triggered this session |

Click **Show in log** on a row to see each occurrence, including the trip, stop, or vehicle involved.

**Log** lists every occurrence in order, with the fetch iteration and timestamp.

#### Looking up a trip ID

Results often name a `trip_id`. To see which route, trip group, and stop that ID belongs to in Navigator, use the ID converter described on the [Public APIs](../data/public-apis.md#id-converters) page:

`https://passio3.com/{agency}/report/routeByTripId/{tripId}/routeByTripId.json`

### Past sessions

The home page lists **Past Sessions** with the feed URL, start and end time, and total error and warning counts.

Past sessions are not permanent. They are cleared whenever the validator is restarted or updated, so copy anything you need into the ticket.

### If the validator gets stuck

The validator is stuck when the home page loads but clicking **Start** never gets past loading the GTFS feed.

The validator checks itself every minute and restarts on its own after three failed checks in a row, so wait five minutes and try again. If it is still stuck, restart it by hand. Open AWS CloudShell in **us-east-1** and run:

```
aws ecs update-service --cluster gtfs-validation --service gtfs-service --force-new-deployment
aws ecs wait services-stable --cluster gtfs-validation --services gtfs-service
```

The second command returns when the new copy is serving, usually within three minutes. Restarting clears every running session and all Past Sessions, so check with anyone running a validation first.

If it gets stuck again soon after a restart, tell development. The service runs a Passio build of the validator from the `gtfs-realtime-validator` ECR repository, because the image MobilityData publishes leaks database connections and hangs within hours. Do not switch the service back to `ghcr.io/mobilitydata/gtfs-realtime-validator:latest`.

### Tips

- Start with errors. Warnings are worth fixing, but errors are what cause consumers to drop data.
- A large burst of trip ID or stop ID errors right at the start usually means the static feed in Step 1 does not match the feed consumers are using.
- When reporting a problem to development, include the agency, the feed URL, the rule ID, a few example entries from the log, and the time window you ran it.
- Validate one agency at a time, and close the tab when you are done so the server is not polling feeds nobody is watching.

