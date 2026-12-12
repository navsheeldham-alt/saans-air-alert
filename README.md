# Saans air alert

A phone web app that checks the air quality where you are, shows it on India's CPCB AQI scale, and sounds an alarm with mask advice when the air turns bad.

- Live air data: Open-Meteo Air Quality API (CAMS model, free for non-commercial use). Model values can read lower than CPCB station readings in north India; add a free aqicn.org key in the app for station readings.
- Weather: Open-Meteo forecast API.
- The alarm works while the app is open on the phone. Web pages can't run alarms in the background when closed.

General guidance only, not medical advice.
