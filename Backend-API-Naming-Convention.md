### 大致上API的命名有2種做法

方法一．搭配Http method的CRUD開法 (RESTful API)
例
- `/product, GET`
- `/product/:id, GET`
- `/product, POST`
- `/product/:id, Patch/Put`
- `/product/:id, Delete`
- 優點：CRUD分別對應http method，簡潔
- 缺點：因為express routing規則的關係，在寫controller時會有先後順序的差別
- 例：先寫 /products/:id, GET 再寫/products/link, GET 的話，實際上在trigger endpoint的話，會優先mapping到 /products/:id 的規則
https://expressjs.com/en/guide/routing.html

方法二．每個Endpoint要做什麼分別命名
例
- `/product/find, GET`
- `/product/find/:id, GET`
- `/product/create, POST`
- `/product/update/:id, PATCH/Put`
- `/product/delete/:id, DELETE`
- 優點：根據endpoint的命名知道其功能；可以分更多層處理各項操作
- 缺點：較為瑣碎不簡潔，且意思與HTTP method重覆性高 (如果沒有其他更複雜的endpoint的話)

***

## 可行的約定做法
方法一結合方法二混用，減少route衝突的問題，使得我們寫endpoint不用刻意注意endpoint定義的先後順序問題。

GET的做法(方法二)：因為通常我們會開很多GET的endpoint，因為提早分層可以減少route衝突的問題。
- `/product/find, GET`
- `/product/find/:id, GET`

POST, PATCH, PUT的做法(方法一變形)：單純的create和update就將id資訊放在Body內，路徑上不帶id。如果有其他操作定義，再自行追加endpoint。如此可以減少route衝突的問題。
- `/product, POST`
- `/product, Patch/Put`

DELETE的做法(方法一)：將id資訊放在路徑上。因為delete的endpoint數量相較少，比較低會遇route衝突的問題。
- `/product/:id, Delete`

***

參考文件
- https://swagger.io/blog/api-design/api-design-best-practices/
- https://restfulapi.net/resource-naming/