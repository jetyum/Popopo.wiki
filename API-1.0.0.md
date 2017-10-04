## Command
コマンドの定義は`Command`をimplementsしたクラス内で行います. 例を示します. 
``` java
public class SampleCommand implements Command {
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

m.register("sample", new SampleCommand());
```

## Config
操作を行う対象のフィールドに`@Property`を付与します. 引数は設定項目のキーになります. 使用例を以下に示します. 
``` java
public class Sample {
    @Property(key = "num")
    private int num = 10;

    @Property(key = "text")
    private String text = "hello!";
}
```
上の例にはありませんが, 列挙型を指定した場合は文字列に変換されて保存されます. 読み込み時に再び列挙型に変換されますが大文字小文字は区別されません. 他にも`Map`や`List`なども使用できます. 
> **Note**
> あまり入れ子にしすぎると扱えません. `Map<List<Map>>`などの場合がそうです. ただし, `Map<Map<Map>>`は読めます. 

``` yml
sample:
  num: 10
  text: hello!
```
Yamlファイルから設定を行う場合には`YamlConfig`を, 設定ファイルを圧縮してしまっておく場合には`GzipConfig`を使用します. 例を示します. 
``` java
Sample sample = new Sample();
YamlConfig yml = YamlConfig();
Serializer<Sample> serializer = new Serializer<>(yml);

// serialize
serializer.read(input, sample);

// deserialize
serializer.write(file, sample);
```
`ConfigIO`を使えばより簡単に記述できます. 
```java
ConfigIO io = new ConfigIO();

// read
Sample sample = io.read(path, new Sample());

// write
io.write(path, sample);
```

## Message
プレイヤーにメッセージを送る例を示します. 
``` java
Notice n = Notice.create(formatter, player);

n.info("info", "Welcome to Server!!");
```
サーバー全体にブロードキャストする例を示します. 
``` java
Notice n = Notice.newFrom(formatter);

n.info("info", "Hello!! Everyone!!");
```

## NBT
## Selection