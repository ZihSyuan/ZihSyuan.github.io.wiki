## Frontend
Q: when send request with payload to backend, `new Date()`之類的Date object會變成什麼樣的形式? 

Ans:

一般而言，Date object會轉換成ISOString，如："2021-12-03T02:00:19.000Z"。

因為在做payload的打包時，我們通常會直接做`JSON.stringify(payload)`。那`JSON.stringify`預設的行為如下
> If the value has a toJSON() method, it's responsible to define what data will be serialized.
> -- from [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify#description)

接著去查Date object的`toJSON()`，可以查到預設行為如下
> Calling toJSON() returns a string (using toISOString()) representing the Date object's value. This method is generally intended to, by default, usefully serialize Date objects during JSON serialization.
> -- from [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toJSON#description)

因此在Backend時，我們通常接到前端傳來的時間都會是ISOString，而且時區會在UTC-0。
> The timezone is always zero UTC offset, as denoted by the suffix "Z".
> -- from [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)

***

## Backend
### local develop
- Q1. `yarn start:dev`後的server, 在哪個時區?

`node`預設會使用本機的時區，因為我們在UTC+8(Taiwan)，所以目前直接啟動起來的server會跑在UTC+8的時區。

因為server時區不在UTC-0的話，nest會有一些預轉換，導致處理時間相關的參數會亂掉，因此我們的啟動指令會改成

`"start:dev": TZ=UTC nest start --watch`

強制local server在UTC-0的時區啟動(和aws一致)，避免在做時間相關的操作時會有不如預期的情況發生。


- Q2. Docker內的MySQL在哪個時區?

在UTC-0的時區，我們可以用Query `SELECT @@global.time_zone, now();` 來檢示確認。

執行上述Query後，應該會看到 "SYSTEM, 2021-12-03 02:00:19" 這樣子的回應。因為我們的MySQL啟在Docker內，所以我們知道這個System指的是Docker，因此我們可以再去找Docker的時區在哪。
目前找到的文章表示：
> The default time-zone for any Docker container is UTC. In the case where you want the Docker container's time-zone to be in sync with the host machine's time-zone, you can apply these changes either in the Docker file or in the Docker-Compose YAML file.
> Docker containers always use the system clock of the host machine but it sets its time-zone as UTC.
> -- [from](https://docs.tibco.com/pub/om-ll/5.0.0/doc/html/GUID-0618A976-3E0A-4750-B44E-F329452C05CE.html)

綜合上述，我們推論也肯定現在Local的MySQL在UTC-0的時區。

### AWS environment
- Q1. EC2上的Server在哪個時區?

預設會在UTC-0的時區。還要再查找AWS的相關文件佐證，但目前測試是都會在UTC-0的時區內。


- Q2. RDS的MySQL在哪個時區?

在UTC-0的時區，我們可以用Query `SELECT @@global.time_zone, now();` 確認。

執行上述Query後，應該會看到 "UTC, 2021-12-03 02:00:19" 這樣子的回應。

還要再查找AWS的相關文件佐證，RDS應該可以另外設定時區，但如果沒有特別設定，預設應該都會在UTC-0。