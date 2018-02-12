### Tree
Treeは名前通り木構造を持っており，読み書きが可能である．後述の`Injector`の注入先または注入元となる．  
**Data**  
圧縮済みファイルを外部から読み込む場合に用いる．Javaの`Serialize`を用いているため対象の内部変数に独自クラスを扱うことができる．

**Resource**  
Jarファイル中の圧縮済みファイルを読み込む場合に用いる．Javaの`Serialize`を用いているため対象の内部変数に独自クラスを扱うことができる．

**Config**  
Yamlファイルから設定を行う場合にこれを使用する．`key`をピリオドで区切ることで子要素を参照可能でファイルが唯一編集可能であるが，対象の内部変数に独自クラスを扱うことができない．

||Data|Resource|Config|
|:-:|:-:|:-:|:-:|
|Read|O|O|O|
|Write|O|X|O|

### Inject

操作を行う対象のフィールドに`@Inject`を付与する. 引数は設定項目のキーになる. `@Name`を付与されたフィールドは`Injector`によってインスタンスが生成される場合(`Map<String, Sample>`に対して注入を行った場合)に自動で名前が注入される. 使用例を以下に示す. 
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
上の例にはないが, 列挙型を指定した場合は文字列に変換されて保存される. 読み込み時に再び列挙型に変換されるが，大文字小文字は区別されない. 他にも`Map`や`List`なども使用できる. 入れ子にすることも可能である. `Injector`の使用例を示す. 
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
> `Tree`の仕様で一つ特徴的なのがキーとして常に空文字を持っている扱いになっている点である. このため, `Tree::get`メソッドにてキーに空文字を指定すると`Tree`の保持しているデータを取得できる. ただし, `Tree::set`は許可されない.   
> 基本的に`Injector`による注入対象は内部変数に`@Inject`を付与されたものが存在するものに限らる．しかし，例外として`Map<String, Sample>`のようなデータに対しても注入を行うことができる．