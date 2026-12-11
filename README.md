<img src="https://github.com/geertmeersman/youfone/raw/main/custom_components/youfone/brand/logo.png"
     alt="Youfone"
     align="right"
     style="width: 200px; margin-right: 10px;" />
# Youfone for Home Assistant

A Home Assistant integration to monitor your Youfone usage.

> To avoid IP blacklisting, the update interval is set to a minimum of 2 hours (configurable). On restart, Home Assistant loads data from local storage and refreshes after the configured interval.

## Features

- 📱 Mobile data usage sensors
- 🌍 World roaming bundle sensors
- 📞 Voice & SMS sensors
- 💰 Subscription price sensor
- 📅 Remaining days sensor
- 👤 User account information

---

[![Maintainer](https://img.shields.io/badge/maintainer-Geert%20Meersman-green?style=for-the-badge&logo=github)](https://github.com/geertmeersman)
[![Buy me an Omer](https://img.shields.io/badge/Buy%20me%20an%20Omer-donate-yellow?style=for-the-badge&logo=buymeacoffee)](https://www.buymeacoffee.com/geertmeersman)

[![MIT License](https://img.shields.io/github/license/geertmeersman/youfone?style=flat-square)](https://github.com/geertmeersman/youfone/blob/master/LICENSE)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square)](https://github.com/hacs/integration)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=youfone&category=integration)

[![GitHub Issues](https://img.shields.io/github/issues/geertmeersman/youfone)](https://github.com/geertmeersman/youfone/issues)
[![Resolve Time](http://isitmaintained.com/badge/resolution/geertmeersman/youfone.svg)](http://isitmaintained.com/project/geertmeersman/youfone)
[![Open Issues](http://isitmaintained.com/badge/open/geertmeersman/youfone.svg)](http://isitmaintained.com/project/geertmeersman/youfone)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](https://github.com/geertmeersman/youfone/pulls)

[![Validation Status](https://github.com/geertmeersman/youfone/actions/workflows/validate.yml/badge.svg)](https://github.com/geertmeersman/youfone/actions/workflows/validate.yml)
[![Python](https://img.shields.io/badge/Python-FFD43B?logo=python)](https://github.com/geertmeersman/youfone/search?l=python)
[![Latest Release](https://img.shields.io/github/v/release/geertmeersman/youfone?logo=github)](https://github.com/geertmeersman/youfone/releases)
[![Downloads (latest release)](https://img.shields.io/github/downloads/geertmeersman/youfone/latest/total)](https://github.com/geertmeersman/youfone/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/geertmeersman/youfone)](https://github.com/geertmeersman/youfone/commits)

---

## Table of contents

- [Youfone for Home Assistant](#youfone-for-home-assistant)
  - [Features](#features)
  - [Table of contents](#table-of-contents)
  - [Entities](#entities)
  - [Installation](#installation)
    - [Using the Home Assistant Marketplace (recommended)](#using-the-home-assistant-marketplace-recommended)
    - [Manual](#manual)
  - [Contributions](#contributions)
  - [Troubleshooting](#troubleshooting)
  - [Screenshots](#screenshots)
  - [Code origin](#code-origin)
  - [License](#license)

## Entities

Each SIM card is represented as a separate device. The following sensors are created per SIM:

### SIM subscription sensors

| Entity | Description | Unit | Attributes |
| ------ | ----------- | ---- | ---------- |
| `sensor.youfone_customer` | Account holder name | – | Full customer info |
| `sensor.youfone_sim_subscription_<msisdn>` | Active subscription name | – | Full subscription info |
| `sensor.youfone_sim_subscription_price_<msisdn>` | Monthly subscription price | € | – |
| `sensor.youfone_data_<msisdn>` | Mobile data usage | % | Used, total, unlimited flag, msisdn |
| `sensor.youfone_voice_<msisdn>` | Voice & SMS usage | % | Used, total, unlimited flag, msisdn |
| `sensor.youfone_remaining_days_<msisdn>` | Days remaining in billing period | days | Period percentage |

### World roaming sensors

Shown only when a separately purchased world roaming bundle is active (`SIM_ROAMING` card type).

| Entity | Description | Unit | Attributes |
| ------ | ----------- | ---- | ---------- |
| `sensor.youfone_sim_roaming_data_<msisdn>` | Roaming bundle data usage | % | Bundle name, destination, used MB, total MB, due date, remaining days |

## Installation

### Using the [Home Assistant Marketplace](https://www.home-assistant.io/integrations/marketplace/) (recommended)

**Click on this button:**

[![Open your Home Assistant instance and open the repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=youfone&category=integration)

**or follow these steps:**

1. Simply search for `Youfone` in the Home Assistant Marketplace and install it easily.
2. Restart Home Assistant
3. Go to **Settings > Devices & Services > Integrations** and add `Youfone`.
4. Enter your Youfone username and password.

### Manual Installation

1. Copy the `custom_components/youfone` directory to `config/custom_components/youfone` in your Home Assistant setup.
2. Restart Home Assistant.
3. Follow steps 3 and 4 from the Marketplace installation.

---

## Contributions

Contributions are welcome! Please read the [Contribution Guidelines](CONTRIBUTING.md) before submitting a PR.

---

## Troubleshooting

→ Full troubleshooting guide: [docs/troubleshooting.md](docs/troubleshooting.md)

---

## Screenshots

![Sensors](https://github.com/geertmeersman/youfone/raw/main/images/screenshots/sensors.png)

---

## Code origin

The code of this integration has been written by analysing the calls done by the Youfone website.

🚨 **Disclaimer:** This project is not affiliated with Youfone.

---

## License

[MIT](LICENSE) © [Geert Meersman](https://github.com/geertmeersman)
