## 概要
機能ごとにそれぞれの初期化を一箇所で定義するもの．サーバー起動時にパラメータが注入され，`onLoad`が呼ばれる．on/offが`Main.java`で切り替えられるようになる利点もある．また，各Classが何を行っているかがわかりやすくなると思われる．
## 共通で提供される機能
**Formatter**  
**CmdManager**  
**AreaSelector**  
Main内でそれらを用意して代入．をHandlerにHandleさせて開始させる．
この機能を前提に設計されていない部分は非効率．(system/selection/console/domain/input/portal/...)
実装がListener側に偏ってしまう可能性．
  
`@Enjoy`(享受)を設定すると標準で提供される機能ならば自動で代入．何を供給するかはMain.javaで決定？ChildPluginManagerが管理してload/enable/disableを行う．PluginやSchedulerなども投入できるのでは？
``` java
class Sample implements ChildPlugin {
  @Enjoy
  private Formatter formatter;
}
```
* Configの注入対象も`Container`などの修飾を必要とするようにして均衡を図る必要がある．
* 普通に初期化する場合と比べた時のメリットは？
* Commandの初期化しか必要でない場合や既にある程度完成している実装はどうする？
* インスタンスのコピーの発生に神経を使う
## 現在のところ実装するにはメリットが足りない