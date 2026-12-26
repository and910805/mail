# Security News Mailer｜資安新聞郵件摘要

把 [iThome 資安週報](https://www.ithome.com.tw/tags/資安週報)與[資安人科技網](https://www.informationsecurity.com.tw/event/)的新文章標題及網址整理成一封信。程式會用網址比對已見過的文章，方便定期閱讀。

## 一封示意郵件

> **本週資安新聞**  
> 這次收錄兩則新文章。  
> 企業如何規劃備份演練　https://example.org/backup  
> 事件通報紀錄怎麼寫　https://example.org/response

上方是虛構的排版示意。實際的標題和連結取決於各來源在執行當時提供的內容。

## 第一次試用

請使用專用測試信箱，先將收件者設為自己。主程式有實際寄信功能，啟動前應確認所有收件者。

1. 安裝 Python 相依套件。

   ```sh
   python -m pip install requests beautifulsoup4
   ```

2. 執行 `python setting.py`，依提示填寫寄件信箱、收件者、主旨與開頭文字。[設定程式](setting.py)會將設定寫入本機的 `config.json`。若使用 Gmail，請依 [Google 的應用程式密碼說明](https://support.google.com/accounts/answer/185833)確認帳號是否支援，避免填入主要登入密碼。
3. 確認收件者後，執行 `python mail_test.py`。有新文章時會組成郵件並嘗試寄送，沒有新文章時則顯示提示。

`setting.exe` 和 `mail_test.exe` 是對應的封裝版本。以上指令以 Python 原始碼為準。

## 什麼情況下會重複寄送或漏掉文章？

[主程式](mail_test.py) 每次執行完成一輪整理。若要每日定時執行，需要另設排程，並固定工作目錄，讓每次執行都讀取同一份 `seen_news.txt`。

- 已見過的網址會在收集文章時寫入紀錄，寄送失敗時，直接重跑可能略過同一批文章。
- 清空或更換紀錄檔，可能讓已寄出的文章重新進入清單。
- 網站改版可能影響擷取結果。若長期沒有新文章，可先比較原站與程式輸出。

## 資料與授權

`config.json` 可能包含信箱與應用程式密碼。設定後請勿將本機內容提交到 Git，分享問題時也請遮蔽帳號和收件名單。

程式沿用 MIT 授權聲明。新聞內容權利歸各來源所有。
