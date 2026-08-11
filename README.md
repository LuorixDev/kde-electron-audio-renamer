# KDE Electron Audio Stream Renamer

让 KDE Plasma 能够区分多个显示为 `Chromium` 的 Electron 应用音频流。

Electron 应用在 Linux 上经常将 PulseAudio/PipeWire 的
`application.name` 设置为 `Chromium`。KDE 音量控制因此会把 Bilibili、
YesPlayMusic 等不同应用显示成同一个名称。本项目读取
`application.process.binary`，为每个实际可执行文件生成 PipeWire 规则，
使其在 KDE 中显示为实际二进制名。

## 依赖

- KDE Plasma（或其他使用 PipeWire-Pulse 的桌面环境）
- PipeWire 与 `pipewire-pulse`
- systemd 用户服务
- `pactl`、`sed`、`awk`、`systemctl`

Arch Linux 的 PipeWire 1.6 / WirePlumber 0.5 环境已验证。

## 安装

克隆仓库后，在仓库目录执行：

```bash
install -Dm755 kde-electron-audio-renamer.sh "$HOME/.local/bin/kde-electron-audio-renamer"
install -Dm644 kde-electron-audio-renamer.service \
  "$HOME/.config/systemd/user/kde-electron-audio-renamer.service"
systemctl --user daemon-reload
systemctl --user enable --now kde-electron-audio-renamer.service
```

服务会在登录时自动启动。规则和已识别的二进制名保存在：

```text
~/.config/pipewire/pipewire-pulse.conf.d/90-kde-electron-audio-renamer.conf
~/.local/state/kde-electron-audio-renamer/binaries
```

## 工作方式

1. 服务监听 `pactl subscribe` 的音频流事件。
2. 仅处理 `application.name = Chromium` 的播放流。
3. 读取 `application.process.binary`，例如 `bilibili`、`yesplaymusic`。
4. 忽略 `electron`、`chromium`、`chrome` 等通用或空名称。
5. 为新发现的二进制名生成 `pulse.rules`，将 `application.name` 和
   `node.name` 改为该二进制名。

PipeWire 的流属性不能可靠地在流创建后由外部修改。因此首次发现一个
新的二进制名时，服务会重启一次 `pipewire-pulse`，使当前流按新规则重建。
这会造成短暂的音频中断，但同一个应用后续启动时不再需要重启。

## 查看状态与日志

```bash
systemctl --user status kde-electron-audio-renamer.service
journalctl --user -u kde-electron-audio-renamer.service -f
```

查看当前音频流的原始属性：

```bash
pactl list sink-inputs
```

重点关注：

```text
application.name
application.process.binary
application.process.id
node.name
```

## 卸载

```bash
systemctl --user disable --now kde-electron-audio-renamer.service
rm -f "$HOME/.local/bin/kde-electron-audio-renamer"
rm -f "$HOME/.config/systemd/user/kde-electron-audio-renamer.service"
rm -f "$HOME/.config/pipewire/pipewire-pulse.conf.d/90-kde-electron-audio-renamer.conf"
rm -rf "$HOME/.local/state/kde-electron-audio-renamer"
systemctl --user daemon-reload
systemctl --user restart pipewire-pulse.service
```

`pipewire-pulse-electron-rule.conf` 是一个包含 Bilibili 示例的静态规则模板；
正常使用服务时，服务会维护同名的用户配置文件。
