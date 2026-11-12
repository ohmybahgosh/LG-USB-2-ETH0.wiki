<img src="https://raw.githubusercontent.com/ohmybahgosh/LG-USB-2-ETH0/main/webos-app/src/icon160.png" width="80" align="right" alt="">

# LG-USB-2-ETH0

**Make a USB Ethernet adapter the TV's `eth0` on a rooted LG webOS TV, so the settings screen and streaming apps use the faster wired link.**

LG TVs ship with a 100 Mbit/s wired port.  A gigabit USB adapter is two to three times faster, even on USB 2.0, but webOS names it `eth1`, and parts of webOS only look at `eth0`.  LG-USB-2-ETH0 renames it at every boot, through the [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel), with a TV app so you don't need SSH.

The [README](https://github.com/ohmybahgosh/LG-USB-2-ETH0#readme) has everything: install, adapters, drivers, speeds and the full list of options.  This wiki goes deeper on single features.

## Pages

| I want to... | Read |
|---|---|
| Turn the TV on over the network (Wake on LAN, Turn on via Wi-Fi, Home Assistant) while the adapter is the main connection | [[Wi-Fi wake]] |
| Install it | [Get started](https://github.com/ohmybahgosh/LG-USB-2-ETH0#get-started) |
| Pick an adapter | [Choosing an adapter](https://github.com/ohmybahgosh/LG-USB-2-ETH0#choosing-an-adapter) |
| Get a faster driver | [Drivers](https://github.com/ohmybahgosh/LG-USB-2-ETH0#drivers) |
| Keep firmware updates out | [Blocking updates](https://github.com/ohmybahgosh/LG-USB-2-ETH0#blocking-updates) |
| Fix a problem | [Troubleshooting](https://github.com/ohmybahgosh/LG-USB-2-ETH0#troubleshooting) and [FAQ](https://github.com/ohmybahgosh/LG-USB-2-ETH0#faq) |
| See every option | [Commands and options](https://github.com/ohmybahgosh/LG-USB-2-ETH0#commands-and-options) |
