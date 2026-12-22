# IPGeolocation.io CLI Tool

## Overview

The official `ipgeolocation` **Command Line Interface (CLI)** provides a fast, lightweight, and script-friendly way to access **[IPGeolocation.io](https://ipgeolocation.io)**'s set of APIs directly from your terminal. It lets developers, DevOps engineers, network operators, and security teams retrieve IP intelligence without writing code or handling raw HTTP requests.

Using a single executable, you can query **IP location, security intelligence, ASN details, time zone, astronomy, abuse contact information, and user agent parsing** for your own IP or for any IPv4, IPv6 address, or domain name. The CLI outputs structured, machine-readable data for shell scripts, cron jobs, CI/CD pipelines, monitoring systems, and log processing.

- [IP Geolocation API](https://ipgeolocation.io/ip-location-api.html): Get all-in-one unified solution for **location** (city, locality, state, country, accuracy-radius, confidence etc.), **currency**, **ASN** (AS number, organization, ASN type, domain, date of allocation, RIR), **company** (company/ISP name, company type, company domain), **time zone**, **user agent** string parsing, **security** (threat_score, is_tor, is_bot, proxy_provider_names, cloud_provider_name, relay_provider_name, vpn_provider_names, is_proxy, is_relay, is_vpn), and **abuse contact** (route/CIDR network, country, address, email, phone numbers) information.
- [IP Security API](https://ipgeolocation.io/ip-security-api.html): Get security intelligence (threat score, VPN, proxy, Tor, relay, bot, and cloud-provider detection) for an IP address.
- [ASN API](https://ipgeolocation.io/asn-api.html): Get ASN details along with ASN name, peers, upstreams, downstreams, routes, and raw WHOIS.
- [Abuse Contact API](https://ipgeolocation.io/ip-abuse-contact-api.html): Get abuse emails, phone numbers, kind, organization, route/CIDR network and country.
- [Astronomy API](https://ipgeolocation.io/astronomy-api.html): Get sunrise, sunset, moonrise, moonset, moon phases with precise twilight period times in combination with location information.
- [Time Zone API](https://ipgeolocation.io/timezone-api.html): Get time zone name, multiple time formats, daylight saving status and its details along with location information.
- [Time Conversion API](https://ipgeolocation.io/timezone-api.html): Convert time between time zone names, geo coordinates, location addresses, IATA codes, ICAO codes, or UN/LOCODE.
- [User Agent API](https://ipgeolocation.io/user-agent-api.html): Parse one or more user-agent strings to get browser, operating system, and device details.

The `ipgeolocation` CLI is built for speed and automation, making it easy to integrate IP intelligence into shell scripts, bash pipelines, cron jobs, and CI/CD workflows. It enriches server logs, firewall events, and SIEM data, supports on-the-fly lookups during incident response, and enables automated fraud detection, geo-based routing, and access control without language-specific dependencies. Designed for system administrators, DevOps engineers, and developers, the CLI delivers consistent, reliable insights directly in the terminal.

Based on:
- API version: 3.0.0

**Official Release:**
- Available on [**pkg.go.dev**](https://pkg.go.dev/github.com/IPGeolocation/cli/v2) and [**GitHub Releases**](https://github.com/IPGeolocation/cli/releases)
- Source Code: [**GitHub Repository**](https://github.com/IPGeolocation/cli)

## Table of Contents
1. [Requirements](#requirements)
2. [Installation](#installation)
    - [Go Install](#go-install)
    - [Download and Build from Source](#download-and-build-from-source)
    - [Download Prebuilt Binaries](#download-prebuilt-binaries)
    - [Troubleshooting](#troubleshooting)
3. [API Documentation Links](#apis-documentation)
4. [Fields and Commands Availability](#fields-and-commands-availability)
5. [Authentication Setup](#authentication-setup)
   - [How to Get Your API Key](#how-to-get-your-api-key)
   - [ApiKeyAuth](#apikeyauth)
6. [Global Flags](#global-flags)
7. [Commands](#commands)
    - [`config` Command](#config-command)
      - [`config` Usage](#config-usage)
      - [Flags for `config`](#flags-for-config)
    - [`my-ip` Command](#my-ip-command)
      - [`my-ip` Usage](#my-ip-usage)
      - [Flags for `my-ip`](#flags-for-my-ip)
      - [Get Your Public IP Address](#get-your-public-ip-address)
    - [`ipgeo` Command](#ipgeo-command)
      - [`ipgeo` Usage](#ipgeo-usage)
      - [Flags for `ipgeo`](#flags-for-ipgeo)
      - [Free Plan Examples](#free-plan-examples)
      - [Paid Plan Examples](#paid-plan-examples)
    - [`bulk-ip-geo` Command](#bulk-ip-geo-command)
      - [`bulk-ip-geo` Usage](#bulk-ip-geo-usage)
      - [Flags for `bulk-ip-geo`](#flags-for-bulk-ip-geo)
    - [Output Formats](#output-formats)
    - [CSV Output](#csv-output)
    - [`ip-security` Command](#ip-security-command)
      - [`ip-security` Usage](#ip-security-usage)
      - [Flags for `ip-security`](#flags-for-ip-security)
      - [Get Default Fields in `ip-security`](#get-default-fields-in-ip-security)
      - [Request with Field Filtering `ip-security`](#request-with-field-filtering-ip-security)
    - [`bulk-ip-security` Command](#bulk-ip-security-command)
      - [`bulk-ip-security` Usage](#bulk-ip-security-usage)
      - [Flags for `bulk-ip-security`](#flags-for-bulk-ip-security)
      - [`bulk-ip-security` Examples](#bulk-ip-security-examples)
    - [`asn` Command](#asn-command)
      - [`asn` Usage](#asn-usage)
      - [Flags for `asn`](#flags-for-asn)
      - [Get ASN Information of Your IP](#get-asn-information-of-your-ip)
      - [Get ASN Information by AS Number](#get-asn-information-by-as-number)
      - [Combine All Objects Using Include](#combine-all-objects-using-include)
    - [`abuse` Command](#abuse-command)
      - [`abuse` Usage](#abuse-usage)
      - [Flags for `abuse`](#flags-for-abuse)
      - [Get Abuse Info about Your Current IP](#get-abuse-info-about-your-current-ip)
      - [Look Up a Specific IP](#look-up-a-specific-ip)
      - [Exclude Unnecessary Fields](#exclude-unnecessary-fields)
      - [Look Up Abuse Contact with Specific Fields](#look-up-abuse-contact-with-specific-fields)
    - [`timezone` Command](#timezone-command)
      - [`timezone` Usage](#timezone-usage)
      - [Flags for `timezone`](#flags-for-timezone)
      - [Get Time Zone Info about Your Current IP](#get-time-zone-info-about-your-current-ip)
      - [Get Timezone for a Specific IP Address](#get-timezone-for-a-specific-ip-address)
      - [Get Timezone by Timezone Name](#get-timezone-by-timezone-name)
      - [Get Timezone from Any Address](#get-timezone-from-any-address)
      - [Get Timezone from Location Coordinates](#get-timezone-from-location-coordinates)
      - [Get Timezone and Airport Details from IATA Code](#get-timezone-and-airport-details-from-iata-code)
      - [Get Timezone and City Details from UN/LOCODE](#get-timezone-and-city-details-from-unlocode)
    - [`time-conversion` Command](#time-conversion-command)
      - [`time-conversion` Usage](#time-conversion-usage)
      - [Flags for `time-conversion`](#flags-for-time-conversion)
      - [Convert Current Time from One Timezone to Another](#convert-current-time-from-one-timezone-to-another)
    - [`astronomy` Command](#astronomy-command)
      - [`astronomy` Usage](#astronomy-usage)
      - [Flags for `astronomy`](#flags-for-astronomy)
      - [Look Up Astronomy API by Coordinates](#look-up-astronomy-api-by-coordinates)
      - [Look Up Astronomy API by IP Address](#look-up-astronomy-api-by-ip-address)
      - [Look Up Astronomy API by Location String](#look-up-astronomy-api-by-location-string)
    - [`astronomy-timeseries` Command](#astronomy-timeseries-command)
      - [`astronomy-timeseries` Usage](#astronomy-timeseries-usage)
      - [Flags for `astronomy-timeseries`](#flags-for-astronomy-timeseries)
      - [Get Astronomy Timeseries Info for an IP Address](#get-astronomy-timeseries-info-for-an-ip-address)
      - [Get Astronomy Timeseries about a Specific Lat and Lon](#get-astronomy-timeseries-about-a-specific-lat-and-lon)
      - [Get Astronomy Timeseries about a Specific Location](#get-astronomy-timeseries-about-a-specific-location)
    - [`parse-user-agent` Command](#parse-user-agent-command)
      - [`parse-user-agent` Usage](#parse-user-agent-usage)
      - [Flags for `parse-user-agent`](#flags-for-parse-user-agent)
      - [Parse a User Agent String](#parse-a-user-agent-string)
    - [`parse-bulk-user-agents` Command](#parse-bulk-user-agents-command)
      - [`parse-bulk-user-agents` Usage](#parse-bulk-user-agents-usage)
      - [Flags for `parse-bulk-user-agents`](#flags-for-parse-bulk-user-agents)
      - [Parse Multiple User Agent Strings](#parse-multiple-user-agent-strings)
- [License](#license)

## Requirements

- Go 1.26.12 or Go 1.27.5, or a newer patched stable version (only for building from source)
- API key from [IPGeolocation.io](https://ipgeolocation.io)

## Installation
### Go Install

To install `ipgeolocation` using `go install`, run:
```bash
go install github.com/IPGeolocation/cli/v2/cmd/ipgeolocation@latest
```

Make sure `$GOBIN` or `$GOPATH/bin` is in your `PATH`, then run:

```bash
ipgeolocation --help
```

### Download and Build from Source
```bash
git clone https://github.com/IPGeolocation/cli.git
cd cli
go build -o ipgeolocation ./cmd/ipgeolocation
./ipgeolocation --help
```
This builds `ipgeolocation` in the current folder. To run it from any folder, move it to a folder on your `PATH`.

To build release archives for all supported platforms, install `govulncheck` and run:

```bash
go install golang.org/x/vuln/cmd/govulncheck@v1.9.0
bash build-release.sh
```

The script runs tests, checks the source and each binary, and writes archives and `SHA256SUMS` to `dist/`. Tagged releases run the same checks before publishing.

For local HTTPS regression checks, install Node.js and Postman CLI 1.73.0, then run `node scripts/test-http.cjs`.

### Download Prebuilt Binaries

#### Overview
These are prebuilt binaries for the IPGeolocation.io CLI tool, version **2.2.1**. Users can download these files directly from [GitHub Releases](https://github.com/IPGeolocation/cli/releases) or from the table below without needing to build from source.

The CLI provides geolocation information, time zone, user-agent parsing, bulk IP lookups, and more.

#### Prebuilt Binaries

| Platform | Architecture | File Name / Download Link                                                                                                                             |
|----------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Linux    | amd64        | [**ipgeolocation-2.2.1-linux-amd64.tar.gz**](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/ipgeolocation-2.2.1-linux-amd64.tar.gz)   |
| Linux    | arm64        | [**ipgeolocation-2.2.1-linux-arm64.tar.gz**](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/ipgeolocation-2.2.1-linux-arm64.tar.gz)   |
| macOS    | amd64        | [**ipgeolocation-2.2.1-darwin-amd64.tar.gz**](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/ipgeolocation-2.2.1-darwin-amd64.tar.gz) |
| macOS    | arm64        | [**ipgeolocation-2.2.1-darwin-arm64.tar.gz**](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/ipgeolocation-2.2.1-darwin-arm64.tar.gz) |
| Windows  | amd64        | [**ipgeolocation-2.2.1-windows-amd64.zip**](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/ipgeolocation-2.2.1-windows-amd64.zip)     |

Archives include [SHA256SUMS](https://github.com/IPGeolocation/cli/releases/download/v2.2.1/SHA256SUMS) for download verification.

#### Installation Instructions

**Linux:**
1. Download the `.tar.gz` file for your architecture.
2. Extract it to a folder in your PATH, e.g., `/usr/local/bin`:
   ```bash
   tar -xzf ipgeolocation-2.2.1-linux-amd64.tar.gz -C /usr/local/bin
   ```
3. Rename the binary for simplicity:
   ```bash
   mv /usr/local/bin/ipgeolocation-2.2.1-linux-amd64 /usr/local/bin/ipgeolocation
   ```
4. Make the binary executable:
   ```bash
   chmod +x /usr/local/bin/ipgeolocation
   ```
5. Verify installation:
   ```bash
   ipgeolocation --help
   ```

**macOS:**
1. Download the `.tar.gz` file for your architecture (amd64 or arm64).
2. Extract to a folder in your PATH, e.g., `/usr/local/bin`:
   ```bash
   tar -xzf ipgeolocation-2.2.1-darwin-amd64.tar.gz -C /usr/local/bin
   ```
3. Rename the binary:
   ```bash
   mv /usr/local/bin/ipgeolocation-2.2.1-darwin-amd64 /usr/local/bin/ipgeolocation
   ```
4. Make executable:
   ```bash
   chmod +x /usr/local/bin/ipgeolocation
   ```
5. Verify installation:
   ```bash
   ipgeolocation --help
   ```

**Windows:**
1. Download the `.zip` file.
2. Extract the `ipgeolocation-2.2.1-windows-amd64.exe` to a folder included in your system `PATH`.
3. Rename the binary to `ipgeolocation.exe` for convenience.
4. Open Command Prompt and verify:
   ```cmd
   ipgeolocation --help
   ```

> [!NOTE]
> - Ensure execution permissions on Linux/macOS.
> - Recommended folder for binaries: `/usr/local/bin` or any folder in your PATH.
> - Prebuilt binaries include version **2.2.1** in their filename. Rename them after extraction for easier use.
> - For updates, check GitHub Releases.

### Troubleshooting
- **Command not found:** Ensure the binary is in a folder included in your `PATH`.
- **Execution permission error:** Run `chmod +x <binary>` on Linux/macOS.
- **Wrong architecture:** Download the binary matching your OS and CPU architecture.
- **Go install issues:** Use `GOPROXY=direct` if Go module proxy caching creates issues.

## APIs Documentation

The documentation below corresponds to the available APIs:
- [**Overview**](https://ipgeolocation.io/documentation.html)
- [**IP Geolocation API**](https://ipgeolocation.io/documentation/ip-location-api.html)
- [**IP Security API**](https://ipgeolocation.io/documentation/ip-security-api.html)
- [**ASN API**](https://ipgeolocation.io/documentation/asn-api.html)
- [**IP Abuse Contact API**](https://ipgeolocation.io/documentation/ip-abuse-contact-api.html)
- [**Time Zone API**](https://ipgeolocation.io/documentation/timezone-api.html)
- [**User Agent API**](https://ipgeolocation.io/documentation/user-agent-api.html)
- [**Astronomy API**](https://ipgeolocation.io/documentation/astronomy-api.html)

For a detailed comparison of what each plan offers, visit the [Pricing Page](https://ipgeolocation.io/pricing.html).

## Fields and Commands Availability
IPGeolocation.io offers a **free Developer plan** and **paid plans**. The availability of each command across plans is presented below.

| Sub Command              | Details                                                                                                                      | Free             | Paid |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------|:----:|:--------:|
| `config`                 | Set up and check API key.                                                                                                    |  ✔   |    ✔     |
| `my-ip`                  | Get the public IP address of the machine running the command. Does not require an API key.                                  |  ✔   |    ✔     |
| `ipgeo`                  | Get geolocation data for a single IP address, along with network, currency, abuse, time zone, security, ASN, user-agent, etc.  |  ✔   |    ✔     |
| `bulk-ip-geo`            | Get geolocation data for multiple IP addresses in a single API request, along with the same data as in `ipgeo`.                  |  ✖   |    ✔     |
| `ip-security`            | Get security intelligence (threat score, VPN, proxy, Tor, relay, bot, and cloud-provider detection) for an IP address. |  ✖   |    ✔     |
| `bulk-ip-security`       | Get security threat intelligence for multiple IP addresses, along with the same data as in `ip-security`.                        |  ✖   |    ✔     |
| `asn`                    | Get details of any AS number or IP address associated with an ASN.                                                                   |  ✖   |    ✔     |
| `abuse`                  | Get abuse reporting contact information for a given IP address.                                                              |  ✖   |    ✔     |
| `astronomy`              | Get sunrise, sunset, moonrise, moonset, and related data for a location.                                                     |  ✔   |    ✔     |
| `astronomy-timeseries`   | Get astronomy information for a given date range at once.                                                                      |  ✔   |    ✔     |
| `timezone`               | Get time zone details using IP address, city, coordinates, IATA, ICAO, UN/LOCODE, or time zone ID.                             |  ✔   |    ✔     |
| `time-conversion`        | Convert time between two specified time zones using city, coordinates, IATA, ICAO, UN/LOCODE, or time zone ID.                 |  ✔   |    ✔     |
| `parse-user-agent`       | Parse a single user-agent string.                                                                                              |  ✖   |    ✔     |
| `parse-bulk-user-agents` | Parse multiple user-agent strings at once.                                                                                    |  ✖   |    ✔     |

> [!TIP]
> The availability of fields in every API endpoint across free and paid plans is provided in the **_Reference Table_** within each respective API documentation. e.g., for the IP Geolocation API, please visit [IP Geolocation API](https://ipgeolocation.io/documentation/ip-location-api.html#reference-to-ip-geolocation-api-response).

## Authentication Setup
To authenticate API requests, you need to get an API key from [IPGeolocation.io](https://ipgeolocation.io/).

### How to Get Your API Key

1. **Sign up** here: [https://app.ipgeolocation.io/signup](https://app.ipgeolocation.io/signup)
2. If you signed up with an email address, verify it with the link we email you. Google and GitHub sign-ups skip this step.
3. **Log in** to your account: [https://app.ipgeolocation.io/login](https://app.ipgeolocation.io/login)
4. After logging in, navigate to your **Dashboard** to find your API key: [https://app.ipgeolocation.io/dashboard](https://app.ipgeolocation.io/dashboard)

### ApiKeyAuth
Once you've obtained the API key, configure your API client as follows:

The client must configure the authentication and authorization parameters in accordance with the API server security policy.
```bash
ipgeolocation config --apikey=<your-key>
```

## Global Flags
These flags are available for all commands:

| Flag         | Description                |
|--------------|----------------------------|
| `-h, --help` | Show help for the command. |
| `--timeout` | Maximum time for one API request. Default: `5m` (5 minutes). For a longer request, use `--timeout 10m`. |
| `--max-response-mb` | Maximum response size in MB. Default: `256`. For larger bulk results, use `--max-response-mb 512` or another positive whole number. |

> [!TIP]
> You can also check the version for `ipgeolocation` using the `--version` flag:

```bash
ipgeolocation --version
```

## Commands

### `config` Command
Configure your API key for **[IPGeolocation.io](https://ipgeolocation.io/)**.

#### `config` Usage
```bash
ipgeolocation config --apikey=<your-key>
```

#### Flags for `config`

| Flag       | Type   | Description                                                     |
|------------|--------|-----------------------------------------------------------------|
| `--apikey` | string | Your API key from [IPGeolocation.io](https://ipgeolocation.io). |

### `my-ip` Command

Get the public IP address of the machine running the command, as seen by the `ipgeolocation.io` API.

#### `my-ip` Usage

```bash
ipgeolocation my-ip [flags]
```

#### Flags for `my-ip`

| Flag       | Type   | Default  | Description                                              |
|------------|--------|----------|----------------------------------------------------------|
| `--output` | string | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`, `text`. |

> [!NOTE]
> - The `my-ip` command does not require an API key.
> - `getip` can be used as an alias for `my-ip`.

#### Get Your Public IP Address

```bash
ipgeolocation my-ip
```

Sample output:

```json
{
  "ip": "203.0.113.24"
}
```

Print only the IP address, which is useful in shell scripts:

```bash
MY_IP=$(ipgeolocation my-ip --output text)

echo "$MY_IP"
```

Sample output:

```text
203.0.113.24
```

### `ipgeo` Command
Look up geolocation information for a **single IP address or domain** from the `ipgeolocation.io` API.

#### `ipgeo` Usage
```bash
ipgeolocation ipgeo [flags]
```

#### Flags for `ipgeo`
| Flag         | Type     | Default  | Description                                                                     |
|--------------|----------|----------|---------------------------------------------------------------------------------|
| `--ip`       | string   | `""`     | IPv4, IPv6, or domain name (e.g. `8.8.8.8`, `google.com`).                      |
| `--include`  | string[] | `[]`     | Include extra fields (e.g. `hostname,geo_accuracy,dma_code,security,abuse,user_agent`). |
| `--fields`   | string[] | `[]`     | Return only specific fields (e.g. `location,asn.organization`).         |
| `--exclude`  | string[] | `[]`     | Exclude fields from output. `--excludes` is also accepted.                      |
| `--lang`     | string   | `""`     | Response language.                                                              |
| `--output`   | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.                                |

> [!NOTE]
> Available language options are listed in [Response in multiple languages](https://ipgeolocation.io/documentation/ip-location-api.html#response-in-multiple-languages)

#### Free Plan Examples
Get info about your current IP:
```bash
ipgeolocation ipgeo
```

##### Get Default Fields in Free Plan
Look up a specific IP:
```bash
ipgeolocation ipgeo --ip 8.8.8.8
```
Sample output:
```json
{
  "ip": "8.8.8.8",
  "asn": {
    "as_number": "AS15169",
    "country": "US",
    "organization": "Google LLC"
  },
  "country_metadata": {
    "calling_code": "+1",
    "languages": [
      "en-US",
      "es-US",
      "haw",
      "fr"
    ],
    "tld": ".us"
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "symbol": "$"
  },
  "location": {
    "city": "Mountain View",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_capital": "Washington, D.C.",
    "country_code2": "US",
    "country_code3": "USA",
    "country_emoji": "🇺🇸",
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "district": "Santa Clara",
    "geoname_id": "6301403",
    "is_eu": false,
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "state_code": "US-CA",
    "state_prov": "California",
    "zipcode": "94043-1351"
  },
  "time_zone": {
    "current_time": "2026-03-03 03:01:15.329-0800",
    "current_time_unix": 1772535675.329,
    "current_tz_abbreviation": "PST",
    "current_tz_full_name": "Pacific Standard Time",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 09:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 10:00"
    },
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "is_dst": false,
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -8,
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time"
  }
}
```

Filtering response with the use of `--fields` and `--exclude`:
```bash
ipgeolocation ipgeo --ip 8.8.8.8 --fields=location --exclude location.continent_code,location.continent_name
```
Sample output:
```json
{
  "ip": "8.8.8.8",
  "location": {
    "city": "Mountain View",
    "country_capital": "Washington, D.C.",
    "country_code2": "US",
    "country_code3": "USA",
    "country_emoji": "🇺🇸",
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "district": "Santa Clara",
    "geoname_id": "6301403",
    "is_eu": false,
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "state_code": "US-CA",
    "state_prov": "California",
    "zipcode": "94043-1351"
  }
}
```

#### Paid Plan Examples
##### Get Default Fields in Paid Plan
Look up a domain name with default fields
```bash
ipgeolocation ipgeo --ip google.com
```
Sample output:
```json
{
  "asn": {
    "as_number": "AS15169",
    "country": "US",
    "date_allocated": "2000-03-30",
    "domain": "google.com",
    "organization": "Google LLC",
    "rir": "ARIN",
    "type": "BUSINESS"
  },
  "company": {
    "domain": "google.com",
    "name": "Google LLC",
    "type": "HOSTING"
  },
  "country_metadata": {
    "calling_code": "+65",
    "languages": [
      "cmn",
      "en-SG",
      "ms-SG",
      "ta-SG",
      "zh-SG"
    ],
    "tld": ".sg"
  },
  "currency": {
    "code": "SGD",
    "name": "Singapore Dollar",
    "symbol": "S$"
  },
  "domain": "google.com",
  "ip": "142.250.4.100",
  "location": {
    "city": "Singapore",
    "continent_code": "AS",
    "continent_name": "Asia",
    "country_capital": "Singapore",
    "country_code2": "SG",
    "country_code3": "SGP",
    "country_emoji": "🇸🇬",
    "country_flag": "https://ipgeolocation.io/static/flags/sg_64.png",
    "country_name": "Singapore",
    "country_name_official": "Republic of Singapore",
    "district": "Singapore",
    "geoname_id": "6951474",
    "is_eu": false,
    "latitude": "1.29041",
    "longitude": "103.85211",
    "state_code": "SG-01",
    "state_prov": "Central Singapore Community Development Council",
    "zipcode": "17"
  },
  "network": {
    "cdn_provider_name": "Cloudflare",
    "connection_type": "",
    "is_anycast": false,
    "is_cdn": true,
    "route": "142.250.4.0/24"
  },
  "time_zone": {
    "current_time": "2026-03-03 19:03:29.994+0800",
    "current_time_unix": 1772535809.994,
    "current_tz_abbreviation": "SGT",
    "current_tz_full_name": "Singapore Standard Time",
    "dst_end": {},
    "dst_exists": false,
    "dst_savings": 0,
    "dst_start": {},
    "dst_tz_abbreviation": "",
    "dst_tz_full_name": "",
    "is_dst": false,
    "name": "Asia/Singapore",
    "offset": 8,
    "offset_with_dst": 8,
    "standard_tz_abbreviation": "SGT",
    "standard_tz_full_name": "Singapore Standard Time"
  }
}
```
##### Retrieving Geolocation Data in Multiple Languages
To return the geolocation data for `2001:4230:4890::1` in French, use `--lang fr`.
```bash
ipgeolocation ipgeo --ip 2001:4230:4890::1 --lang fr
```

Sample output:
```json
{
  "asn": {
    "as_number": "AS0",
    "country": "",
    "date_allocated": "",
    "domain": "",
    "organization": "",
    "rir": "",
    "type": ""
  },
  "company": {
    "domain": "afrinic.net",
    "name": "African Network Information Center AfriNIC Ltd",
    "type": "BUSINESS"
  },
  "country_metadata": {
    "calling_code": "+230",
    "languages": [
      "en-MU",
      "bho",
      "fr"
    ],
    "tld": ".mu"
  },
  "currency": {
    "code": "MUR",
    "name": "Mauritius Rupee",
    "symbol": "₨"
  },
  "ip": "2001:4230:4890:0:0:0:0:1",
  "location": {
    "city": "Quatre Bornes",
    "continent_code": "AF",
    "continent_name": "Afrique",
    "country_capital": "Port Louis",
    "country_code2": "MU",
    "country_code3": "MUS",
    "country_emoji": "🇲🇺",
    "country_flag": "https://ipgeolocation.io/static/flags/mu_64.png",
    "country_name": "Maurice",
    "country_name_official": "",
    "district": "Quatre Bornes",
    "geoname_id": "1106777",
    "is_eu": false,
    "latitude": "-20.24304",
    "longitude": "57.49631",
    "state_code": "MU-PW",
    "state_prov": "Wilhems des plaines",
    "zipcode": "72201"
  },
  "network": {
    "cdn_provider_name": "Cloudflare",
    "connection_type": "",
    "is_anycast": false,
    "is_cdn": true,
    "route": ""
  },
  "time_zone": {
    "current_time": "2026-03-03 15:04:29.479+0400",
    "current_time_unix": 1772535869.479,
    "current_tz_abbreviation": "MUT",
    "current_tz_full_name": "Mauritius Standard Time",
    "dst_end": {},
    "dst_exists": false,
    "dst_savings": 0,
    "dst_start": {},
    "dst_tz_abbreviation": "",
    "dst_tz_full_name": "",
    "is_dst": false,
    "name": "Indian/Mauritius",
    "offset": 4,
    "offset_with_dst": 4,
    "standard_tz_abbreviation": "MUT",
    "standard_tz_full_name": "Mauritius Standard Time"
  }
}
```

##### Include Hostname and User Agent
```bash
ipgeolocation ipgeo --ip 219.100.37.207 --include hostname,user_agent
```
Sample output:
```json
{
  "asn": {
    "as_number": "AS36599",
    "country": "US",
    "date_allocated": "2017-01-25",
    "domain": "rt.open.ad.jp",
    "organization": "SoftEther Telecommunication Research Institute, LLC",
    "rir": "ARIN",
    "type": "ISP"
  },
  "company": {
    "domain": "softether.co.jp",
    "name": "SoftEther Corporation",
    "type": "BUSINESS"
  },
  "country_metadata": {
    "calling_code": "+81",
    "languages": [
      "ja"
    ],
    "tld": ".jp"
  },
  "currency": {
    "code": "JPY",
    "name": "Yen",
    "symbol": "¥"
  },
  "hostname": "public-vpn-13-15.vpngate.v4.open.ad.jp",
  "ip": "219.100.37.207",
  "location": {
    "city": "Tokyo",
    "continent_code": "AS",
    "continent_name": "Asia",
    "country_capital": "Tokyo",
    "country_code2": "JP",
    "country_code3": "JPN",
    "country_emoji": "🇯🇵",
    "country_flag": "https://ipgeolocation.io/static/flags/jp_64.png",
    "country_name": "Japan",
    "country_name_official": "Japan",
    "district": "Koto",
    "geoname_id": "12149683",
    "is_eu": false,
    "latitude": "35.68467",
    "longitude": "139.80881",
    "state_code": "JP-13",
    "state_prov": "Tokyo Metropolis",
    "zipcode": "135-0022"
  },
  "network": {
    "cdn_provider_name": "Cloudflare",
    "connection_type": "",
    "is_anycast": false,
    "is_cdn": true,
    "route": "219.100.37.0/24"
  },
  "time_zone": {
    "current_time": "2026-03-03 20:05:37.058+0900",
    "current_time_unix": 1772535937.058,
    "current_tz_abbreviation": "JST",
    "current_tz_full_name": "Japan Standard Time",
    "dst_end": {},
    "dst_exists": false,
    "dst_savings": 0,
    "dst_start": {},
    "dst_tz_abbreviation": "",
    "dst_tz_full_name": "",
    "is_dst": false,
    "name": "Asia/Tokyo",
    "offset": 9,
    "offset_with_dst": 9,
    "standard_tz_abbreviation": "JST",
    "standard_tz_full_name": "Japan Standard Time"
  },
  "user_agent": {
    "device": {
      "brand": "GO",
      "cpu": "Unknown",
      "name": "GO Http Client",
      "type": "Robot"
    },
    "engine": {
      "name": "Go-http-client",
      "type": "Robot",
      "version": "2.0",
      "version_major": "2"
    },
    "name": "Go-http-client",
    "operating_system": {
      "build": "??",
      "name": "Cloud",
      "type": "Cloud",
      "version": "??",
      "version_major": "??"
    },
    "type": "Robot",
    "user_agent_string": "Go-http-client/2.0",
    "version": "2.0",
    "version_major": "2"
  }
}
```
> [!NOTE]
>
> The IP Geolocation API supports hostname lookup for all paid subscriptions. However, this is not included by default. To enable hostname resolution, use the `--include` parameter with one of the following options:
>
> - `hostname`: Performs a quick lookup using the internal hostname database. If no match is found, the IP is returned as-is. This is fast but may produce incomplete results.
> - `liveHostname`: Queries live sources for accurate hostname resolution. This may increase response time.
> - `hostnameFallbackLive`: Attempts the internal database first, and falls back to live sources if no result is found. This option balances speed and reliability.

##### Include DMA, Abuse and Security
```bash
ipgeolocation ipgeo --ip 8.8.8.8 --include dma_code,abuse,security
```

Sample output:
```json
{
  "abuse": {
    "address": "1600 Amphitheatre Parkway\nMountain View\nCA\n94043\nUnited States",
    "country": "",
    "emails": [
      "network-abuse@google.com"
    ],
    "kind": "group",
    "name": "Abuse",
    "organization": "Abuse",
    "phone_numbers": [
      "+1-650-253-0000"
    ],
    "route": "8.8.8.0/24"
  },
  "asn": {
    "as_number": "AS15169",
    "country": "US",
    "date_allocated": "2000-03-30",
    "domain": "google.com",
    "organization": "Google LLC",
    "rir": "ARIN",
    "type": "BUSINESS"
  },
  "company": {
    "domain": "google.com",
    "name": "Google LLC",
    "type": "HOSTING"
  },
  "country_metadata": {
    "calling_code": "+1",
    "languages": [
      "en-US",
      "es-US",
      "haw",
      "fr"
    ],
    "tld": ".us"
  },
  "currency": {
    "code": "USD",
    "name": "US Dollar",
    "symbol": "$"
  },
  "ip": "8.8.8.8",
  "location": {
    "city": "Mountain View",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_capital": "Washington, D.C.",
    "country_code2": "US",
    "country_code3": "USA",
    "country_emoji": "🇺🇸",
    "country_flag": "https://ipgeolocation.io/static/flags/us_64.png",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "district": "Santa Clara",
    "dma_code": "807",
    "geoname_id": "6301403",
    "is_eu": false,
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "state_code": "US-CA",
    "state_prov": "California",
    "zipcode": "94043-1351"
  },
  "network": {
    "cdn_provider_name": "Cloudflare",
    "connection_type": "",
    "is_anycast": true,
    "is_cdn": true,
    "route": "8.8.8.0/24"
  },
  "security": {
    "bot_confidence_score": 70,
    "bot_last_seen": "2026-03-03",
    "bot_operator_name": "OpenAI",
    "bot_type": "ai_crawler",
    "cloud_provider_name": "Google LLC",
    "corporate_gateway_provider_name": "Zscaler",
    "corporate_gateway_type": "secure_web_gateway",
    "is_anonymous": false,
    "is_bot": true,
    "is_cloud_provider": true,
    "is_corporate_gateway": true,
    "is_known_attacker": false,
    "is_known_good_bot": true,
    "is_proxy": false,
    "is_relay": false,
    "is_residential_proxy": false,
    "is_spam": false,
    "is_tor": false,
    "is_vpn": false,
    "proxy_confidence_score": 0,
    "proxy_days_seen_30d": 0,
    "proxy_days_seen_7d": 0,
    "proxy_last_seen": "",
    "proxy_provider_count_30d": 0,
    "proxy_provider_names": [],
    "relay_provider_name": "",
    "threat_score": 5,
    "vpn_confidence_score": 0,
    "vpn_last_seen": "",
    "vpn_provider_names": []
  },
  "time_zone": {
    "current_time": "2026-03-03 03:06:38.417-0800",
    "current_time_unix": 1772535998.417,
    "current_tz_abbreviation": "PST",
    "current_tz_full_name": "Pacific Standard Time",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 09:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 10:00"
    },
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "is_dst": false,
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -8,
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time"
  }
}
```

> [!NOTE]
> All features available on the free plan are also included in paid plans.

##### Get Only Specific Fields in YAML
```bash
ipgeolocation ipgeo --ip 1.1.1.1 --fields location --include dma_code,geo_accuracy --output yaml
```
Sample response:
```yaml
ip: 1.1.1.1
location:
    accuracy_radius: "27.276"
    city: South Brisbane
    confidence: low
    continent_code: OC
    continent_name: Oceania
    country_capital: Canberra
    country_code2: AU
    country_code3: AUS
    country_emoji: "\U0001F1E6\U0001F1FA"
    country_flag: https://ipgeolocation.io/static/flags/au_64.png
    country_name: Australia
    country_name_official: Commonwealth of Australia
    district: Brisbane
    dma_code: ""
    geoname_id: "10113228"
    is_eu: false
    latitude: "-27.47306"
    locality: South Brisbane
    longitude: "153.01421"
    state_code: AU-QLD
    state_prov: Queensland
    zipcode: "4101"

```
Similarly, `raw`, `table` and `pretty` formats are also available. Or one can parse the simple response with `| jq`.

### `bulk-ip-geo` Command
Look up geolocation information for **multiple IP addresses** in one request.

#### `bulk-ip-geo` Usage
```bash
ipgeolocation bulk-ip-geo [flags]
```

#### Flags for `bulk-ip-geo`

| Flag            | Type     | Default  | Description                                                   |
|-----------------|----------|----------|---------------------------------------------------------------|
| `--ips`         | string[] | `[]`     | Comma-separated list of IPs. Example: `--ips 8.8.8.8,1.1.1.1` |
| `--file`        | string   | `""`     | Path to a text file containing IPs (one per line).            |
| `--include`     | string[] | `[]`     | Include modules not returned by default (e.g. `security,abuse`). |
| `--exclude`     | string[] | `[]`     | Exclude fields (e.g. `currency`).                             |
| `--fields`      | string[] | `[]`     | Return only specific fields (e.g. `location,time_zone`).      |
| `--lang`        | string   | `""`     | Response language (if supported).                             |
| `--output`      | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.              |
| `--output-file` | string   | `""`     | Save output to a file. Writes `.csv` with `--output csv`, otherwise `.json`; the extension is added only if the name lacks it. Example: `--output-file results` or `--output-file results.csv`    |


For further information, please visit [IP Geolocation API Documentation](https://ipgeolocation.io/documentation/ip-location-api.html).

Look up 3 IP addresses:
```bash
ipgeolocation bulk-ip-geo --ips 8.8.8.8,1.1.1.1,192.30.253.112
```

Look up from a file:
```bash
ipgeolocation bulk-ip-geo --file=ips.txt --output-file results
```

Results will be written to the `results.json` file.

> [!NOTE]
> Use the `--include`, `--exclude`, and `--fields` flags the same way as with `ipgeo`.

Output as YAML:
```bash
ipgeolocation bulk-ip-geo --ips=8.8.8.8 --output=yaml
```

Save results to JSON file:
```bash
ipgeolocation bulk-ip-geo --ips=8.8.8.8,1.1.1.1 --output-file=output.json
```

Results will be written to the `output.json` file. The `.json` is not added twice, because the name already ends in it.

#### Output Formats
- **pretty** (default): Human-readable formatted JSON.  
- **raw**: Raw API response.  
- **table**: Tabular display of common fields.  
- **yaml**: YAML-formatted output.  
- **csv**: Spreadsheet-friendly CSV. See [CSV Output](#csv-output).  
- **file**: If `--output-file` is provided, results are saved to a file. With `--output csv` the file is `.csv`; otherwise it is `.json`. The extension is appended only when the name does not already end in it, so `results` and `results.csv` both save to `results.csv`.  

### CSV Output
Lookup and parsing commands accept `--output csv`, which renders the response as CSV for spreadsheets, `awk`, `cut`, or a database import. The `config` command manages your API key and prints a status message.

```bash
ipgeolocation ipgeo --ip 8.8.8.8 --output csv
```
Sample output:
```csv
asn.as_number,asn.country,asn.organization,country_metadata.calling_code,country_metadata.languages,currency.code,ip,location.city,location.is_eu,location.latitude,time_zone.name,time_zone.offset
AS15169,US,Google LLC,+1,en-US|es-US|haw|fr,USD,8.8.8.8,Mountain View,false,37.42240,America/Los_Angeles,-8
```

How a response becomes CSV:

| Response shape | CSV result |
|---|---|
| A top-level array, as the bulk commands return | One row per record |
| Anything else | A single row |
| A nested object | Dotted column names, e.g. `location.city` |
| An array of scalars | Joined into one cell with `\|`, e.g. `en-US\|es-US\|haw` |
| An array of objects | A column per element, e.g. `routes.0.prefix` |
| `null`, `[]` or `{}` | An empty cell |

Notes:
- Columns are the union of the fields of every row, sorted by name, so the same response always produces the same file. Where one record lacks a field another has, its cell is empty.
- Numbers are written exactly as the API returned them, so Unix timestamps and long identifiers keep every digit.
- Values containing a comma, quote, or newline are quoted per RFC 4180. A value that itself contains `|` is indistinguishable from the array separator.
- A value beginning with `=`, `@`, a tab, or a carriage return is prefixed with `'` so a spreadsheet does not run it as a formula, as is any value that starts with `+` or `-` and isn't plain data, such as `+SUM(A1)` or `+1+SUM(2,3)`. A signed number, a DST duration, and a sign on its own are data and are left alone, so a `-122.08421` coordinate, a `-8` offset, a `+1` calling code, the `+1.00H` and `-1.00H` DST durations, and the lone `-` the astronomy endpoint reports for an absent `sun_status` or `moon_status` all stay exactly as the API sent them. Phone numbers are text, so a `phone_numbers` cell that starts with `+` always gets the `'`, whether it holds one number or several, as in `'+61738583100` and `'+1-650-253-0000`. Strip that one leading `'` to read the numbers back.

Save CSV straight to a file with `--output-file` on the bulk commands:
```bash
ipgeolocation bulk-ip-geo --file=ips.txt --output csv --output-file results
```
This writes `results.csv`. Passing `--output-file results.csv` writes the same file; the extension is added only when it is missing. Without `--output csv` the same flag writes `results.json`.

For the other commands, redirect the output:
```bash
ipgeolocation ipgeo --ip 8.8.8.8 --output csv > ipgeo.csv
```


### `ip-security` Command
Look up IP security information using the `ipgeolocation.io` API.

#### `ip-security` Usage
```bash
ipgeolocation ip-security [flags]
```

#### Flags for `ip-security`
| Flag         | Type     | Default  | Description                                                    |
|--------------|----------|----------|----------------------------------------------------------------|
| `--ip`       | string   | `""`     | IPv4 or IPv6 address.                                          |
| `--exclude`  | string[] | `[]`     | Exclude fields from output.                                    |
| `--fields`   | string[] | `[]`     | Return only specific fields (e.g. `security.threat_score`). |
| `--output`   | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.               |               

> [!NOTE]
> The IP Security API is only available on paid plans.

#### Get Default Fields in `ip-security`
Get info about your current IP:
```bash
ipgeolocation ip-security
```

Look up a specific IP:
```bash
ipgeolocation ip-security --ip 2.56.188.34
```
Sample output:
```json

{
  "ip": "2.56.188.34",
  "security": {
    "bot_confidence_score": 0,
    "bot_last_seen": "",
    "bot_operator_name": "",
    "bot_type": "",
    "cloud_provider_name": "Clouvider Limited",
    "corporate_gateway_provider_name": "",
    "corporate_gateway_type": "",
    "is_anonymous": true,
    "is_bot": false,
    "is_cloud_provider": true,
    "is_corporate_gateway": false,
    "is_known_attacker": true,
    "is_known_good_bot": false,
    "is_proxy": false,
    "is_relay": false,
    "is_residential_proxy": false,
    "is_spam": false,
    "is_tor": false,
    "is_vpn": true,
    "proxy_confidence_score": 0,
    "proxy_days_seen_30d": 0,
    "proxy_days_seen_7d": 0,
    "proxy_last_seen": "",
    "proxy_provider_count_30d": 0,
    "proxy_provider_names": [],
    "relay_provider_name": "",
    "threat_score": 80,
    "vpn_confidence_score": 70,
    "vpn_last_seen": "",
    "vpn_provider_names": []
  }
}

```



For full API specifications, refer to the [official IP Security API documentation](https://ipgeolocation.io/documentation/ip-security-api.html).

#### Request with Field Filtering `ip-security`
```bash
ipgeolocation ip-security --ip 195.154.221.54 --fields security.is_tor,security.is_proxy,security.is_bot,security.is_spam
```
Sample output:
```json
{
  "ip": "195.154.221.54",
  "security": {
    "is_bot": false,
    "is_proxy": false,
    "is_spam": false,
    "is_tor": false
  }
}
```

### `bulk-ip-security` Command

Look up IP security information for **multiple IP addresses** in one request. 

#### `bulk-ip-security` Usage
```bash
ipgeolocation bulk-ip-security [flags]
```

#### Flags for `bulk-ip-security`
| Flag            | Type     | Default  | Description                                                    |
|-----------------|----------|----------|----------------------------------------------------------------|
| `--ips`         | string[] | `[]`     | Comma-separated list of IPs. Example: `--ips 8.8.8.8,1.1.1.1` |
| `--file`        | string   | `""`     | Path to a text file containing IPs (one per line).             |
| `--exclude`     | string[] | `[]`     | Exclude fields (e.g. `security.is_tor`).                              |
| `--fields`      | string[] | `[]`     | Return only specific fields (e.g. `security.threat_score`).                 |
| `--output`      | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.               |
| `--output-file` | string   | `""`     | Save output to a file. Writes `.csv` with `--output csv`, otherwise `.json`; the extension is added only if the name lacks it. Example: `--output-file results` or `--output-file results.csv`     |

#### `bulk-ip-security` Examples
Look up 3 IP addresses:
```bash
ipgeolocation bulk-ip-security --ips 8.8.8.8,1.1.1.1,192.30.253.112
```

Look up from a file:
```bash
ipgeolocation bulk-ip-security --file=ips.txt --output-file=output
```

Results will be written to the `output.json` file.

Output as YAML:
```bash
ipgeolocation bulk-ip-security --ips=8.8.8.8 --output=yaml
```

Save results to a JSON file:
```bash
ipgeolocation bulk-ip-security --ips=8.8.8.8,1.1.1.1 --output-file=output
```

For further information, please visit [Bulk IP Security API Documentation](https://ipgeolocation.io/documentation/ip-security-api.html#bulk-ip-security-lookup-endpoint).

### `asn` Command
Look up ASN (Autonomous System Number) information using the `ipgeolocation.io` API.

#### `asn` Usage
```bash
ipgeolocation asn [flags]
```

#### Flags for `asn`
| Flag         | Type     | Default  | Description                                                                             |
|--------------|----------|----------|-----------------------------------------------------------------------------------------|
| `--ip`       | string   | `""`     | IPv4 or IPv6 address.                                                                   |
| `--asn`      | string   | `""`     | AS number, with or without the AS prefix (e.g. `15169` or `AS15169`).                   |
| `--include`  | string[] | `[]`     | Include extra fields in output (e.g., `peers,downstreams,upstreams,routes,whois_response`).     |
| `--exclude`  | string[] | `[]`     | Exclude fields from output.                                                             |
| `--fields`   | string[] | `[]`     | Return only specific fields (e.g. `ip,asn.organization`).                               |
| `--output`   | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.                                        |

> [!NOTE]
> The ASN API is only available on paid plans.

#### Get ASN Information of Your IP
Get ASN information about your current IP address:
```bash
ipgeolocation asn
```

#### Get ASN Information by AS Number
Look up a specific ASN. The AS number can be prefixed with 'AS' or 'as':
```bash
ipgeolocation asn --asn 15169
```
Sample output:
```json
{
  "asn": {
    "as_number": "AS15169",
    "organization": "Google LLC",
    "country": "US",
    "asn_name": "GOOGLE",
    "type": "BUSINESS",
    "domain": "google.com",
    "date_allocated": "",
    "allocation_status": "",
    "num_of_ipv4_routes": "1026",
    "num_of_ipv6_routes": "106",
    "rir": "ARIN"
  }
}
```

#### Combine All Objects Using Include
Look up a specific ASN, including additional fields:
```bash
ipgeolocation asn --asn 12 --include routes,peers,upstreams,downstreams,whois_response
```
Sample output:
```json
{
  "asn": {
    "as_number": "AS12",
    "organization": "New York University",
    "country": "US",
    "asn_name": "NYU-DOMAIN",
    "type": "EDUCATION",
    "domain": "nyu.edu",
    "date_allocated": "",
    "allocation_status": "",
    "num_of_ipv4_routes": "11",
    "num_of_ipv6_routes": "1",
    "rir": "ARIN",
    "routes": [
      "192.76.177.0/24",
      "...",
      "216.165.103.0/24"
    ],
    "upstreams": [
      {
        "as_number": "AS3269",
        "description": "Telecom Italia S.p.A.",
        "country": "IT"
      },
      "...",
      {
        "as_number": "AS137",
        "description": "Consortium GARR",
        "country": "IT"
      }
    ],
    "downstreams": [
      {
        "as_number": "AS394666",
        "description": "NYU Langone Health",
        "country": "US"
      },
      {
        "as_number": "AS54965",
        "description": "Polytechnic Institute of NYU",
        "country": "US"
      }
    ],
    "peers": [
      {
        "as_number": "AS3269",
        "description": "Telecom Italia S.p.A.",
        "country": "IT"
      },
      "...",
      {
        "as_number": "AS54965",
        "description": "Polytechnic Institute of NYU",
        "country": "US"
      }
    ],
    "whois_response": "<raw-whois-response>"
  }
}
```

Exclude unnecessary fields:
```bash
ipgeolocation asn --ip 8.8.8.8 --exclude asn.date_allocated,asn.allocation_status
```
Sample output:
```json
{
  "asn": {
    "as_number": "AS15169",
    "asn_name": "GOOGLE",
    "country": "US",
    "domain": "google.com",
    "num_of_ipv4_routes": "1024",
    "num_of_ipv6_routes": "135",
    "organization": "Google LLC",
    "rir": "ARIN",
    "type": "BUSINESS"
  },
  "ip": "8.8.8.8"
}
```

Get only specific fields in table format:
```bash
ipgeolocation asn --ip 8.8.8.8 --include downstreams --fields asn.organization,asn.country,asn.downstreams --output table
```

Output as YAML:
```bash
ipgeolocation asn --ip 8.8.8.8 --output=yaml
```

For further information, please visit [ASN API Documentation](https://ipgeolocation.io/documentation/asn-api.html).

### `abuse` Command
Look up IP abuse contact information using the `ipgeolocation.io` API.

#### `abuse` Usage
```bash
ipgeolocation abuse [flags]
```

#### Flags for `abuse`
| Flag         | Type     | Default  | Description                                           |
|--------------|----------|----------|-------------------------------------------------------|
| `--ip`       | string   | `""`     | IPv4 or IPv6 address.                                 |
| `--exclude`  | string[] | `[]`     | Exclude fields from output.                           |
| `--fields`   | string[] | `[]`     | Return only specific fields (e.g. `ip,abuse.organization`). |
| `--output`   | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`.      |

> [!NOTE]
> The Abuse Contact API is only available on paid plans.

#### Get Abuse Info about Your Current IP
```bash
ipgeolocation abuse
```

#### Look Up a Specific IP
```bash
ipgeolocation abuse --ip 8.8.8.8
```

#### Exclude Unnecessary Fields
```bash
ipgeolocation abuse --ip 8.8.8.8 --exclude abuse.emails
```

#### Look Up Abuse Contact with Specific Fields
```bash
ipgeolocation abuse --ip 8.8.8.8 --fields abuse.emails --output table
```
Sample output:
```text
Ip                  : 8.8.8.8
Abuse:
  Emails:
    [0]:
      network-abuse@google.com
```

Get output as YAML:
```bash
ipgeolocation abuse --ip 8.8.8.8 --output=yaml
```
Sample output:
```yaml
abuse:
    address: |-
        1600 Amphitheatre Parkway
        Mountain View
        CA
        94043
        United States
    country: ""
    emails:
        - network-abuse@google.com
    kind: group
    name: Abuse
    organization: Abuse
    phone_numbers:
        - +1-650-253-0000
    route: 8.8.8.0/24
ip: 8.8.8.8
```

For further information, please visit [Abuse API Documentation](https://ipgeolocation.io/documentation/ip-abuse-contact-api.html).

### `timezone` Command
Look up time zone information using the `ipgeolocation.io` API with different query types like IP address, latitude/longitude, and time zone ID.

For full API specifications, refer to the [Time Zone API documentation](https://ipgeolocation.io/documentation/timezone-api.html).

#### `timezone` Usage
```bash
ipgeolocation timezone [flags]
```

#### Flags for `timezone`
| Flag          | Type    | Default  | Description                                      |
|---------------|---------|----------|--------------------------------------------------|
| `--ip`        | string  | `""`     | IPv4 or IPv6 address.                            |
| `--tz`        | string  | `""`     | IANA time zone identifier.                       |
| `--location`  | string  | `""`     | Location name (e.g. New York)                    |
| `--latitude`  | float64 | `0`      | Latitude (e.g. 37.7749).                         |
| `--longitude` | float64 | `0`      | Longitude (e.g., -122.4194).                      |
| `--lang`      | string  | `""`     | Response language (if supported).                |
| `--iata`      | string  | `""`     | IATA code (e.g. DXB).                            |
| `--icao`      | string  | `""`     | ICAO code (e.g. KATL).                           |
| `--lo`        | string  | `""`     | LO code (e.g. DEBER).                            |
| `--output`    | string  | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

#### Get Time Zone Info about Your Current IP
```bash
ipgeolocation timezone
```

#### Get Timezone for a Specific IP Address
```bash
ipgeolocation timezone --ip 8.8.8.8
```
Sample output:
```json
{
  "ip": "8.8.8.8",
  "location": {
    "city": "Mountain View",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "district": "Santa Clara",
    "is_eu": false,
    "latitude": "37.42240",
    "longitude": "-122.08421",
    "state_code": "US-CA",
    "state_prov": "California",
    "zipcode": "94043-1351"
  },
  "time_zone": {
    "current_time": "2026-03-03 03:22:55.618-0800",
    "current_time_unix": 1772536975.618,
    "current_tz_abbreviation": "PST",
    "current_tz_full_name": "Pacific Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 03:22:55",
    "date_time_txt": "Tuesday, March 03, 2026 03:22:55",
    "date_time_wti": "Tue, 03 Mar 2026 03:22:55 -0800",
    "date_time_ymd": "2026-03-03T03:22:55-0800",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 09:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 10:00"
    },
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "is_dst": false,
    "month": 3,
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -8,
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time",
    "time_12": "03:22:55 AM",
    "time_24": "03:22:55",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```

#### Get Timezone by Timezone Name
```bash
ipgeolocation timezone --tz America/New_York
```
Sample output:
```json
{
  "time_zone": {
    "current_time": "2026-03-03 06:23:30.451-0500",
    "current_time_unix": 1772537010.451,
    "current_tz_abbreviation": "EST",
    "current_tz_full_name": "Eastern Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 06:23:30",
    "date_time_txt": "Tuesday, March 03, 2026 06:23:30",
    "date_time_wti": "Tue, 03 Mar 2026 06:23:30 -0500",
    "date_time_ymd": "2026-03-03T06:23:30-0500",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 06:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 07:00"
    },
    "dst_tz_abbreviation": "EDT",
    "dst_tz_full_name": "Eastern Daylight Time",
    "is_dst": false,
    "month": 3,
    "name": "America/New_York",
    "offset": -5,
    "offset_with_dst": -5,
    "standard_tz_abbreviation": "EST",
    "standard_tz_full_name": "Eastern Standard Time",
    "time_12": "06:23:30 AM",
    "time_24": "06:23:30",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```

#### Get Timezone from Any Address
```bash
ipgeolocation timezone --location "New York, USA"
```

Sample output:
```json
{
  "location": {
    "city": "Syracuse",
    "country_name": "United States",
    "latitude": "43.06923",
    "locality": "Destiny USA Mall",
    "location_string": "New York, USA",
    "longitude": "-76.17249",
    "state_prov": "New York"
  },
  "time_zone": {
    "current_time": "2026-03-03 06:24:17.824-0500",
    "current_time_unix": 1772537057.824,
    "current_tz_abbreviation": "EST",
    "current_tz_full_name": "Eastern Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 06:24:17",
    "date_time_txt": "Tuesday, March 03, 2026 06:24:17",
    "date_time_wti": "Tue, 03 Mar 2026 06:24:17 -0500",
    "date_time_ymd": "2026-03-03T06:24:17-0500",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 06:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 07:00"
    },
    "dst_tz_abbreviation": "EDT",
    "dst_tz_full_name": "Eastern Daylight Time",
    "is_dst": false,
    "month": 3,
    "name": "America/New_York",
    "offset": -5,
    "offset_with_dst": -5,
    "standard_tz_abbreviation": "EST",
    "standard_tz_full_name": "Eastern Standard Time",
    "time_12": "06:24:17 AM",
    "time_24": "06:24:17",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```

#### Get Timezone from Location Coordinates
```bash
ipgeolocation timezone --latitude 37.7749 --longitude -122.4194
```
Sample output:
```json
{
  "time_zone": {
    "current_time": "2026-03-03 03:25:00.249-0800",
    "current_time_unix": 1772537100.249,
    "current_tz_abbreviation": "PST",
    "current_tz_full_name": "Pacific Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 03:25:00",
    "date_time_txt": "Tuesday, March 03, 2026 03:25:00",
    "date_time_wti": "Tue, 03 Mar 2026 03:25:00 -0800",
    "date_time_ymd": "2026-03-03T03:25:00-0800",
    "dst_end": {
      "date_time_after": "2026-11-01 TIME 01:00",
      "date_time_before": "2026-11-01 TIME 02:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-11-01 TIME 09:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-08 TIME 03:00",
      "date_time_before": "2026-03-08 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-08 TIME 10:00"
    },
    "dst_tz_abbreviation": "PDT",
    "dst_tz_full_name": "Pacific Daylight Time",
    "is_dst": false,
    "month": 3,
    "name": "America/Los_Angeles",
    "offset": -8,
    "offset_with_dst": -8,
    "standard_tz_abbreviation": "PST",
    "standard_tz_full_name": "Pacific Standard Time",
    "time_12": "03:25:00 AM",
    "time_24": "03:25:00",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```

#### Get Timezone and Airport Details from IATA Code
```bash
ipgeolocation timezone --iata DXB
```
Sample output:
```json
{
  "airport_details": {
    "city": "Dubai",
    "continent_code": "AS",
    "country_code": "AE",
    "elevation_ft": 62,
    "faa_code": "",
    "iata_code": "DXB",
    "icao_code": "OMDB",
    "latitude": "25.25280",
    "longitude": "55.36440",
    "name": "Dubai International Airport",
    "state_code": "AE-DU",
    "type": "large_airport"
  },
  "time_zone": {
    "current_time": "2026-03-03 15:26:04.634+0400",
    "current_time_unix": 1772537164.634,
    "current_tz_abbreviation": "GST",
    "current_tz_full_name": "Gulf Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 15:26:04",
    "date_time_txt": "Tuesday, March 03, 2026 15:26:04",
    "date_time_wti": "Tue, 03 Mar 2026 15:26:04 +0400",
    "date_time_ymd": "2026-03-03T15:26:04+0400",
    "dst_end": {},
    "dst_exists": false,
    "dst_savings": 0,
    "dst_start": {},
    "dst_tz_abbreviation": "",
    "dst_tz_full_name": "",
    "is_dst": false,
    "month": 3,
    "name": "Asia/Dubai",
    "offset": 4,
    "offset_with_dst": 4,
    "standard_tz_abbreviation": "GST",
    "standard_tz_full_name": "Gulf Standard Time",
    "time_12": "03:26:04 PM",
    "time_24": "15:26:04",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```
> [!NOTE]
> Similarly, you can fetch airport details and time zone using any ICAO code as well.

#### Get Timezone and City Details from UN/LOCODE
```bash
ipgeolocation timezone --lo DEBER
```
Sample output:
```json
{
  "lo_code_details": {
    "city": "Berlin",
    "country_code": "DE",
    "country_name": "",
    "latitude": "52.51667",
    "lo_code": "DEBER",
    "location_type": "Port, Rail Terminal, Road Terminal, Airport, Postal Exchange",
    "longitude": "13.38333",
    "state_code": "BE"
  },
  "time_zone": {
    "current_time": "2026-03-03 12:26:32.849+0100",
    "current_time_unix": 1772537192.849,
    "current_tz_abbreviation": "CET",
    "current_tz_full_name": "Central European Standard Time",
    "date": "2026-03-03",
    "date_time": "2026-03-03 12:26:32",
    "date_time_txt": "Tuesday, March 03, 2026 12:26:32",
    "date_time_wti": "Tue, 03 Mar 2026 12:26:32 +0100",
    "date_time_ymd": "2026-03-03T12:26:32+0100",
    "dst_end": {
      "date_time_after": "2026-10-25 TIME 02:00",
      "date_time_before": "2026-10-25 TIME 03:00",
      "duration": "-1.00H",
      "gap": false,
      "overlap": true,
      "utc_time": "2026-10-25 TIME 01:00"
    },
    "dst_exists": true,
    "dst_savings": 0,
    "dst_start": {
      "date_time_after": "2026-03-29 TIME 03:00",
      "date_time_before": "2026-03-29 TIME 02:00",
      "duration": "+1.00H",
      "gap": true,
      "overlap": false,
      "utc_time": "2026-03-29 TIME 01:00"
    },
    "dst_tz_abbreviation": "CEST",
    "dst_tz_full_name": "Central European Summer Time",
    "is_dst": false,
    "month": 3,
    "name": "Europe/Berlin",
    "offset": 1,
    "offset_with_dst": 1,
    "standard_tz_abbreviation": "CET",
    "standard_tz_full_name": "Central European Standard Time",
    "time_12": "12:26:32 PM",
    "time_24": "12:26:32",
    "week": 10,
    "year": 2026,
    "year_abbr": "26"
  }
}
```

Output as YAML:
```bash
ipgeolocation timezone --ip 8.8.8.8 --output=yaml
```

### `time-conversion` Command
Convert between time zones using the `ipgeolocation.io` API to convert a specific time from one time zone to another using time zone identifiers and optional date/time inputs.

For more details, refer to the official documentation: [Time Conversion API](https://ipgeolocation.io/documentation/timezone-api.html#convert-time-between-time-zones).

#### `time-conversion` Usage
```bash
ipgeolocation time-conversion [flags]
```

#### Flags for `time-conversion`
| Flag              | Type    | Default  | Description                                      |
|-------------------|---------|----------|--------------------------------------------------|
| `--tz_from`       | string  | `""`     | Time zone to convert from.                       |
| `--tz_to`         | string  | `""`     | Time zone to convert to.                         |
| `--location_from` | string  | `""`     | Location to convert from.                        |
| `--location_to`   | string  | `""`     | Location to convert to.                          |
| `--lat_from`      | float64 | `0`      | Latitude to convert from.                        |
| `--long_from`     | float64 | `0`      | Longitude to convert from.                       |
| `--lat_to`        | float64 | `0`      | Latitude to convert to.                          |
| `--long_to`       | float64 | `0`      | Longitude to convert to.                         |
| `--iata_from`     | string  | `""`     | IATA code to convert from.                       |
| `--iata_to`       | string  | `""`     | IATA code to convert to.                         |
| `--icao_from`     | string  | `""`     | ICAO code to convert from.                       |
| `--icao_to`       | string  | `""`     | ICAO code to convert to.                         |
| `--lo_from`       | string  | `""`     | LO code to convert from.                         |
| `--lo_to`         | string  | `""`     | LO code to convert to.                           |
| `--time`          | string  | `""`     | Time to convert.                                 |
| `--output`        | string  | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

#### Convert Current Time from One Timezone to Another
```bash
ipgeolocation time-conversion --tz_from America/New_York --tz_to Europe/London
```
Sample output:
```json
{
  "original_time": "2026-01-13 07:22:43",
  "converted_time": "2026-01-13 12:22:43",
  "diff_hour": 5,
  "diff_min": 300
}
```
> [!NOTE]
> You can convert time from any time zone to another time zone using location coordinates (Latitude and Longitude), location addresses, IATA codes, ICAO codes and UN/LOCODE.

Convert from one location to another:
```bash
ipgeolocation time-conversion --location_from "New York" --location_to London
```

Convert from one latitude and longitude to another:
```bash
ipgeolocation time-conversion --lat_from 37.7749 --long_from -122.4194 --lat_to 51.509865 --long_to -0.118092
```

Convert from one IATA code to another:
```bash
ipgeolocation time-conversion --iata_from DXB --iata_to JFK
```

Convert from one ICAO code to another (Atlanta to Newark):
```bash
ipgeolocation time-conversion --icao_from KATL --icao_to KEWR
```

Convert from one UN/LOCODE to another (Berlin to New York):
```bash
ipgeolocation time-conversion --lo_from DEBER --lo_to USNYC
```

Output as YAML:
```bash
ipgeolocation time-conversion --tz_from America/New_York --tz_to Europe/London --output=yaml
```

### `astronomy` Command
The `astronomy` command uses the IPGeolocation.io Astronomy API to fetch astronomy-related data such as:

- Sunrise and sunset
- Solar noon
- Moonrise and moonset
- Moon phase
- Day length

Choose the calculation location with an IP address, location name, or latitude/longitude. Use `--tz` to display the event times in another IANA time zone; it does not select a location.

For further information, please visit [Astronomy API Documentation](https://ipgeolocation.io/documentation/astronomy-api.html).

#### `astronomy` Usage
```bash
ipgeolocation astronomy [flags]
```

#### Flags for `astronomy`
| Flag          | Type    | Default  | Description                                      |
|---------------|---------|----------|--------------------------------------------------|
| `--ip`        | string  | `""`     | IPv4 or IPv6 address.                            |
| `--location`  | string  | `""`     | City name.                                       |
| `--latitude`  | float64 | `0`      | Latitude.                                        |
| `--longitude` | float64 | `0`      | Longitude.                                       |
| `--lang`      | string  | `""`     | Response language (if supported).                |
| `--tz`        | string  | `""`     | IANA time zone for output timestamps.            |
| `--elevation` | float64 | `0`      | Elevation.                                       |
| `--output`    | string  | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

#### Look Up Astronomy API by Coordinates
Get astronomy info about a specific latitude and longitude:
```bash
ipgeolocation astronomy --latitude 37.7749 --longitude -122.4194
```
Sample output:
```json
{
  "astronomy": {
    "current_time": "05:07:18.340",
    "date": "2026-01-13",
    "day_length": "09:50",
    "evening": {
      "astronomical_twilight_begin": "18:14",
      "astronomical_twilight_end": "18:45",
      "blue_hour_begin": "17:30",
      "blue_hour_end": "17:52",
      "civil_twilight_begin": "17:13",
      "civil_twilight_end": "17:41",
      "golden_hour_begin": "16:33",
      "golden_hour_end": "17:30",
      "nautical_twilight_begin": "17:41",
      "nautical_twilight_end": "18:14"
    },
    "mid_night": "00:18",
    "moon_altitude": 16.07194223979877,
    "moon_angle": 301.4632703453228,
    "moon_azimuth": 138.83883667429063,
    "moon_distance": 405270.18931629026,
    "moon_illumination_percentage": "-23.90",
    "moon_parallactic_angle": -34.64165014870525,
    "moon_phase": "WANING_CRESCENT",
    "moon_status": "-",
    "moonrise": "03:17",
    "moonset": "12:53",
    "morning": {
      "astronomical_twilight_begin": "05:51",
      "astronomical_twilight_end": "06:23",
      "blue_hour_begin": "06:44",
      "blue_hour_end": "07:06",
      "civil_twilight_begin": "06:55",
      "civil_twilight_end": "07:23",
      "golden_hour_begin": "07:06",
      "golden_hour_end": "08:04",
      "nautical_twilight_begin": "06:23",
      "nautical_twilight_end": "06:55"
    },
    "night_begin": "18:45",
    "night_end": "05:51",
    "solar_noon": "12:18",
    "sun_altitude": -26.63562944381545,
    "sun_azimuth": 97.35878744233418,
    "sun_distance": 147120665.60394213,
    "sun_status": "-",
    "sunrise": "07:23",
    "sunset": "17:13"
  },
  "location": {
    "city": "San Francisco",
    "country_name": "United States",
    "elevation": "16",
    "latitude": "37.77490",
    "locality": "South of Market",
    "longitude": "-122.41940",
    "state_prov": "California"
  }
}
```

#### Look Up Astronomy API by IP Address
Get astronomy info about your current IP:
```bash
ipgeolocation astronomy
```
Get astronomy information for a specific IP address:
```bash
ipgeolocation astronomy --ip 8.8.8.8
```
Sample output:
```json
{
  "astronomy": {
    "current_time": "05:09:04.314",
    "date": "2026-01-13",
    "day_length": "09:50",
    "evening": {
      "astronomical_twilight_begin": "18:13",
      "astronomical_twilight_end": "18:44",
      "blue_hour_begin": "17:30",
      "blue_hour_end": "17:51",
      "civil_twilight_begin": "17:12",
      "civil_twilight_end": "17:41",
      "golden_hour_begin": "16:33",
      "golden_hour_end": "17:30",
      "nautical_twilight_begin": "17:41",
      "nautical_twilight_end": "18:13"
    },
    "mid_night": "00:16",
    "moon_altitude": 16.728478792843955,
    "moon_angle": 301.47655895571256,
    "moon_azimuth": 139.37283119065324,
    "moon_distance": 405270.54014008155,
    "moon_illumination_percentage": "-23.89",
    "moon_parallactic_angle": -34.405427656780056,
    "moon_phase": "WANING_CRESCENT",
    "moon_status": "-",
    "moonrise": "03:15",
    "moonset": "12:53",
    "morning": {
      "astronomical_twilight_begin": "05:50",
      "astronomical_twilight_end": "06:21",
      "blue_hour_begin": "06:42",
      "blue_hour_end": "07:04",
      "civil_twilight_begin": "06:53",
      "civil_twilight_end": "07:21",
      "golden_hour_begin": "07:04",
      "golden_hour_end": "08:01",
      "nautical_twilight_begin": "06:21",
      "nautical_twilight_end": "06:53"
    },
    "night_begin": "18:44",
    "night_end": "05:50",
    "solar_noon": "12:17",
    "sun_altitude": -25.978681889301882,
    "sun_azimuth": 97.96459578152059,
    "sun_distance": 147120665.60394216,
    "sun_status": "-",
    "sunrise": "07:21",
    "sunset": "17:12"
  },
  "ip": "8.8.8.8",
  "location": {
    "city": "Mountain View",
    "continent_code": "NA",
    "continent_name": "North America",
    "country_code2": "US",
    "country_code3": "USA",
    "country_name": "United States",
    "country_name_official": "United States of America",
    "district": "Santa Clara",
    "elevation": "3",
    "is_eu": false,
    "latitude": "37.42240",
    "locality": "Charleston Terrace",
    "longitude": "-122.08421",
    "state_code": "US-CA",
    "state_prov": "California",
    "zipcode": "94043-1351"
  }
}
```

#### Look Up Astronomy API by Location String
```bash
ipgeolocation astronomy --location "New York, USA"
```
Sample output:
```json
{
  "astronomy": {
    "current_time": "08:10:53.180",
    "date": "2026-01-13",
    "day_length": "09:23",
    "evening": {
      "astronomical_twilight_begin": "17:59",
      "astronomical_twilight_end": "18:34",
      "blue_hour_begin": "17:12",
      "blue_hour_end": "17:36",
      "civil_twilight_begin": "16:55",
      "civil_twilight_end": "17:24",
      "golden_hour_begin": "16:08",
      "golden_hour_end": "17:12",
      "nautical_twilight_begin": "17:24",
      "nautical_twilight_end": "17:59"
    },
    "mid_night": "00:13",
    "moon_altitude": 23.12401867639373,
    "moon_angle": 301.4902102354391,
    "moon_azimuth": 183.36677049153406,
    "moon_distance": 405270.8986986421,
    "moon_illumination_percentage": "-23.88",
    "moon_parallactic_angle": 2.6870094296532643,
    "moon_phase": "WANING_CRESCENT",
    "moon_status": "-",
    "moonrise": "03:20",
    "moonset": "12:27",
    "morning": {
      "astronomical_twilight_begin": "05:53",
      "astronomical_twilight_end": "06:27",
      "blue_hour_begin": "06:50",
      "blue_hour_end": "07:14",
      "civil_twilight_begin": "07:02",
      "civil_twilight_end": "07:32",
      "golden_hour_begin": "07:14",
      "golden_hour_end": "08:18",
      "nautical_twilight_begin": "06:27",
      "nautical_twilight_end": "07:02"
    },
    "night_begin": "18:34",
    "night_end": "05:53",
    "solar_noon": "12:13",
    "sun_altitude": 4.828766240317727,
    "sun_azimuth": 125.48815354581939,
    "sun_distance": 147120665.60394213,
    "sun_status": "-",
    "sunrise": "07:32",
    "sunset": "16:55"
  },
  "location": {
    "city": "Syracuse",
    "country_name": "United States",
    "elevation": "128",
    "latitude": "43.06923",
    "locality": "Destiny USA Mall",
    "location_string": "New York, USA",
    "longitude": "-76.17249",
    "state_prov": "New York"
  }
}
```

### `astronomy-timeseries` Command
The `astronomy-timeseries` command uses the IPGeolocation.io Astronomy API to fetch astronomy-related data such as:

- Sunrise and sunset
- Solar noon
- Moonrise and moonset
- Moon phase
- Day length

Choose the calculation location with an IP address, location name, or latitude/longitude.

For further information, please visit [Astronomy Timeseries API Documentation](https://ipgeolocation.io/documentation/astronomy-api.html#time-series-lookup).

#### `astronomy-timeseries` Usage
```bash
ipgeolocation astronomy-timeseries [flags]
```

#### Flags for `astronomy-timeseries`
| Flag           | Type    | Default  | Description                                      |
|----------------|---------|----------|--------------------------------------------------|
| `--ip`         | string  | `""`     | IPv4 or IPv6 address.                            |
| `--location`   | string  | `""`     | City name.                                       |
| `--latitude`   | float64 | `0`      | Latitude.                                        |
| `--longitude`  | float64 | `0`      | Longitude.                                       |
| `--lang`       | string  | `""`     | Response language (if supported).                |
| `--start-date` | string  | `""`     | Start date (e.g. 2023-01-01) Only YYYY-MM-DD.    |
| `--end-date`   | string  | `""`     | End date (e.g. 2023-12-31) Only YYYY-MM-DD       |
| `--output`     | string  | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

> [!NOTE] 
> - The `start-date` and `end-date` flags are required.
> - The `start-date` and `end-date` should be in YYYY-MM-DD format.
> - The `start-date` and `end-date` should be less than 90 days.

#### Get Astronomy Timeseries Info for an IP Address
For your own IP address
```bash
ipgeolocation astronomy-timeseries --start-date 2023-01-01 --end-date 2023-01-02
```

#### Get Astronomy Timeseries about a Specific Lat and Lon
```bash
ipgeolocation astronomy-timeseries --latitude 37.7749 --longitude -122.4194 --start-date 2023-01-01 --end-date 2023-01-02
```

#### Get Astronomy Timeseries about a Specific Location
```bash
ipgeolocation astronomy-timeseries --location "New York, USA" --start-date 2023-01-01 --end-date 2023-01-02
```
Sample output:
```json
{
  "astronomy": [
    {
      "date": "2023-01-01",
      "day_length": "09:08",
      "evening": {
        "astronomical_twilight_begin": "17:48",
        "astronomical_twilight_end": "18:23",
        "blue_hour_begin": "17:00",
        "blue_hour_end": "17:24",
        "civil_twilight_begin": "16:42",
        "civil_twilight_end": "17:12",
        "golden_hour_begin": "15:54",
        "golden_hour_end": "17:00",
        "nautical_twilight_begin": "17:12",
        "nautical_twilight_end": "17:48"
      },
      "mid_night": "00:08",
      "moon_phase": "WAXING_GIBBOUS",
      "moon_status": "-",
      "moonrise": "12:59",
      "moonset": "02:38",
      "morning": {
        "astronomical_twilight_begin": "05:53",
        "astronomical_twilight_end": "06:28",
        "blue_hour_begin": "06:51",
        "blue_hour_end": "07:16",
        "civil_twilight_begin": "07:04",
        "civil_twilight_end": "07:34",
        "golden_hour_begin": "07:16",
        "golden_hour_end": "08:22",
        "nautical_twilight_begin": "06:28",
        "nautical_twilight_end": "07:04"
      },
      "night_begin": "18:23",
      "night_end": "05:53",
      "solar_noon": "12:08",
      "sun_status": "-",
      "sunrise": "07:34",
      "sunset": "16:42"
    },
    {
      "date": "2023-01-02",
      "day_length": "09:09",
      "evening": {
        "astronomical_twilight_begin": "17:49",
        "astronomical_twilight_end": "18:23",
        "blue_hour_begin": "17:01",
        "blue_hour_end": "17:25",
        "civil_twilight_begin": "16:43",
        "civil_twilight_end": "17:13",
        "golden_hour_begin": "15:55",
        "golden_hour_end": "17:01",
        "nautical_twilight_begin": "17:13",
        "nautical_twilight_end": "17:49"
      },
      "mid_night": "00:08",
      "moon_phase": "WAXING_GIBBOUS",
      "moon_status": "-",
      "moonrise": "13:25",
      "moonset": "03:45",
      "morning": {
        "astronomical_twilight_begin": "05:53",
        "astronomical_twilight_end": "06:28",
        "blue_hour_begin": "06:52",
        "blue_hour_end": "07:16",
        "civil_twilight_begin": "07:04",
        "civil_twilight_end": "07:34",
        "golden_hour_begin": "07:16",
        "golden_hour_end": "08:22",
        "nautical_twilight_begin": "06:28",
        "nautical_twilight_end": "07:04"
      },
      "night_begin": "18:23",
      "night_end": "05:53",
      "solar_noon": "12:08",
      "sun_status": "-",
      "sunrise": "07:34",
      "sunset": "16:43"
    }
  ],
  "location": {
    "city": "Syracuse",
    "country_name": "United States",
    "elevation": "128",
    "latitude": "43.06923",
    "locality": "Destiny USA Mall",
    "location_string": "New York, USA",
    "longitude": "-76.17249",
    "state_prov": "New York"
  }
}
```

### `parse-user-agent` Command
The `parse-user-agent` command uses the IPGeolocation.io User Agent API to parse user agent strings and extract relevant information such as:

- Device type
- Operating system
- Browser
- Browser version
- Device vendor
- Device model

#### `parse-user-agent` Usage
```bash
ipgeolocation parse-user-agent [flags]
```

#### Flags for `parse-user-agent`
| Flag           | Type   | Default  | Description                                      |
|----------------|--------|----------|--------------------------------------------------|
| `--user-agent` | string | `""`     | User agent string.                               |
| `--output`     | string | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

For further information, please visit [User Agent API Documentation](https://ipgeolocation.io/documentation/user-agent-api.html).

#### Parse a User Agent String
```bash
ipgeolocation parse-user-agent --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```
Sample output:
```json
{
  "device": {
    "brand": "Unknown",
    "cpu": "Intel x86_64",
    "name": "Desktop",
    "type": "Desktop"
  },
  "engine": {
    "name": "Blink",
    "type": "Browser",
    "version": "58.0",
    "version_major": "58"
  },
  "name": "Chrome",
  "operating_system": {
    "build": "??",
    "name": "Windows NT",
    "type": "Desktop",
    "version": "10.0",
    "version_major": "10"
  },
  "type": "Browser",
  "user_agent_string": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36",
  "version": "58.0.3029.110",
  "version_major": "58"
}
```

### `parse-bulk-user-agents` Command
The `parse-bulk-user-agents` command uses the bulk endpoint of the IPGeolocation.io User Agent API to parse multiple user agent strings and extract relevant information such as:

- Device type
- Operating system
- Browser
- Browser version
- Device vendor
- Device model

#### `parse-bulk-user-agents` Usage
```bash
ipgeolocation parse-bulk-user-agents [flags]
```

#### Flags for `parse-bulk-user-agents`
| Flag            | Type     | Default  | Description                                      |
|-----------------|----------|----------|--------------------------------------------------|
| `--user-agents` | string[] | `[]`     | User agent strings.                              |
| `--output`      | string   | `pretty` | Output format: `pretty`, `raw`, `table`, `yaml`, `csv`. |

For further information, please visit [User Agent API bulk parsing documentation](https://ipgeolocation.io/documentation/user-agent-api.html#parse-bulk-user-agent-strings).

> [!NOTE] 
> - The `user-agents` flag is required.
> - The `user-agents` flag should be an array of user agent strings.

#### Parse Multiple User Agent Strings
```bash
ipgeolocation parse-bulk-user-agents --user-agents "Mozilla/5.0 (Windows NT 10.0; Win64; x64)","curl/7.64.1"
```
Sample output:
```json
[
  {
    "device": {
      "brand": "Unknown",
      "cpu": "Intel x86_64",
      "name": "Desktop",
      "type": "Desktop"
    },
    "engine": {
      "name": "Mozilla",
      "type": "Browser",
      "version": "5.0",
      "version_major": "5"
    },
    "name": "Windows NT",
    "operating_system": {
      "build": "??",
      "name": "Windows NT",
      "type": "Desktop",
      "version": "10.0",
      "version_major": "10"
    },
    "type": "Browser",
    "user_agent_string": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)",
    "version": "10.0",
    "version_major": "10"
  },
  {
    "device": {
      "brand": "Curl",
      "cpu": "Unknown",
      "name": "Curl",
      "type": "Robot"
    },
    "engine": {
      "name": "curl",
      "type": "Robot",
      "version": "7.64.1",
      "version_major": "7"
    },
    "name": "Curl",
    "operating_system": {
      "build": "??",
      "name": "Cloud",
      "type": "Cloud",
      "version": "??",
      "version_major": "??"
    },
    "type": "Robot",
    "user_agent_string": "curl/7.64.1",
    "version": "7.64.1",
    "version_major": "7"
  }
]
```

---

## License
This project is released under the [MIT License](https://github.com/IPGeolocation/cli/blob/main/LICENSE).
