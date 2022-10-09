The bash script sunverge2chargehq.sh uses curl to login to sunverge website and grab the live performance data. The data is typically in JSON format as shown below.

Sunverge Live Data JSON = {
  "consumerUiDataModel": {
    "currentActivity": {
      "communicationConnected": true,
      "battAvailKwh": 3.375,
      "currentEnergyCharges": null,
      "battTotalKwh": 9.311,
      "batt2Grid": {
        "pollDate": 1665354825000,
        "kw": 0,
        "show": false
      },
      "batt2Site": {
        "pollDate": 1665354825000,
        "kw": 0,
        "show": false
      },
      "grid2Batt": {
        "pollDate": 1665354825000,
        "kw": 0,
        "show": false
      },
      "grid2Site": {
        "pollDate": 1665354825000,
        "kw": 0.2,
        "show": true
      },
      "pv2Batt": {
        "pollDate": 1665354825000,
        "kw": 1,
        "show": true
      },
      "pv2Grid": {
        "pollDate": 1665354825000,
        "kw": 0,
        "show": false
      },
      "pv2Site": {
        "pollDate": 1665354825000,
        "kw": 0.2,
        "show": true
      },
      "pvProd": 1.2,
      "siteUsage": 0.4,
      "sisPowerPcnt": 100
    },
    "performance": null,
    "status": {
      "isEvChargerConfigured": false,
      "upsTimeRemainingText": "2147483647",
      "upsTimeRemaining": "2147483647",
      "inUpsMode": false,
      "inErrorMode": false
    }
  }
}

The script then re-formats the information from the Sunverge live data into a new JSON file and uploads it to ChargeHQ as shown in the example below.

ChargeHQ JSON payload = {
  "siteId": "f3aab5e6-3434-4d6d-92d3-10a11a3ac2bb",
  "tsms": 1665354825000,
  "siteMeters": {
    "production_kw": 1.2,
    "net_import_kw": 0.2,
    "consumption_kw": 0.4,
    "battery_discharge_kw": -1,
    "battery_soc": 0.3625,
    "battery_energy_kwh": 3.375
  }
}

The bash script requires curl, bc and jq.

The script will work fine on any GNU/Linux-type OS, like for example a Raspberry Pi.

Example usage:-

nohup nice sunverge2chargehq --quiet > /path-to-log-file

