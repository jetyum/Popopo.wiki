# API (v1.1.0)
## Message
プレイヤーにメッセージを送る例を示します. 
``` java
Notice n = Notice.create(formatter, player);

n.info("info", "Welcome to Server!!");
```
サーバー全体にブロードキャストする例を示します. 
``` java
Notice n = Notice.create(formatter);

n.info("info", "Hello!! Everyone!!");
```

## NBT
## Selection