When a site requires analytics (e.g. Google Analytics), we must make sure it only runs when and after the user gives consent (e.g. via Iubenda's accept cookies prompt).

[[_TOC_]]

# Initial Setup
Firstly, we need to get/setup the relevant accounts:
- Google Tag Manager (to control when things fire)
- Google Analytics (to track analytics for the site)
- A consent solution (to inform GTM when a user has consented for analytics, and anything else)

_There's a possibility that the client already has some of the above, and/or isn't using Iubenda. If that's the case, we have a fall-back solution for the consent interaction, and the client will have to rely on manual content for the legal pages now that Iubenda won't be generating it for them (privacy and cookie policy)._

## What you'll need
### Essentials
- Google Tag Manager
   - Container ID (i.e. `GTM-XXXXXXX`)
   - Account access
- Google Analytics
   - ID, either:
      - Universal Analytics tracking ID (i.e. `UA-XXXXXXXXXX-X`) 
      - GA4 measurement ID (i.e. `G-XXXXXXXXXXX`)

### Iubenda
- Cookie policy ID (i.e. `XXXXXXXX`) (retrieve it by going to the cookie solution embed code on Iubenda and getting the number out from the url following the format `https://www.iubenda.com/privacy-policy/XXXXXXXX/cookie-policy`)

# Consent
First we need to provide the user with a way to opt-in to the site's privacy and cookie policies.

1. Enable the `CookieConsent` MWB plugin within your theme
2. Enter the policy url within the MWB plugin's settings (Settings > Cookie Consent) (see below)

![CookieConsent MWB plugin settings](uploads/9db3a236d5f3bde5e5723d9bfa80e615/image.png)

# Google Tag Manager
Next we need to setup the triggers and tags for all the external services to run when they're supposed to.

## Triggers
Create two triggers with the following names.
### 1. "Consent Given" trigger
1. Name: "Consent Given"
1. Trigger type: Custom Event
1. Event name: `cookie_consent_given`
1. This trigger fires on: "All Custom Events"
1. Hit "Save"

### Screenshot
![GTM trigger setup](uploads/08af700ed99665b1529b8af8800775a0/analytics-setup-triggers.png)

## Tags
Create a tag with the following name.
### 1. "Universal Analytics" tag
1. Name: "Universal Analytics"
1. Tag type: "Google Analytics: Universal Analytics"
1. Track type: "Pageview"
1. Google Analytics settings: Select "new variable...", call is "Google Analytics settings" and enter your analytics ID in the "Tracking ID" field
1. Two Firing triggers: "All Pages" & "Consent Given"
1. One Exception trigger: "Consent Not Given" (if using Iubenda)
2. Hit "Save"

### Screenshot
![GTM tag setup](uploads/cd2f50ac06a9485a25c7d89987c2b161/analytics-setup-tags.png)

## Complete setup
Publish your changes

# Finishing up
## To initialise Google Tag Manager
Ensure the "[Analytics](/Plugins/Analytics)" MWB plugin is enabled, and [follow it's instructions](/Plugins/Analytics).

# Testing
* Check the browser's console on the site for any errors
* Preview the your tag manager tag and reload your site. There should be a Tag Manager thing at the bottom of your screen telling you about any events and tags. Make sure no analytics are running before consent.
* Click accept on the cookie prompt and see if Tag Manager now correctly triggers analytics.