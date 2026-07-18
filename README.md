# ESP Anywhere ESPHome component

Public, versioned ESPHome external component for ESP Anywhere.

Pin the component to a release tag:

```yaml
external_components:
  - source: github://kaziksiwy-stack/esp-anywhere-esphome@v0.1.6
    components:
      - esp_anywhere
    refresh: 1h
```

The component requires ESPHome `mqtt`, `time`, and `http_request`. Configure Wi-Fi and MQTT credentials through your private `secrets.yaml`; never commit that file.

See [`examples/minimal.yaml`](examples/minimal.yaml) for a minimal configuration.
