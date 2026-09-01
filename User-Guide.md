# ユーザーガイド

## 概要

**feeding_with_spice** は、Sophisticated Backpacks の給餌アップグレード（Feeding Upgrade）と、Spice of Life 系 MOD の「食事の多様性」システムを連携させる MOD です。

- 通常の **Feeding Upgrade** … 挙動は本家のまま（インベントリを上から順に見て、条件を満たした最初の食料を食べさせる）。
- **Advanced Feeding Upgrade** … バックパック内の食べられる食料の中から、**今食べたときに Spice of Life の食事多様性スコアが最も上がる** ものを選んで食べさせる。

「同じものばかり食べて多様性ボーナスが減る」のを避け、手持ちの食料を自動で最適に消費してくれます。

---

## 必要 MOD

| MOD | 備考 |
|---|---|
| **NeoForge** | 21.1.x（Minecraft 1.21.1 用） |
| **Sophisticated Backpacks** / **Sophisticated Core** | 給餌アップグレードの本体 |
| **Spice of Life: Onion Edition**（`solonion`） | 食事多様性の計算元。**必須依存** |
| **CreativeCore** | `solonion` の必須依存として一緒に必要 |

`solonion` は「食べた食料の種類・時期で多様性スコアが決まり、多様なほどベネフィット（効果）が付く」タイプの Spice of Life フォークです。設定で多様性の計算方法やベネフィット内容を変更できます。

> **注意:** `solcarrot`（Carrot Edition）には多様性スコアの API がないため、この MOD では利用できません。必ず **Onion Edition** を導入してください。

---

## 導入方法

1. Minecraft 1.21.1 + NeoForge 21.1.x を用意する
2. `mods` フォルダに以下を入れる
   - `feeding_with_spice-x.y-1.21.1.jar`
   - Sophisticated Backpacks / Sophisticated Core
   - Spice of Life: Onion Edition
   - CreativeCore
3. ゲームを起動する

`solonion` または `sophisticatedbackpacks` が無いと `feeding_with_spice` はロードされません（ハード依存）。

---

## 使い方

### 通常の Feeding Upgrade

本家と同じです。バックパックに入れると、装備者が空腹になったときインベントリ内の食料を自動で食べさせます。食料の選び方はスロット順（上から最初に条件を満たしたもの）で、この MOD では変更しません。

### Advanced Feeding Upgrade

「多様性が最も上がる食料を優先」する挙動になります。

- バックパックに **Advanced Feeding Upgrade** を入れる
- アップグレードの GUI で
  - **フィルター** … 食べてよい食料を制限（設定するとフィルターに合う食料だけが対象）
  - **給餌する空腹度** … `Hungry`（満腹でなければ）/ `Half shanks` / `Almost dead` の3段階
  - **負傷時は即座に給餌** … 体力が減っているとき、空腹度設定を無視して食べる
- これらの条件を満たす食料の中から、`solonion` の多様性スコアが最も上がるものを1つ選んで食べさせます

毎回1個ずつ食べ、空腹が満たされるまで短い間隔で繰り返します。

---

## Advanced Feeding Upgrade のレシピ

この MOD はバニラの Advanced Feeding Upgrade のレシピを**上書き**します。

```
 A         A = 金のリンゴ（エンチャント）  minecraft:enchanted_golden_apple
G V G      G = 金ブロック                minecraft:gold_block
 L         V = Feeding Upgrade（中央）   sophisticatedbackpacks:feeding_upgrade
           L = ゴールデンランチボックス   solonion:golden_lunchbox
```

- 中央に **Feeding Upgrade**、上に **エンチャントされた金のリンゴ**、左右に **金ブロック**、下に **ゴールデンランチボックス**
- 元の Feeding Upgrade に設定していたフィルターや空腹度設定は、クラフト後の Advanced Feeding Upgrade にそのまま引き継がれます

---

## 挙動の詳細

### 「最適な食料」の決め方

`solonion` の `simulateEat`（その食料を今食べたと仮定したときの多様性スコアの増分）を、対象となる各食料について計算し、**増分が最大**のスロットを選びます。

- 最近食べていない食料 / 複雑な（材料が多い）食料ほど増分が大きくなりやすい
- すでに何度も食べている食料は増分が小さく（0 や負になることもある）、優先度が下がる
- 候補が同点なら、スロット番号が若い方を選びます

### 給餌の条件

Advanced でも、本家 `tryFeedingStack` と同じ受け入れ条件（`給餌する空腹度` 設定、負傷時の即時給餌）を満たす食料だけが候補になります。条件を満たす食料が1つも無ければ何も食べません。

### 修正済みの不具合

旧 1.20.1 版で報告されていた「**ログイン直後に食料を大量消費して手持ちのスタックまで消える**」現象を修正しています。原因は本家 `tryFeedingStack` が食料を一時的にメインハンドへ移して `use()` を呼ぶ際、バニラの「アイテム使用中」状態が残ってしまうことでした。この MOD では該当箇所を差し替えて副作用が残らないようにしています（通常・Advanced 両方に適用）。

---

## FAQ

**Q. 通常の Feeding Upgrade でも多様性優先にしたい**
現状は Advanced 限定です。通常版はバニラ挙動を維持します。

**Q. `solcarrot`（Carrot Edition）でも動く?**
動きません。多様性スコアの API がある **Onion Edition** が必須です。

**Q. Sophisticated Storage の Advanced Feeding Upgrade でも効く?**
登録名が `advanced_feeding_upgrade` であれば同様に多様性優先になります。

**Q. アーマースタンドや設置したバックパックが近くのプレイヤーに給餌する機能は?**
その経路は現状バニラ挙動（多様性優先は適用されません）。詳細は [[Developer-Guide#既知の制限と今後の課題]] を参照。

**Q. レシピが変わっていない / 旧レシピのまま**
他の MOD やデータパックがレシピをさらに上書きしている可能性があります。競合を確認してください。
