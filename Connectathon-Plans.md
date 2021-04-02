# Connectathon for Scheduling Links

## Participants

* Slot Publishers
 * {2 or more orgs?}
* Slot Clients
 * {2 or more orgs, including a test/validation tool?}

## Goals

End-to-end testing for COVID-19 Immunization appointment discovery

* Payload validation for Slot Publishers
  * USDS to help with testing tools or sample client?
  * Identity spec compatibility issuer or ambiguities
* Integration with user-facing aggregation apps
  * Show UX populated from SMART Scheduling Links Data
  * Identity data gaps or mismatches


## Testing Plan

### Slot Publishers
* Slot Publishers announce their `$bulk-publish` URL at https://chat.fhir.org/#narrow/stream/281612-smart.2Fscheduling-links
* Slot Publishers host details for
  * 1 or more Locations
  * 1 or more Schedules per location
  * Slots for each Schedule looking at least one week ahead
  * Slots include a Booking Link 
* Slot Publishers do not break in the presence of `If-None-Match` or `If-Modified-Since` headers (ignoring them is OK)
* Bonus points for Slot Publishers with:
  * State extensions manifest files  (`.output.extension.state` populated)
  * Schedules that describe specific vaccine products
  * Tailored responses to `If-None-Match` or `If-Modified-Since` headers
  * Booking Links that embed details about the slot, for a warm hand-off

### Validation Client
* Connects to data feeds from all Slot Publishers
* Runs validation tools on all API outputs
* Manually inspects/reviews API outputs for any "surprises"

### Aggregation App Client
* Connects to data feeds from all Slot Publishers
* Integrates published slots into discovery UX
* Renders Booking Link extensions so users can take the next step to book a slot