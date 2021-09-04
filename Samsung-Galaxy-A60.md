哪些用得了，哪些用不了：

## Android 10

| Starting_Up | Daily_Use | Wifi | SIM  | VoLTE | Bluetooth | GPS  | Brightness | Torch | Hotpot | NFC  | Fingerprint | Camera | MTP       | Note |
| ----------- | --------- | ---- | ---- | ----- | --------- | ---- | ---------- | ----- | ------ | ---- | ----------- | ------ | --------- | ---- |
| ✔           | ✔         | ✔    | ✔    | ❌     | ✔         | ✔    | ✔          | ✔     | ✔      | ✔    | ✔           | ✔      | ⭕ADB_ONLY |      |

## Android 11

| Starting_Up | Daily_Use | Wifi | SIM  | VoLTE | Bluetooth | GPS  | Brightness | Torch | Hotpot | NFC  | Fingerprint | Camera | MTP       | Note |
| ----------- | --------- | ---- | ---- | ----- | --------- | ---- | ---------- | ----- | ------ | ---- | ----------- | ------ | --------- | ---- |
| ⭕           | ❓         | ✔    | ✔    | ❌     | ✔         | ✔    | ✔          | ✔     | ✔      | ✔    | ✔           | ✔      | ⭕ADB_ONLY |      |

应该注意的是，大多数基于安卓11的 GSI 在 verder 11 上无法启动，但在 verder 10 上可以启动，不过问题多多。

## 安装步骤

* 第1步 下载GSI，解压后得到一个 `*.img` 文件
* 第二步 将文件重命名为 `system.img.ext4`，并以 `.tar` 格式压缩
* 第3步 将压缩文件加载到 Odin 的 AP 插槽中，开刷
* 第四步 在重启过程中按住音量增大键和电源键，进入 Recovery
* 第5步 选择 wipe data，然后 reboot now，就可以开始享受类原生了

---
测试用的机子是国行公开版 SM-A6060