# Cisco Call Analytics for Splunk

**Download:** [cisco_call_analytics_for_splunk-1.0.0.tgz](https://github.com/zmour/cisco_call_analytics_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Calls of Cisco Unified Communications Manager: results, voice quality, gateways, phones that nobody uses, toll fraud. Free, no licence key. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Cisco CUCM Call Records Add-on for Splunk
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- One record for each part of a call that goes through several systems
- Cisco is a trademark of Cisco Systems, Inc., which has no link with this app

## Third-party content

three.js (MIT), see LICENSES/three.txt

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- cc_index: index IN (main, voice, cisco)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Cost](.github/screenshots/2_cost.png)

![Phones](.github/screenshots/3_phones.png)

![Search](.github/screenshots/4_search.png)

![Sources](.github/screenshots/5_sources.png)
