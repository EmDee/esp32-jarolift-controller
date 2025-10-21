# v2.1.0

## what's new

### Reliable CC1101 remote reception

The firmware now explicitly places the CC1101 into RX mode immediately after initialization. This prevents the transceiver from remaining in IDLE and ensures original Jarolift remotes are detected without having to transmit from the ESP32 first.

## changelog

- [FIX] force CC1101 into receive mode at startup so handheld remotes are registered right away
