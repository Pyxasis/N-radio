# N-Radio

A lightweight EXILED radio plugin for SCP: Secret Laboratory roleplay servers.

N-Radio gives every radio infinite battery and turns the normal SCP:SL radio preset selector into four separate voice channels plus Chaos radio. Players only receive radio transmissions from people using the same numbered channel.

## Features

- Infinite radio battery.
- Four configurable radio channels.
- A separate automatic Chaos Insurgency channel.
- Uses the radio's normal in-game selector.
- Displays the selected channel in a short on-screen hint.
- One shared server-wide range for every channel.

## Default channels

1. Security Channel
2. Security Channel
3. Staff Channel
4. Admin Channel
[more channels will come in future update, for now max 4]

Chaos Insurgency roles automatically join their own private channel when they spawn. By default, any role can also use `.ciradio` to toggle between the CI channel and their previous normal channel. While in the CI channel, the normal radio selector does not take them out of it.

## Commands

- `.channel` - show your current channel.
- `.channel list` - show all four channel mappings.
- `.ciradio` - toggle between the private CI channel and normal channels.

Channels are changed with the normal radio controls, not with a command.

## Installation

1. Install EXILED.
2. Download and extract the N-Radio ZIP.
3. Put `N-Radio.dll` in `%AppData%\EXILED\Plugins`.
4. Restart the server.

EXILED generates the live configuration after the first start.

## Configuration

```yaml
is_enabled: true
debug: false
infinite_battery: true
custom_channels_enabled: true
reset_channels_each_round: true
default_channel: 1
channel_range: 10000
ci_channel_enabled: true
ci_channel_requires_chaos_role: false
ci_channel_name: Chaos Insurgency Channel
channels:
- Security Channel
- Security Channel
- Staff Channel
- Admin Channel
```

- `default_channel` uses a number from `1` to `4`.
- `channel_range` is shared by all four channels. The default `10000` effectively covers the whole facility.
- Set `ci_channel_requires_chaos_role` to `true` if only Chaos roles should be allowed to enter the CI channel.
- `ci_channel_name` changes the name shown for the private CI channel.
- Rename or reorder the four entries under `channels` to change the channel layout.

## License

Released under [The Unlicense](UNLICENSE).
