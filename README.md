# 🖥️ 小麥注音守護者：Mac 一鍵重啟小工具 (Restart McBopomofo for macOS)

> 解決 macOS 上小麥注音（McBopomofo）偶爾卡死、選單變灰、打不出中文的「1 秒急救免重開機」一鍵修復工具。

---

## 💡 為什麼需要這個工具？

在 Mac 上使用第三方輸入法「小麥注音」時，若頻繁在 LINE、Chrome 瀏覽器或遠端桌面軟體（如 AnyDesk）切換視窗，有時會發生：
1. 右上角「ㄅ」選單圖示變灰色，無法點選。
2. 敲鍵盤完全打不出注音或中文字，卡在半路。

本工具利用 macOS 底層進程重啟機制，**免重新開機、不打斷工作**，只需 1 秒即可強制喚醒重啟小麥注音！

---

## 🚀 快速使用方法（兩種方式任選）

### 方式一：終端機 1 秒一鍵安裝（推薦，最快）

打開 Mac 內建的 **「終端機 (Terminal)」**（按 `Cmd + Space` 搜尋 Terminal），複製以下整行指令貼上並按 `Enter`：

```bash
mkdir -p ~/Desktop/重啟小麥注音.app/Contents/MacOS && cat << 'EOF' > ~/Desktop/重啟小麥注音.app/Contents/MacOS/重啟小麥注音
#!/bin/bash
killall McBopomofo 2>/dev/null
osascript -e 'display notification "已重啟小麥注音，請試試看打字！" with title "小麥注音守護者"'
EOF
chmod +x ~/Desktop/重啟小麥注音.app/Contents/MacOS/重啟小麥注音
