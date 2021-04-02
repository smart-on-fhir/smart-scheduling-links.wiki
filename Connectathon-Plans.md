# April 2021 Connectathon

## Goals

End-to-end testing for COVID-19 Immunization appointment discovery!

* **Slot Publisher Goals**
  * up and running with a minimal data set
  * identify targets for data quality improvement
* **Slot Consumer Goals**
  * integrate slots into existing appointment search UX
  * identity missing data or areas for improvement
* **Meta Goals**
  * identify ambiguities or gaps in the spec
  * identify implementation challenges and develop guidance
  * prioritize roadmap for spec expansion

## Participants

* **Slot Publishers** (four or more organizations)
* **Slot Consumers** (two or more organizations, including USDS)
* **API Testing and Validation**
  * Manual inspection and review
  * Automated validation tools

## Getting Started
0. Read the [SMART Scheduling Links Spec](https://github.com/smart-on-fhir/smart-scheduling-links/blob/master/specification.md)
1. Fill out [Sign-Up Sheet](https://docs.google.com/spreadsheets/d/1Fh0zwCjKYh4D-Mp1k5uxzINh6GG0yI1ezko49VaJV2c/edit#gid=0) by 5p ET on April 9
2. Say hi [on Zulip](https://chat.fhir.org/#narrow/stream/281612-smart.2Fscheduling-links)
3. Proceed with "Testing Plan" (below)

## Testing Plan

### Slot Publishers

1. Add your `$bulk-publish` URL to the [Sign-Up Sheet](https://docs.google.com/spreadsheets/d/1Fh0zwCjKYh4D-Mp1k5uxzINh6GG0yI1ezko49VaJV2c/edit#gid=0)

2. Ensure your manifest + data files include details about
  * Locations (1 or more)
  * Schedules (1 or more per Location)
  * Slots (many for each Schedule)
    * look ahead at least one week
    * include a Booking Link for each Slot

3. Ensure that your HTTP server does not break in the presence of `If-None-Match` or `If-Modified-Since` headers (ignoring them is OK)

4. Bonus points for Slot Publishers with
  * State extensions populated in manifest files  (`.output.extension.state` populated)
  * Schedules that describe specific vaccine products
  * Tailored responses to `If-None-Match` or `If-Modified-Since` headers
  * Booking Links that embed details about the slot, for a warm hand-off

### Validation Client
* Connects to data feeds from all Slot Publishers
* Runs validation tools on all API outputs
* Manually inspects/reviews API outputs for any "surprises"

### Slot Consumers

1. Add your hosted app URL to the [Sign-Up Sheet](https://docs.google.com/spreadsheets/d/1Fh0zwCjKYh4D-Mp1k5uxzINh6GG0yI1ezko49VaJV2c/edit#gid=0)

2. When a new Slot Publishers registers, add their bulk-publish URL to your set. For a quick and dirty way to fetch a list of slot publishers, you can:

```bash
$ curl -G \
 --data-urlencode "tq=select E where C = 'Slot Publisher'" \
 --data-urlencode "tqx=out:csv" \
 --data-urlencode "sheet=Participants" \
 --data-urlencode "range=A2:E" \
 https://docs.google.com/spreadsheets/d/1Fh0zwCjKYh4D-Mp1k5uxzINh6GG0yI1ezko49VaJV2c/gviz/tq
```

3. Integrate published slots into your discovery UX (including: renders Booking Link extensions so users can take the next step to book a slot)