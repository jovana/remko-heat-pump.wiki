Welcome to the REMKO Heatpump wiki!


# Installing Remko Heatpump Sensors into Home Assistant
1. Copy the folder ```remko_heatpump``` to the ```config/custom_components``` folder of your Home Assistant installation.

2. Add to your configuration.yaml the below line:
```
sensor:
  - platform: remko_heatpump
```

3. Add the IP address or hostname from the interface into const.py.
Example:
```
BASE_API_URL = "http://192.168.1.68"
```