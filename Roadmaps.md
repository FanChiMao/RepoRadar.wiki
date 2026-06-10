# TODO  
- [ ] 即便關閉應用程式, AI 排程設定的時間依樣能觸發  
- [X] 右下角 AI 助手的範例按鈕點擊後 應不要立刻送出, 讓行為更一致 ([PR#13](https://github.com/FanChiMao/RepoRadar/pull/13))
- [ ] API Key expose issue, 考慮加密
- [X] Lint check ([PR#13](https://github.com/FanChiMao/RepoRadar/pull/13))
- [ ] CI 加入 lint / unit tests


# Known Issues
- [ ] Issue 數量過多 fetch 的時候 會出現 422 (ex: https://github.com/microsoft/vscode)  
- [ ] AI 排程 因單執行緒, 設定同一時間的排程會出現 race condition, 若第一個執行的任務超過第二個排程時間, 第二個排程不會被觸發