### How to use
コマンドの定義はアノテーション`Command`を付与したクラス内で行う. 例を示す. 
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
このように定義する. `@SubCommand`の引数はサブコマンドの名前となる. 複数設定しても構わない. このアノテーションを付与したメソッドの入力引数の`Notice`以降がそのままコマンドの入力引数に設定される. ここに`String`以外を使用する場合は必ずこれとは別にサンプルに示したような`@ValueGetter`を付与したメソッドを用意する必要がある. 補完を使用する場合は`@NameGetter`を付与したメソッドを用意する. 
> **Note**
> アノテーションを付与するメソッドの引数と戻り値は次のように定義しなければ期待する動作を保証できない.  
> `@SubCommand`  始めに`Notice`で以降は任意に定義する. 戻り値はなし.  
> `@NameGetter`  引数は取らず, 戻り値は`Set<String>`と定義する.  
> `@ValueGetter`  引数は`Notice`, `String`の順に定義する. 戻り値は任意.  

ここで定義したコマンドはMain文に次を追加することで`plugin.yml`に設定済みならばすぐに使用できる. 
``` java
CmdManager m = new CmdManager(plugin, formatter);

m.register(new SampleCommand());
```