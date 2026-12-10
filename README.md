# RoomLog 房间活动监控

在浏览器中运行的网络摄像头房间活动监控。

- 每分钟拍一张房间照片（可在设置中改为 2 或 5 分钟）
- 由 Claude 识别正在进行的活动并记录下来
- 每 6 小时（00:00、06:00、12:00、18:00）生成一份各项活动时间的分析报告

## 使用方法

1. 在接有摄像头的电脑上用 Chrome 或 Edge 打开链接。
2. 点击 **设置**，粘贴 Claude API 密钥（在 https://console.anthropic.com → API keys 获取）。密钥只保存在本浏览器中。
3. 点击 **开始监控**，并允许使用摄像头。
4. 保持页面打开、电脑不休眠。只有页面打开时才会拍照。

## 隐私

每张照片都会发送到 Anthropic 的 API 进行分析。活动记录、报告和小缩略图只保存在本浏览器中（缩略图默认 3 天后删除；在设置中选择"不保留照片"则不保存任何照片）。点击 **导出数据** 可保存一份副本。

---

# RoomLog

A webcam room-activity monitor that runs in the browser.

- Takes a photo of the room every minute (1, 2 or 5 minutes in Settings)
- Claude describes what the person is doing and logs it
- Every 6 hours (00:00, 06:00, 12:00, 18:00) it writes a report of time spent per activity

## How to use

1. Open the link in Chrome or Edge on the computer with the webcam.
2. Click **Settings** and paste a Claude API key (get one at https://console.anthropic.com → API keys). It is saved only in this browser.
3. Click **Start monitoring** and allow camera access.
4. Keep the tab open and the computer awake. Photos are only taken while the tab is open.

## Privacy

Each photo is sent to Anthropic's API to be analyzed. The log, reports and small thumbnails are stored only in this browser (thumbnails are deleted after 3 days by default; choose "Don't keep photos" in Settings to keep none). Use **Export data** to save a copy.
