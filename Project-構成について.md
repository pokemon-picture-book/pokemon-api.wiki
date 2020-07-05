### ファイル名

* クラスやインターフェースの場合はパスカルケースでのファイル名とします  
ex) `SearchPokemon.ts`
* それ以外のファイル名はケバブケースとします  
ex) `search-pokemon.ts`
* 各レイヤーごとにそのレイヤー名をファイルに含めるようにしてください  
ex) `SearchPokemon.controller.ts` / `SearchPokemon.usecase.ts` / `search-pokemon.function.ts`
* 型ファイルには `XXX.d.ts` とのように `.d.` を含めるようにしてください

### レイヤー

本プロジェクトではクリーンアーキテクチャを採用しています  
以下に各レイヤーを記載します

```
@types
  -> 型情報を定義します
controller
  -> API のエンドポイントとなるクラスを定義します
domain
  -> ビジネスロジックを定義します。その他に DB とやり取りするための箱情報定義などを行います
infrastructure
  -> 外部ライブラリ・サービスとの連携処理を定義します
interactor
  -> ユースケースを実態とした処理を定義します
presenter
  -> リクエストを受けた client に返すための値にマッピングする処理を定義します
registory
  -> DI コンテナとなります
usecase
  -> ユースケースを定義します
```