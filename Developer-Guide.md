# 開発者ガイド

## 概要

`feeding_with_spice` は **純粋な Mixin MOD** です。独自のブロック・アイテム・レシピ登録はほぼ持たず、Sophisticated Core の `FeedingUpgradeWrapper` の挙動を Mixin で書き換え、`solonion`（Spice of Life: Onion Edition）の多様性 API を呼び出します。加えて Advanced Feeding Upgrade のクラフトレシピをリソースオーバーライドで差し替えます。

---

## 開発環境セットアップ

| 項目 | バージョン |
|---|---|
| Minecraft | 1.21.1 |
| NeoForge | 21.1.249（`neoforge.mods.toml` の範囲は `[21.1.0,)`） |
| ビルド | ModDevGradle `2.0.146` |
| Java | 21（`java.toolchain.languageVersion = 21`） |
| Gradle | 8.10.2（wrapper） |
| マッピング | Parchment `2024.11.17-1.21.1` |

```bash
./gradlew build        # jar をビルド（build/libs/feeding_with_spice-<ver>-1.21.1.jar）
./gradlew runClient    # 開発クライアント起動
./gradlew runServer    # 開発サーバー起動
```

初回は NeoForge のダウンロードと Minecraft のデコンパイルで数分かかります。

---

## 依存構成

依存 MOD の jar は Maven ではなく `libs/` に直接置き、`build.gradle` の flatDir + `fileTree` で読み込みます。

```
libs/
├── sophisticatedcore-1.21.1-1.4.90.2299.jar
├── sophisticatedbackpacks-1.21.1-3.25.78.2107.jar
├── Spice of Life Onion_NEOFORGE_v1.5.6_mc1.21.1.jar   (modId: solonion)
├── CreativeCore_NEOFORGE_v2.13.44_mc1.21.1.jar        (solonion の必須依存)
└── 1.20.1/                                            (旧 Forge 版。比較用。ビルド対象外)
```

`build.gradle`:

```groovy
dependencies {
    // libs 直下のみ（非再帰）。libs/1.20.1/ は含まれない
    implementation fileTree(dir: 'libs', include: ['*.jar'])
}
```

NeoForge の製品 jar は開発環境と同じ Mojang マッピングなので、Forge のような `fg.deobf()` は不要です。`runClient` は `implementation` の jar を FML が MOD として認識してロードします。

`neoforge.mods.toml` で宣言している依存:

| modId | versionRange |
|---|---|
| `neoforge` | `[21.1.0,)` |
| `minecraft` | `[1.21.1,1.21.2)` |
| `sophisticatedcore` | `[1.4.87,)` |
| `sophisticatedbackpacks` | `[3.25.0,)` |
| `solonion` | `[1.5.0,)` |

`creativecore` は `solonion` 経由の推移的依存のため未宣言（必要なら追記可）。

---

## アーキテクチャ

```
FeedingUpgradeWrapper#tick
   └─ feedPlayerAndGetHungry(player, world)   ← @Redirect でフック
        ├─ 通常 Feeding Upgrade  → @Invoker で本家 feedPlayerAndGetHungry をそのまま実行
        └─ Advanced Feeding Upgrade
             └─ fws$FixTryFeedingFoodFromStorage
                  ├─ fws$findHighestNutritionFood   … 候補適格判定 + solonion simulateEat で最良スロット決定
                  └─ @Invoker callTryFeedingStack   … 消費処理は本家に委譲
                       └─ ItemStack#use(...)         ← @Redirect で startUsingItem 副作用を除去
```

### solonion API の対応

| 旧（solapplepie / `com.tarinoita.solsweetpotato`） | 新（solonion / `team.creative.solonion`） |
|---|---|
| `FoodList.get(player)` | `SOLOnionAPI.getFoodCapability(player)` → `FoodPlayerData` |
| `foodList.simulateFoodAdd(stack.getItem())` | `foodData.simulateEat(player, stack)`（`LivingEntity` + `ItemStack`） |
| `foodList.foodDiversity()` | `foodData.foodDiversity(player)` |

`simulateEat` は副作用なし（内部でローカルコピーを作って `calculateDiversity(仮) - foodDiversity()` を返すだけ）なので、毎 tick・全スロットに対して呼んで問題ありません。返り値は多様性の**増分**で、負になることがあります。

---

## Mixin の内訳

`src/main/resources/mixins.feeding_with_spice.json`（refmap なし。全ターゲットが `remap = false` の Sophisticated クラスか、名前解決可能な vanilla メソッドのため）。

### `FeedingUpgradeWrapperMixin`（`@Mixin(FeedingUpgradeWrapper.class)`）

| メンバー | 種別 | 役割 |
|---|---|---|
| `redirectFeedPlayerAndGetHungry` | `@Redirect`（`method = "tick"`, `feedPlayerAndGetHungry` 呼び出し, `remap = false`） | Advanced 判定 → 独自ロジック / 通常は本家へ委譲 |
| `fws$isAdvancedFeedingUpgrade` | `@Unique` | アップグレードアイテムの登録名で Advanced 判定（後述） |
| `fws$useWithoutStartUsing` | `@Redirect`（`method = "tryFeedingStack"`, `ItemStack.use(...)` 呼び出し） | `startUsingItem()` を起こさず `CONSUME` 相当だけ返す（ログイン爆食・手持ちスタック消滅の修正） |
| `fws$FixTryFeedingFoodFromStorage` | `@Unique` | 最良スロットを決め、`callTryFeedingStack` で消費 |
| `fws$findHighestNutritionFood` | `@Unique` | `isEdible` + `matchesFilter` + `isHungryEnoughForFood`（or 負傷時即時給餌）を満たす食料の中で `simulateEat` 最大のスロットを返す（該当なしは `-1`） |

`@Shadow private final FilterLogic filterLogic;` … 本家のフィルターを参照（コンストラクタ代入は Mixin 慣用パターン）。

### `FeedingUpgradeWrapperInvoker`（`@Mixin(value = FeedingUpgradeWrapper.class, remap = false)` interface）

`@Invoker` で本家 private メソッドを呼ぶ:

| メソッド | ターゲット |
|---|---|
| `callIsEdible` | `isEdible(ItemStack, LivingEntity)`（static。Mixin が INFO を出すが static プロキシを生成して動作） |
| `callIsHungryEnoughForFood` | `isHungryEnoughForFood(int, ItemStack, Player)` |
| `callShouldFeedImmediatelyWhenHurt` | `shouldFeedImmediatelyWhenHurt()` |
| `callFeedPlayerAndGetHungry` | `feedPlayerAndGetHungry(Player, Level)` … 通常 Feeding Upgrade でバニラ挙動を呼ぶ |
| `callTryFeedingStack` | `tryFeedingStack(Level, int, Player, Integer, ItemStack, ITrackedContentsItemHandler)` … 消費処理の委譲先 |

> `@Invoker` は `tick` 内の `@Redirect` とは別経路なので、`redirectFeedPlayerAndGetHungry` から `callFeedPlayerAndGetHungry` を呼んでも再帰しません。

### `UpgradeWrapperBaseAccessor`（`@Mixin(UpgradeWrapperBase.class)`）

| `@Accessor` | フィールド |
|---|---|
| `getStorageWrapper()` | `storageWrapper` |
| `getUpgrade()` | `upgrade`（アップグレードアイテムの `ItemStack`。Advanced 判定に使用） |

---

## Advanced 判定ロジック

```java
String path = BuiltInRegistries.ITEM
        .getKey(accessor.getUpgrade().getItem())
        .getPath();
return path.contains("advanced") && path.contains("feeding");
```

- `sophisticatedbackpacks:advanced_feeding_upgrade` → Advanced
- `sophisticatedbackpacks:feeding_upgrade` → 通常
- Sophisticated Storage の `advanced_feeding_upgrade` にも一致

`FeedingUpgradeItem` には `isAdvanced()` 相当が無く、`getFilterSlotCount()` は `IntSupplier`（config 依存）で不安定なため、登録名マッチを採用しています。より厳密にしたい場合は完全一致（`equals("advanced_feeding_upgrade")`）に変更可。

---

## レシピオーバーライド

`src/main/resources/data/sophisticatedbackpacks/recipe/advanced_feeding_upgrade.json`

- SB と同じパスに置くことで上書き（`feeding_with_spice` は `sophisticatedbackpacks` の後にロードされるため、MOD リソースの優先度が高い）
- `"type": "sophisticatedcore:upgrade_next_tier"` を維持 → クラフト入力の Feeding Upgrade の設定（フィルター等）を結果に引き継ぐ。JSON 形式はバニラの shaped レシピと同じ（`pattern` / `key` / `result`）
- レシピ解禁アドバンスメント（`advancement/recipes/misc/advanced_feeding_upgrade.json`）は「Feeding Upgrade 所持」がトリガーで、新レシピでも有効なため未オーバーライド

万一オーバーライドが効かない環境では、専用データパック化、または `neoforge:remove_recipe` + 独自 ID の新レシピに切り替える。

---

## 依存バージョンの更新手順

1. `libs/` の該当 jar を差し替え（旧版は削除 or `libs/1.20.1/` のように退避）
2. `gradle.properties` … `neo_version` / `parchment_mappings_version` 等
3. `src/main/resources/META-INF/neoforge.mods.toml` … `sophisticatedcore` / `sophisticatedbackpacks` / `solonion` の `versionRange`
4. `./gradlew --refresh-dependencies build` で解決確認
5. `./gradlew runClient` で
   - `Mixing ... into ...FeedingUpgradeWrapper` が3件出る
   - `InvalidInjectionException` / `Critical injection failure` が無い
   - ワールドに入って Advanced / 通常の給餌挙動を確認
6. API が変わっている場合の確認ポイント
   - `FeedingUpgradeWrapper#tick` / `feedPlayerAndGetHungry` / `tryFeedingStack` / `isEdible` / `isHungryEnoughForFood` / `shouldFeedImmediatelyWhenHurt` のシグネチャ
   - `UpgradeWrapperBase` の `storageWrapper` / `upgrade` フィールド
   - `FilterLogic#matchesFilter`
   - `solonion` の `SOLOnionAPI.getFoodCapability` / `FoodPlayerData.simulateEat`（`javap -p -c` で確認）

```bash
# 例: 依存 jar の該当クラスをディスアセンブルして差分確認
mkdir /tmp/x && cd /tmp/x
unzip -o path/to/sophisticatedcore-x.y.z.jar 'net/p3pp3rf1y/sophisticatedcore/upgrades/feeding/FeedingUpgradeWrapper.class'
javap -p -c net.p3pp3rf1y.sophisticatedcore.upgrades.feeding.FeedingUpgradeWrapper
```

---

## 既知の制限と今後の課題

### 非プレイヤー装備経路は未フック

`FeedingUpgradeWrapper#tick` は、装備者が Player でない場合（アーマースタンド等に装着、または設置バックパック）に近くのプレイヤーを探して給餌する分岐を持ちます。その `feedPlayerAndGetHungry` 呼び出しは合成ラムダ `lambda$tick$N` 内にあり、`@Redirect(method = "tick")` の対象外です。この経路はバニラ挙動（多様性優先なし・ログイン修正なし）になります。
対応するなら `method = "lambda$tick$*"` を追加した2つ目の `@Redirect`、または `@Redirect(method = {"tick", "lambda$tick*"})` を検討。

### Advanced 判定が登録名依存

`advanced` かつ `feeding` を含む登録名でのみ Advanced 扱い。命名規則が異なる第三者 MOD の給餌アップグレードには効かない。

### solonion 依存

`FoodPlayerData` / `SOLOnionAPI` を直接参照。`solonion` はハード依存なので通常は問題ないが、依存を外す場合はここも要変更。

---

## 1.20.1 (Forge) 版との主な差分

| | 1.20.1 | 1.21.1 |
|---|---|---|
| ローダー | Minecraft Forge 47.x | NeoForge 21.1.x |
| ビルド | ForgeGradle + Librarian + SpongeMixin plugin | ModDevGradle |
| Java | 17 | 21 |
| メタデータ | `META-INF/mods.toml` | `META-INF/neoforge.mods.toml` |
| Spice of Life | `solapplepie`（`com.tarinoita.solsweetpotato`） | `solonion`（`team.creative.solonion`） |
| 多様性 API | `FoodList.simulateFoodAdd(Item)` | `FoodPlayerData.simulateEat(LivingEntity, ItemStack)` |
| Advanced 限定 | なし（全給餌アップグレードで発動） | あり |
| ログイン爆食修正 | なし | あり（`ItemStack.use` の `@Redirect`） |
