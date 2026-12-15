# SaxStudio Cloud
建議使用私人 GitHub 儲存庫，避免公開範例編曲。將 app.py、requirements.txt、packages.txt 放在同一層。不需要 BAT、Windows 字型、8501 連接埠或本機電腦常駐。
1. 登入 https://share.streamlit.io/ 並選 Create app，選擇 GitHub 儲存庫、main、app.py。若檔案放在子資料夾，改填完整相對路徑。
2. App URL 自選尚未被使用的名稱。Advanced settings 選 Python 3.11。建議限制訪客，並在 Secrets 設定 APP_PASSWORD = "換成自己的長密碼"。不設定密碼則所有能進入網址的人均能使用。請勿將 API 金鑰寫入程式碼、公開檔案或共享 Secrets。
3. Deploy 後先用「練習曲」選擇載入範例，再製作樂譜與 MIDI。測試後才使用影片。若錯誤，從 Manage app 查看日誌。
4. 簡譜圖片辨識需使用者自行輸入 API Key，按下傳送會將圖片或整份 PDF 送到 OpenAI，可能計費。只在自己的可信應用輸入。JSON 和範例免金鑰。每小節 48 單位，1 拍 12，無點 1 為記譜 MIDI 72。4/4、Alto 記譜 C、實音降 E。每次改譜先套用再下載 JSON，HTML 只改顯示文字。自動和聲與辨識需校對。
5. 音訊與影片每次限制樂曲本體 250 秒，720p。資源不足請先產譜或分段。結果、上傳及暫存不保證保留，請立即下載。網址可重複使用，12 小時無流量會休眠。
