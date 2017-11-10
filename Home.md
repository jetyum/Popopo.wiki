# API (v1.1.0)
## Command
コマンドの定義はアノテーション`Command`を付与したクラス内で行います. 例を示します. 
``` java
@Command(name = "sample")
public class SampleCommand {
    @SubCommand(name = "add")
    public void onAddCommand(Notice n, Player p) {
        // do something
    }

    @SubCommand(name = "remove")
    public void onRemoveCommand(Notice n, Player p) {
        // do something
    }

    @NameGetter(Player.class)
    public Set<String> getPlayerNames() {
        // returning player names
    }

    @ValueGetter(Player.class)
    public Player getPlayer(Notice n, String arg) {
        // getting instance of player class
    }
}
```
このように定義します. `@SubCommand`の引数はサブコマンドの名前となります. 複数設定しても構いません. このアノテーションを付与したメソッドの入力引数の`Notice`以降がそのままコマンドの入力引数に設定されます. ここに`String`以外を使用する場合は必ずこれとは別にサンプルに示したような`@ValueGetter`を付与したメソッドを用意する必要があります. 補完を使用する場合は`@NameGetter`を付与したメソッドを用意してください. 
> **Note**
> アノテーションを付与するメソッドの引数と戻り値は次のように定義しなければ期待する動作を保証できません. 
> `@SubCommand`  始めに`Notice`で以降は任意に定義する. 戻り値はなし. 
> `@NameGetter`  引数は取らず, 戻り値は`Set<String>`と定義する. 
> `@ValueGetter`  引数は`Notice`, `String`の順に定義する. 戻り値は任意. 

ここで定義したコマンドはMain文に次を追加することで`plugin.yml`に設定済みならばすぐに使用できます. 
``` java
CmdManager m = new CmdManager(plugin, formatter);

m.register(new SampleCommand());
```

## IO & Injection
操作を行う対象のフィールドに`@Inject`を付与します. 引数は設定項目のキーになります. `@Name`を付与されたフィールドは`Injector`によってインスタンスが生成される場合に自動で名前が注入されます. 使用例を以下に示します. 
``` java
public class Sample {
    @Name
    private String name;

    @Inject(key = "num")
    private int num = 10;

    @Inject(key = "text")
    private String text = "hello!";
}
```
上の例にはありませんが, 列挙型を指定した場合は文字列に変換されて保存されます. 読み込み時に再び列挙型に変換されますが大文字小文字は区別されません. 他にも`Map`や`List`なども使用できます. 入れ子にすることも可能です. 

``` yml
sample:
  num: 10
  text: hello!
```
Yamlファイルから設定を行う場合には`Config`を, 設定ファイルを圧縮してしまっておいてjarファイル外から使用する場合には`Data`, jarファイル内から使用する場合には`Resource`を使用します. 例を示します. 
``` java
Sample sample = new Sample();
Config c = new Config(plugin, path);

// load
c.load();
Injector.inject(c, sample);

// save
Injector.inject(sample, c);
c.save();
```
> **Note**
> `Tree`の仕様で一つ特徴的なのがキーとして常に空文字を持っている扱いになっている点です. このため, `Tree::get`メソッドにてキーに空文字を指定すると`Tree`の保持しているデータを取得できます. ただし, `Tree::set`は許可されません. 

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