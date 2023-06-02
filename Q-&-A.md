Q1. 從 webhook 收到訊息後, 如果沒有要直接回訊息, 是否直接回 200 ok, 如果有要回, (根據文件) sender id 是要回? message 只能用文字而沒有 flex 等其他 type?

Ans: 
1. 可以只回 200，不回訊息。
2. Message 欄位只放 text。
3. flex 放在 contents 欄位，template 放在 template 欄位 (請參考 https://github.com/imkit/imkit-public-doc/wiki/%5BMessage%5D-Format#flex )，這部分是完全對照 LINE 的訊息格式 https://developers.line.biz/en/reference/messaging-api/#flex-message。

Q2. 我們主動 send message 時 
    a. 昨天看到的 endpoint 好像沒有在文件裡
    b. Header: API_KEY 要傳 ?
    c. Post Body
       i. 哪些欄位是必須? 是否可以只傳 room, message, messageType, sender 四個
       ii. room 填 webhook 收到的 room id 即可?
       iii. sender 要填?


Ans:
a. endpoint 為 https://imkit-dev.funtek.io
b. API_KEY 要傳 **fangho_imkit_0412_2018_001_apikey**
c.i 可以只傳只傳 room, message, messageType, sender 四個
c.ii 對，就是要send message到哪個room, 就填哪個room id
c.iii sender 請填 **ho2** (ho2 是我們預先建立好的帳號) 以下是範例:

`POST /messages/ HTTP/1.1`
`API_KEY: API KEY`
`Content-Type: application/json; charset=utf-8`
`Host: Chat Server Host Name`
`Connection: close`
`User-Agent: Paw/3.1.8 (Macintosh; OS X/10.13.6) GCDHTTPRequest`
`Content-Length: 75`

`{"room":"demo-room","message":"hhhooo","messageType":"text","sender":"ho2"}`






