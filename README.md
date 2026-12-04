# ES3C28P 定制小智固件（云编译）

基于 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) **v2.6.0**，为 LCDWiki **2.8inch ESP32-S3 Display / ES3C28P**（板型 ID `quandong-s3-dev`）添加触摸与屏幕按钮，并切换为中文。

## 改了什么

| 文件 | 改动 |
|---|---|
| `patch/modified/config.h` | 增加 `TOUCH_RST_PIN=IO18` / `TOUCH_INT_PIN=IO17` |
| `patch/modified/quandong_s3_dev_board.cc` | 增加 `InitializeTouch()`（FT6336G，`esp_lcd_touch_ft5x06` + `lvgl_port_add_touch`）与 `InitializeScreenButtons()`（底部 `VOL- / VOL+ / MUTE / TALK` 四个 LVGL 按钮） |

硬件依据：本板 FT6336G 电容触摸，IO15 SCL / IO16 SDA / IO17 INT / IO18 RST，I2C 地址 0x38，与 ES8311(0x18) 共用总线。触摸实现移植自同厂 4.0 寸板 `main/boards/quandong/esp32-s3-spi-4.0/esp32-s3-spi-4.0.cc`；依赖 `espressif/esp_lcd_touch_ft5x06` 已在官方 `main/idf_component.yml` 中。

## 编译

工作流 `.github/workflows/build.yml` 在 `espressif/idf:release-v6.1` 容器内执行：

```
python scripts/build.py quandong/esp32-s3-spi-2.8 --name quandong-s3-dev --language zh-CN
```

`--language zh-CN` 会把界面改为中文、唤醒词改为「你好小智」（官方预编译包默认是 `en-US` + `Hi ESP`）。编译产物 `merged-binary.bin` 自动发布到本仓库的 Release。

## 烧录

`ChipType=ESP32-S3 / Develop / UART`，地址 `0x0`，勾选 `DoNotChgBin`。从 `0x0` 整刷会覆盖 NVS，需重新配网（连 `Xiaozhi-xxxx` 热点 → `192.168.4.1` → 控制台添加设备输 6 位验证码）。

## 待实测

- 触摸坐标方向：2.8 寸横屏 `SWAP_XY=true / MIRROR_Y=true`，`tp_cfg.flags` 可能需要调 `swap_xy` / `mirror_*`
- LVGL 按钮是否被 Application 的 UI 刷新覆盖
- I2C 总线与 ES8311 共存的初始化顺序

## 许可

补丁遵循上游 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) 的许可证。本仓库只保存补丁与构建脚本，不含上游源码副本。
