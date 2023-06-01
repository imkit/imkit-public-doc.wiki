Q1. 從 webhook 收到訊息後, 如果沒有要直接回訊息, 是否直接回 200 ok, 如果有要回, (根據文件) sender id 是要回? message 只能用文字而沒有 flex 等其他 type?

Ans: 
1. 可以只回 200，不回訊息。
2. Message 欄位只放 text。
3. flex 放在 contents 欄位，template 放在 template 欄位 (請參考 https://github.com/imkit/imkit-public-doc/wiki/%5BMessage%5D-Format#flex )，這部分是完全對照 LINE 的訊息格式 https://developers.line.biz/en/reference/messaging-api/#flex-message。