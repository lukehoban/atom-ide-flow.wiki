# MongoDB 一小時 卡友會

## 書籍MongDB 權威指南 心得筆記

---
### 第三章 創建,更新,刪除文章
3.3 使用修改器
     $inc定義一個基礎數值,再以增量方式運算
     $ set如果沒有該鍵值,則會create一個,若有就直接update 
     常見問題 更新一筆資料時 如果只是要更新某個資料要用$set 不然很容易整筆被替換
     $addToset 避免重複
     $each & addToset
     $pop & $pull
     $push & $inc
     $upsert 第三個參數 true  "insert 與 update 用同一隻"
     更新多個文擋 update 第四個參數 true
	 getLastOpStatus 可以知道更新了多少文擋狀況
     getLastError
     返回已更新的文擋 線程有前後順序,避免AB開擋搶拍 使用 findAndModify

3.4 安全操作
     離弦之箭  不問是否成功 不報錯
	 安全代價是速度 getLastError


3.5 請求和連結
    線程的結果會有極小時間的誤差
     
---

### 第四章 查詢
4.1 查詢  {} 可以只返回 要查詢的鍵值  ,查詢數值要用常量 
4.2 查詢條件 
    4.2.1 比較操作符  &lt (>), $lte(>=) ,$gt(<) ,$gte(<=) ,$ne(<>)
    4.2.2 兩種or查詢  使用 $in 或使用陣列
    4.2.3 使用$not 配 $mod (參數一除數,參數二餘數) 運算 
    4.2.4 查詢規則 一個鍵可以有很多條件,但不能有多個修改器
4.3 特殊查詢
    4.3.1 null 因為mongodb 沒有 $ eq 所以要這樣下  db.c.find("z":{$in:[null],$exists:true})  
    4.3.2 正規是表示  也可以把正規劃 塞到json
    4.3.3 查詢數據 
          查詢結果多比要使用$all否則只會show一筆          
		  匹配模式 一般的話是完全匹配 ex {fruit:["apple","banner","peach"]} 順序與陣列內容都要一致
          可以使用 key.index查詢陣列
          $size 查詢物件陣列大小
          $slice 查詢比數  $slice:10前10筆  $slice:-10最後10筆  $slice[23,10] 陣列23後取10筆 如果不足10就到最後
    4.3.4 查詢內嵌文擋
          使用點查詢  例如 {"name.first":"joe","name.last":"chi"}
          $elemMatch 限定條件進行分組,對於一個內坎的文件多鍵查詢時使用
    
	4.4 $where
	     建議不要用會很佔資源
    4.5 游標  存在一個容器內要用在使用  limit sort skip 用法  sort對{'price',1}為asc {'price',-1}為desc
    避免使用skip 方法 例如取出100筆然後要取第二頁時抓最後一筆的時間find lastdate 在limit100
    4.5.2 避免用 skip 如果要random 就先在table欄位 先設一個random 然後在查詢時直接random一個數值去比對
    4.5.3 高級查詢選項 輔助用 $maxscan $min $max $hint $explain $snapshot 用法 db.polodb.find().explain() 
    4.5.4 取得一致結果 使用$snapshot
    
---
    


### 第五章 索引
5.1 索引簡介
    優化查詢
	使用ensureIndex方法可以建立索引位置在 db.集合.index底下,可以搭配explain查看 擴展索引 方法要正確
    為排序創建索引否則排序時會耗損內存

5.2 唯一索引
 	
5.3 使用explain和hint
5.4 索引管理
5.5 地理空間索引

---


### 第六章 聚合

6.1 count
6.2 distint
6.3 group
6.4 MapReduce

---

### 第七章 進階指南

7.1 數據庫命令
7.2 固定集合
7.3 GridFs 儲存文件
7.4 服物器專腳本
7.5 數據庫引用

---

### 第八章 管理

8.3 安全和認證
8.4 備份和修復 

---

### 第九章 複製

9.1 主從複製
9.2 副本集
9.3 在服務器上執行操作
9.4 工作原理
9.5 管理

---

### 第十章 分片

10.1 分片簡介
10.2 MongDB中的自動分片
10.3 片鍵
10.4 建立分片
10.5 生產配置
10.6 管理分片

