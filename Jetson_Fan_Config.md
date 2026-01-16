# Jetson AGX Orin Fan Configuration

本文档提供了配置 Jetson AGX Orin 风扇转速所需的脚本和服务文件。

## 1. 脚本文件: `set_jetson_fan.sh`
1. 创建脚本文件：
   ```bash
   sudo vim /usr/local/bin/set_jetson_fan.sh
   ```
2. 复制粘贴以下内容。
```bash
#!/bin/bash
systemctl stop nvfancontrol
for i in {1..15}; do
        if [ -e /sys/devices/platform/pwm-fan ]; then break; fi
        sleep 1
done
/usr/bin/jetson_clocks --fan
```
3. 赋予执行权限：
   ```bash
   sudo chmod +x /usr/local/bin/set_jetson_fan.sh
   ```

## 2. Systemd 服务文件: `set-jetson-fan.service`
1. 创建服务文件：
   ```bash
   sudo vim /etc/systemd/system/set-jetson-fan.service
   ```
2. 复制粘贴以下内容。
```ini
[Unit] 
Description=Force Jetson Fan to 100 % after boot
After=nvpmodel.service nvfancontrol.service basic.target
DefaultDependencies=no

[Service]
Type=oneshot
ExecStart=/usr/local/bin/set_jetson_fan.sh
RemainAfterExit=true

[Install]
WantedBy=multi-user.target
```
3. 重新加载 systemd 并启用服务：
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable set-jetson-fan.service
   sudo systemctl start set-jetson-fan.service
   ```
4. 检查服务状态：
   ```bash
   sudo systemctl status set-jetson-fan.service
   ```
