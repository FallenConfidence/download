# 資訊社講義接收器使用說明

| 資料夾 | 用途 |
| --- | --- |
| `安裝用` | 可直接複製到 USB，內有安裝程式、主程式和解除安裝程式。 |
| `GitHub內容` | GitHub Pages 的控制檔、範例講義，以及原版連點器和共用驗證檔。 |
| `雜湊與安全驗證` | 發布端的簽章工具、加密私鑰、公鑰與 SHA-256 查詢工具。 |

## Windows 操作

- **安裝**　雙擊內建公鑰的 `InstallService.exe`，由校方管理員核對公鑰指紋並確認。下載服務立即啟動，之後開機會自動啟動。已登入的使用者需登出再登入，才會啟動桌面開檔功能。
- **主程式**　`InfoClubHandout.exe` 負責下載與桌面開檔，安裝程式已內含它。直接雙擊主程式可臨時測試，檔案會存到目前帳號的「文件\資訊社講義」。
- **查看服務**　按 `Win + R` 輸入 `services.msc`，找「資訊社講義接收器」，內部名稱是 `InfoClubHandout`。
- **查看講義和紀錄**　按 `Win + R` 輸入 `%PUBLIC%\Documents\資訊社講義`，查看下載檔案、`receiver.log` 和 `download-sha256.txt`。雜湊紀錄在首次下載並計算 SHA-256 後建立。若已下載但未開檔，再看 `%LOCALAPPDATA%\InfoClubHandout` 裡的 `receiver.log`。
- **暫停或恢復**　在管理員 PowerShell 執行 `Stop-Service InfoClubHandout` 或 `Start-Service InfoClubHandout`。登入後的 `InfoClubHandoutViewerRecovery` 排程約每兩分鐘協助恢復被結束的開檔程序，下載服務停止時開檔也會暫停。
- **更新**　執行新版 `InstallService.exe`，再登出登入。原本下載的講義會保留。
- **解除安裝**　雙擊 `UninstallService.exe` 並確認。它會移除主程式、安裝的公鑰、服務、登入設定及恢復排程，並刪除整個公用「資訊社講義」資料夾，包含手動放進去的檔案。

## GitHub Pages 操作

主程式固定讀取 `https://fallenconfidence.github.io/download/`。請將要發布的檔案放進 `download` 儲存庫根目錄。這份套件的 `latest.txt` 已指定暫存原版連點器，`open.txt` 的範例仍顯示 `demo.txt`。要開啟連點器時才修改 `open.txt`。

| 要做的事 | 修改方式 |
| --- | --- |
| 下載 | 把檔案上傳到同一個根目錄，將 `latest.txt` 寫成檔名。所有下載都在 `%PUBLIC%\Documents\資訊社講義\`。EXE 在驗證前會以 `檔名.exe.pending` 儲存於同一資料夾。 |
| 開啟 | `open.txt` 指定一般講義時，尚未下載就會先下載。指定 EXE 時，會讀取 `雜湊.txt` 和 `簽證.txt`，驗證公用講義資料夾裡的同名 EXE 或待驗證檔案。 |
| 關閉 | 清空 `open.txt`。接收器會嘗試關閉它能辨認的視窗，下載檔案會保留。 |
| 清除全部 | 將 `open.txt` 寫成 `clear`，清除接收器記錄為已下載的講義。 |
| 清除指定檔案 | 將 `open.txt` 寫成 `week2.pdf clear`。清除指令存在期間不會重新下載該檔案。 |

網站變更發布後，接收器約每兩分鐘檢查一次。講義若仍開著，通常會略過。一般 EXE 只會在檔案總管選取。原版連點器可依下方步驟啟用自動開啟。

## EXE 簽署與驗證

1. **發布端金鑰**　套件已建立一組金鑰。`雜湊與安全驗證\僅發布端\InfoClubSigningPrivateKey.dpapi` 是用原 Windows 帳號加密的私鑰。由建立金鑰的帳號，在原套件位置執行 `FileSigner.exe`。請把「僅發布端」留在自己的電腦，USB 和 GitHub 只取用各自需要的檔案。
2. **安裝公鑰**　`InstallService.exe` 已內建配對的公鑰。目標電腦初次安裝時，比對安裝畫面與簽章工具顯示的公鑰指紋，確認一致後核准。安裝程式會將公鑰存入程式目錄，並保留既有的同一把公鑰。發布端的 `InfoClubSigningPublicKey.txt` 可留存備查。
3. **簽署 EXE**　在自己的電腦按「選擇 EXE 並簽署」。工具會在該 EXE 旁產生 `雜湊.txt` 和 `簽證.txt`。這兩份共用檔一次只對應一個 EXE。
4. **發布與驗證**　上傳 EXE、`雜湊.txt` 和 `簽證.txt`，把 `latest.txt` 寫成 EXE 檔名。等 `open.txt` 指定同一檔名時，接收器才驗證公鑰簽章與雜湊。一般 EXE 通過後，放入公用講義資料夾並在檔案總管選取。
5. **確認結果**　`receiver.log` 的 `EXE preloaded` 表示同一個資料夾裡已有 `.exe.pending`。`Signature verified:` 表示驗證通過，檔案已用正常的 `.exe` 檔名儲存。驗證失敗的原因也會寫在這裡。

驗證適用於 `open.txt` 指定的 EXE。PDF、圖片等講義照常接收。`簽證.txt` 供接收器核對檔案，Windows 的應用程式控制仍照原有規則運作。

## 開啟校方核准的原版連點器

1. **準備 USB**　將 `安裝用` 資料夾複製到 USB。新版 `InstallService.exe` 已內建公鑰及原版連點器的 SHA-256。
2. **核准安裝**　由管理員執行安裝程式，確認公鑰指紋。要啟用連點器時，在核准視窗比對內建的 SHA-256，確認後選「是」。選「否」仍可使用一般講義下載功能。安裝後登出再登入。
3. **上傳並下載**　將本資料夾的 `連點器.exe`、`雜湊.txt`、`簽證.txt` 和 `latest.txt` 上傳到 GitHub `download` 根目錄。`latest.txt` 內容為 `連點器.exe`，接收器會先存成 `%PUBLIC%\Documents\資訊社講義\連點器.exe.pending`。
4. **開啟**　將 `open.txt` 改成 `連點器.exe`。接收器會驗證簽證，再比對 EXE、網站的 `雜湊.txt` 和校方核准的 SHA-256。兩項驗證都通過才會顯示待命視窗。要開始點擊，仍需當場按「立即開始」或設定排程。
5. **保持開啟**　只要 `open.txt` 仍指定 `連點器.exe`，接收器就會約每兩分鐘重新驗證。連點器仍在執行時會略過，已關閉時會重新開啟待命視窗。若要停止重開，請清空或改掉 `open.txt`，等接收器讀取新的內容，再手動關閉連點器。

只有安裝程式內建、由校方核准的原版 SHA-256 可以啟用這個動作。要改用另一個版本，需要另行審核並更新接收器。下載資料夾裡的 `download-sha256.txt` 只供查閱。

## SHA-256 查詢

雙擊 `FileSha256.exe`，選擇檔案或將檔案拖入視窗，再按「複製 SHA-256」。把算出的值與透過可信來源取得的原版雜湊比對。
