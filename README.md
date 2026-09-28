# Zsh BluetoothCtl Plugin

This is a Zsh plugin inspired by the Oh My Zsh
[git plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git) which provides [aliases](#aliases)
for working with `bluetoothctl` from the [BlueZ Bluetooth protocol stack](https://github.com/bluez/bluez).

## Usage

To use this plugin, clone it into `$ZSH_CUSTOM/plugins`:

```zsh
git clone https://git.guzek.uk/kguzek/zsh-bluetoothctl.git "$ZSH_CUSTOM/plugins/"
```

... and add `zsh-bluetoothctl` to the plugins array in your `.zshrc` file:

```zsh
plugins=(... zsh-bluetoothctl)
```

## Aliases

| Alias  | Description                        | Command                       |
| :----- | :--------------------------------- | :---------------------------- |
| `bt`   | Base command                       | `bluetoothctl`                |
| `btl`  | List devices                       | `bluetoothctl devices`        |
| `btlc` | List controllers                   | `bluetoothctl list`           |
| `btsh` | Show controller information        | `bluetoothctl show`           |
| `bts`  | Start scanning                     | `bluetoothctl scan on`        |
| `btsa` | Stop (abort) scanning              | `bluetoothctl scan off`       |
| `btp`  | Pair with device                   | `bluetoothctl pair`           |
| `btr`  | Remove device                      | `bluetoothctl remove`         |
| `btpa` | Cancel (abort) pairing with device | `bluetoothctl cancel-pairing` |
| `btc`  | Connect to device                  | `bluetoothctl connect`        |
| `btd`  | Disconnect from device             | `bluetoothctl disconnect`     |
| `btt`  | Trust device                       | `bluetoothctl trust`          |
| `bttd` | Untrust device                     | `bluetoothctl untrust`        |

## Copyright

License: [MIT](LICENSE)

Copyright (c) 2026 Konrad Guzek
