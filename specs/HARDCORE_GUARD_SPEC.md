# Minecraft 統合版 ハードコア荒らし対策アドオン（hardcore_guard）仕様書

本書は、Minecraft Bedrock Edition（Windows クライアントホストおよび Realms）の純正ハードコア環境（チート無効設定）で稼働する監視・監査・高速追放アドオン（Behavior Pack + Resource Pack / `.mcaddon`）の現行最新マスター仕様書である。  
過去の改訂履歴や差分指示は Git 履歴で管理し、本ファイル 1 本を常に最新仕様（Single Source of Truth）として維持する。

* **現行バージョン**: `v1.0.3`（`[1, 0, 3]`）
* **対応エンジンバージョン**: Minecraft Bedrock Edition `26.71`（`min_engine_version: [1, 26, 71]`）

---

## 1. システム前提・技術制約（厳守事項）

### 1.1 稼働環境・運用前提
* **対象環境**: 統合版クライアント（ローカルマルチ）および Realms
* **ゲームモード**: 純正ハードコアモード固定（チート無効設定）
* **外部バックアップ**: Realms 標準のクラウド自動バックアップ（約30分周期）を運用側で併用する前提とし、アドオン内での空間復元（`StructureManager`）や所持品バックアップは実装しない。
* **透過（X-Ray）対策**: ワールド設定および Realms 設定にて「参加するにはリソースパックの同意が必要（Require players to accept resource packs to join）」を有効化し、本アドオンの RP を強制適用することで参加者側の任意リソースパックを無効化する。

### 1.2 実装言語・依存関係制約
* **ランタイム依存ゼロ**: サードパーティ製の npm パッケージやバンドラ（webpack / esbuild 等）は一切使用しない。統合版内蔵の QuickJS エンジンが直接解釈できる Pure ES2020 Modules（`.js` + JSDoc 型注釈）のみで実装する。
* **安定版（Stable V2）API 限定**:
  * `@minecraft/server`: **`"2.12.0"`**（Stable V2）
  * `@minecraft/server-ui`: **`"2.4.0"`**（Stable V2）
  * ベータ API（実験的機能トグルを要するもの）および BDS 専用モジュール（`@minecraft/server-net`, `@minecraft/server-admin`）は使用しない。
  * **カスタムコマンド制限**: 一般プレイヤー向け監査ログ直接閲覧用の **`/log`（`hc_guard:log`）** のみ、Stable API（`system.beforeEvents.startup` 内の `customCommandRegistry.registerCommand`、`CommandPermissionLevel.Any`、`cheatsRequired: false`）で登録する。その他の管理操作用スラッシュコマンドは追加しない。
* **Script API V2 準拠ルール**:
  * 初期化完了イベントは `world.afterEvents.worldLoad` を使用する（V1 の `worldInitialize` は廃止）。
  * エンティティ有効性確認はプロパティ `entity.isValid` を使用する（V1 の `entity.isValid()` メソッドは廃止）。
  * コマンド実行は `dimension.runCommand(...)` を使用する（V1 の `runCommandAsync` は廃止）。
  * `GameMode` は PascalCase の `GameMode.Spectator` を優先参照する（互換フォールバック付き）。
  * `ModalFormData` の初期値指定はオプションオブジェクト形式（`{ defaultValueIndex }` / `{ defaultValue }`）を使用する。
* **JSON UI 改変の禁止**: 本体アップデート時の画面破損を防ぐため、`hud_screen.json` 等の既存 JSON UI 改変は行わない。常時表示は Scoreboard サイドバーとカスタムフォント（`glyph_E1.png`）で実装し、操作画面はすべて `@minecraft/server-ui` で構築する。
* **QuickJS 環境の注意点**: Node.js 固有の `Buffer` やブラウザ固有 API は存在しない。`TextEncoder` も環境差を避けるため使用せず、UTF-8 バイト長計算は純粋な JavaScript の文字コード計算関数（`utf8.js`）で実装する。
* **文字コード制約**: JSON および `.lang` ファイルは **UTF-8（BOM なし）** で保存する。

---

## 2. ディレクトリ構成

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes
├── dist/
│   ├── hardcore_guard_vX.Y.Z.mcaddon  # ビルド済みパッケージ（Git管理外 / Releases配布用）
│   └── manual_test.html               # ブラウザ上で使える手動確認テストチェックシート
├── specs/
│   └── HARDCORE_GUARD_SPEC.md         # 現行最新マスター仕様書（1本化）
├── hardcore_guard_bp/                 # Behavior Pack（動作パック）
│   ├── manifest.json
│   ├── pack_icon.png                  # 64x64 RGBA PNG
│   ├── items/
│   │   └── op_terminal.json           # 管理者端末アイテム定義 (hc_guard:op_terminal)
│   └── scripts/
│       ├── main.js                    # エントリポイント・/log登録・イベント購読・定期Tick制御
│       ├── config.js                  # 定数・監視対象・コマンド名・アイコンパス定義
│       ├── ja_dict.js                 # 全アイテム・ブロック・ディメンション・死因・エンティティ日本語辞書
│       ├── utf8.js                    # QuickJS用 UTF-8 バイト長計算・文字列分割ユーティリティ
│       ├── storage.js                 # DynamicProperties 分割保存・15スロット循環監査ログ
│       ├── permissions.js             # 最高管理者自動登録・副管理者管理・権限判定
│       ├── sidebar.js                 # 右上サイドバー（ドクロ死者数・Tier1所持数）更新
│       ├── monitor.js                 # 所持数差分走査・使用設置検知・コンテナ差分追跡
│       ├── ban_death.js               # 死亡記録・手動追放実行・永久追放自動追放・ID紐付け
│       ├── terminal.js                # 管理者端末配布・ロック付与・2段階起動・UserBusyリトライ
│       └── ui/
│           ├── main_menu.js           # 管理者メインメニュー・副管理者管理画面
│           ├── emergency_kick.js      # 緊急一括追放画面 (ModalFormData)
│           ├── player_inspect.js      # 参加者一覧・インベントリ持ち物検査画面 (ActionFormData)
│           ├── ban_manage.js          # 追放済み一覧・永久追放解除・コピペ引き継ぎ画面
│           ├── audit_search.js        # 監査ログ絞り込み検索・結果画面（standaloneモード対応）
│           └── death_list.js          # 戦没者一覧・ドクロ死者数カウント除外切替画面
├── hardcore_guard_rp/                 # Resource Pack（リソースパック）
│   ├── manifest.json
│   ├── pack_icon.png                  # 64x64 RGBA PNG
│   ├── font/
│   │   └── glyph_E1.png               # 256x256 RGBA PNG (16x16グリッドの独自アイコンフォント)
│   ├── textures/
│   │   ├── item_texture.json          # hc_op_terminal テクスチャマッピング
│   │   └── items/
│   │       └── op_terminal.png        # 16x16 RGBA PNG (管理者端末アイコン)
│   └── texts/
│       ├── languages.json
│       ├── ja_JP.lang                 # BOM なし UTF-8
│       └── en_US.lang                 # BOM なし UTF-8
└── tools/
    └── build_mcaddon.ps1              # 検証（PNG/JSON/バージョン/表示名/BOM/ESModule）& .mcaddon 生成
```

---

## 3. マニフェスト・アイテム・RPアセット仕様

### 3.1 `manifest.json`（BP / RP 共通要件・固定 UUID）
既存ワールドで同一パックのアップデートとして認識させるため、以下の固定 UUID は **一切変更しない**。

| パック / 要素 | UUID（不変） |
| :--- | :--- |
| BP `header` | `8c4f9b2a-3d1e-4a7c-9e5b-1f2a3c4d5e6f` |
| BP `modules[0]` (`data`) | `2a3b4c5d-6e7f-4819-8a2b-3c4d5e6f7a8b` |
| BP `modules[1]` (`script`) | `5d6e7f8a-9b0c-4d1e-8f2a-4b5c6d7e8f9a` |
| RP `header` | `f1e2d3c4-b5a6-4987-9c8b-7a6f5e4d3c2b` |
| RP `modules[0]` (`resources`) | `a9b8c7d6-e5f4-4321-8765-4321fedcba98` |

* `format_version`: `2`
* `min_engine_version`: `[1, 26, 71]`
* `version`: BP/RP の `header.version`・全 `modules[].version`・パック間 UUID `dependencies[].version` をすべて **`[1, 0, 3]`** に同期する。
* BP `dependencies` のスクリプトモジュール:
  * `@minecraft/server`: `"2.12.0"`
  * `@minecraft/server-ui`: `"2.4.0"`
* パック表示名（バージョン併記）:
  * BP `header.name`: **`ハードコア荒らし対策 v1.0.3 (動作パック)`**
  * RP `header.name` および `texts/ja_JP.lang` の `pack.name`: **`ハードコア荒らし対策 v1.0.3 (リソースパック)`**
  * `texts/en_US.lang` の `pack.name`: **`Hardcore Anti-Grief v1.0.3 (RP)`**

### 3.2 管理者端末カスタムアイテム（`hardcore_guard_bp/items/op_terminal.json`）
* 識別子: `hc_guard:op_terminal`
* コンポーネント要件:
  * `minecraft:max_stack_size`: `1`
  * `minecraft:glint`: `true`
  * `minecraft:icon`: `"hc_op_terminal"`
  * `minecraft:display_name`: `{ "value": "item.hc_guard:op_terminal.name" }`（表示名: `§b§l管理者端末§r`）
  * `minecraft:allow_off_hand`: `false`
* スクリプト側で生成・配布する際、`itemStack.lockMode = ItemLockMode.inventory`（ドロップ・チェスト移動・クラフト不可）および `itemStack.keepOnDeath = true` を設定する。

### 3.3 カスタムフォント（`hardcore_guard_rp/font/glyph_E1.png`）
* 画像仕様: `256 × 256` ピクセル、RGBA 32bit PNG。16行16列のグリッド（1セルあたり `16 × 16` ピクセル）。余白ピクセルは完全透過（Alpha = `0`）。
* グリフ割り当て（Unicode Private Use Area `U+E100`〜`U+E106`）:
  * `\uE100` (Row 0, Col 0): ドクロアイコン（累計死者数）
  * `\uE101` (Row 0, Col 1): マグマバケツアイコン
  * `\uE102` (Row 0, Col 2): TNT アイコン
  * `\uE103` (Row 0, Col 3): TNT付きトロッコアイコン
  * `\uE104` (Row 0, Col 4): エンドクリスタルアイコン
  * `\uE105` (Row 0, Col 5): リスポーンアンカーアイコン
  * `\uE106` (Row 0, Col 6): 警告マークアイコン（チャット通知頭出し用）

### 3.4 インベントリ検査UI用 テクスチャパス対応表
`config.js` に RP テクスチャパス定義を持たせ、未登録の一般アイテムは `"textures/items/book_normal"` にフォールバックする。

* `minecraft:lava_bucket` : `"textures/items/bucket_lava"`
* `minecraft:tnt` : `"textures/blocks/tnt_side"`
* `minecraft:tnt_minecart` : `"textures/items/minecart_tnt"`
* `minecraft:end_crystal` : `"textures/items/end_crystal"`
* `minecraft:respawn_anchor` : `"textures/blocks/respawn_anchor_top"`
* `minecraft:dispenser` : `"textures/blocks/dispenser_front_horizontal"`
* `minecraft:flint_and_steel` : `"textures/items/flint_and_steel"`
* `minecraft:fire_charge` : `"textures/items/fireball"`
* `minecraft:powder_snow_bucket` : `"textures/items/bucket_powder_snow"`
* `minecraft:wither_skeleton_skull` : `"textures/items/skull_wither"`
* `hc_guard:op_terminal` : `"textures/items/op_terminal"`

---

## 4. データ永続化設計（`DynamicProperties`）

統合版の `world.setDynamicProperty` の上限（1キーあたり 32,767 UTF-8 バイト）に対し、安全マージンを取って 1 スロット最大 `28,000` UTF-8 バイト以下で分割・循環保存する。

1. `hc:primary_op` (`string`): 初回入室者の `player.id`（以降変更不可）。
2. `hc:sub_ops` (`string` - JSON配列): `Array<{ id: string, gamertag: string, addedAt: number }>`
3. `hc:deaths` / `hc:deaths_0..3`: ユニーク死亡記録。`excluded: true` はドクロ死者数から除外。
4. `hc:bans_meta` / `hc:bans_0..4`: 追放履歴および永久追放リスト（コピペ引き継ぎ時は `playerId: null, legacyId: "<旧ID>", permanent: true`）。
5. `hc:audit_meta` / `hc:audit_0..14`: 15スロット循環リングバッファ（監査ログ）。短縮キー `seq`, `ts`, `cat` (`OBTAIN | USE | PLACE | DISP_OPEN | CONT_DIFF | DEATH | KICK`), `pName`, `pId`, `dim`, `x`, `y`, `z`, `detail`。

---

## 5. 機能詳細仕様

### 5.1 権限階層と保護ルール
* **最高管理者（Primary OP）**: 初回入室者。全機能を利用可能。いかなる場合も追放対象から除外される。
* **副管理者（Sub-OP / 協力者）**: 最高管理者が UI から任命したプレイヤー。管理者端末の所持、持ち物検査、監査ログ閲覧、緊急一括追放（単発・永久追放登録）を実行可能。
* **最高管理者限定操作**: 副管理者の追加・解任、永久追放の解除、追放リストのテキスト取り込み、戦没者カウント除外設定。
* **一般プレイヤー**: 管理者端末や管理メニューは利用不可。`/log`（`hc_guard:log`）コマンドからの監査ログ閲覧（スタンドアロンモード）のみ許可される。

### 5.2 右上サイドバー常時表示（`sidebar.js`）
* スコアボード Objective ID: `"hc_status"` を `DisplaySlotId.Sidebar`（`ObjectiveSortOrder.Descending`）に表示。
* 最上段ヘッダ（Objective `displayName`）: `"\uE100 死者 : " + activeDeathCount`
* 一覧行（オンライン生存プレイヤー全員のインベントリ 36 枠＋オフハンドの Tier 1 合計数）:
  1. `"\uE101 マグマ"` (`minecraft:lava_bucket`)
  2. `"\uE102 火薬箱"` (`minecraft:tnt`)
  3. `"\uE103 火薬車"` (`minecraft:tnt_minecart`)
  4. `"\uE104 結晶"` (`minecraft:end_crystal`)
  5. `"\uE105 アンカー"` (`minecraft:respawn_anchor`)

### 5.3 危険物・ディスペンサー監視と即時通知（`monitor.js`）
* **Tier 1（所持増加・使用・設置）**: `lava_bucket`, `tnt`, `tnt_minecart`, `end_crystal`, `respawn_anchor`
* **Tier 2（使用・設置、ディスペンサーは開操作も記録）**: `dispenser`, `flint_and_steel`, `fire_charge`, `powder_snow_bucket`, `wither_skeleton_skull`
* **インベントリ差分走査（10 Tick 周期）**: 入室時に初期スナップショットを記録し、以降の増加（`current > prev`）を `OBTAIN` として全体通知・監査ログ記録。
* **使用・設置検知（5 Tick デバウンス）**: `beforeEvents.playerInteractWithBlock`（`isFirstEvent === true`）、`afterEvents.playerPlaceBlock`、`beforeEvents.playerInteractWithEntity` を併用。
* **コンテナ差分追跡（`DISP_OPEN` / `CONT_DIFF`）**: `afterEvents.playerInteractWithBlock` でセッション登録し、10 Tick 周期で距離 8 ブロック以上離脱・別コンテナ操作・切断・静止確定時に差分を日本語アイテム名（`ja_dict.js`）で監査ログへ記録する。

### 5.4 ハードコア死亡処理・追放・永久追放（`ban_death.js`）
* `world.afterEvents.entityDie`（`minecraft:player`）で日本語死因付きの戦没報告・監査ログ（`DEATH`）・戦没者リスト記録・ドクロ数更新を実施。
* `dimension.runCommand('kick "<name>" 管理者により追放されました')` を実行（V2 で `runCommandAsync` を廃止）。
* 入室時（`initialSpawn === true`）および 20 Tick 周期チェックで `permanent === true` の対象を照合し、`playerId` 一致（名前変更逃げ対策）または引き継ぎ後の初回名前一致（新ワールド `player.id` 自動紐付け）で即時自動追放する。

### 5.5 全プレイヤー向け監査ログ直接表示コマンド（`/log`）
* **登録 API**: `system.beforeEvents.startup` 内の `event.customCommandRegistry.registerCommand`（`main.js`）。
* **コマンド定義**:
  * `name`: `"hc_guard:log"`（ゲーム内チャットでは短縮 `/log` とフル `/hc_guard:log` の両方で実行・タブ補完可能）
  * `description`: `"監査ログ検索・履歴画面を表示します"`
  * `permissionLevel`: `CommandPermissionLevel.Any`
  * `cheatsRequired`: `false`
* **実行制御**:
  * `origin.sourceEntity` がプレイヤー以外の場合は `CustomCommandStatus.Failure` を返す。
  * コールバック内では直接 UI を開かず、`system.run(() => openAuditSearchMenu(player, { standalone: true }))` で次ティックへ逃がして起動する。
  * チャットウィンドウ閉鎖待ちの `FormCancelationReason.UserBusy` に対して、`2 tick` 間隔 × 最大 `20` 回自動リトライする（`showFormWithRetry(player, form, 20, 2)`）。

---

## 6. 管理者端末と管理UI仕様（`terminal.js` / `ui/*.js`）

### 6.1 自動配布と2段階起動
* 最高管理者・副管理者に対し、入室時および 40 Tick 周期で `hc_guard:op_terminal` を自動配布（解任時は自動回収）。
* `beforeEvents.itemUse` / `beforeEvents.playerInteractWithBlock`（10 Tick デバウンス）で検知し、通常使用はメインメニュー、スニーク使用は緊急一括追放画面を直接開く。
* 管理者メニューからの通常フォーム表示は `FormCancelationReason.UserBusy` 発生時に `5 tick` 間隔 × 最大 `10` 回リトライする。

### 6.2 各ウィンドウ仕様と権限ガード
* **二重権限ガード（フェイルセーフ）**: 管理者専用画面（`main_menu.js`, `emergency_kick.js`, `player_inspect.js`, `ban_manage.js`, `death_list.js`）は、**フォーム表示前** と **フォーム応答直後** の双方で `isOp`（最高管理者限定機能は `isPrimaryOp`）を検証し、権限がなければ即 `return` する。
* **管理者メインメニュー（`main_menu.js`）**: 緊急一括追放 / 参加者一覧・持ち物検査 / 追放済み一覧・永久追放引き継ぎ / 監査ログ検索（`{ standalone: false }`） / 戦没者一覧 / 副管理者管理（最高管理者のみ）。
* **緊急一括追放（`emergency_kick.js`）**: 永久追放トグル＋最高管理者を除く全オンラインプレイヤーのスイッチ一括追放。
* **参加者一覧・持ち物検査（`player_inspect.js`）**: 危険物所持者ソート一覧 → 個別持ち物（全アイテム日本語表示・アイコン付き）＋1クリック単発／永久追放。
* **追放済み一覧・永久追放引き継ぎ（`ban_manage.js`）**: 履歴一覧＋`ModalFormData` の `textField` 初期値によるコピー出力＆貼り付け取り込み＋最高管理者限定の個別編集・解除。
* **監査ログ検索・結果（`audit_search.js`）**:
  * オプション引数 `{ standalone = false }` を持ち、別名 `openAuditLogMenu` も export する。
  * **検索条件画面（`ModalFormData`）**: キャンセル時、`standalone: true` なら何も開かず終了、`standalone: false` なら管理者メインメニューへ戻る。
  * **検索結果画面（`ActionFormData`）**: 新しい順最大 100 項目を表示。「再検索」は `standalone` 状態を維持して再検索画面へ遷移する。下部ボタンは `standalone: true` 時は **「閉じる」**（押下時はどこにも遷移せず終了）、`standalone: false` 時は **「§7≪ メインメニューへ戻る」** とする。
* **戦没者一覧（`death_list.js`）**: 死亡記録一覧と、最高管理者によるドクロ数カウント除外／対象の即時切替。

---

## 7. ビルド・静的検証仕様（`tools/build_mcaddon.ps1`）

PowerShell で `tools/build_mcaddon.ps1` を実行すると以下を検証し、問題なければ `dist/hardcore_guard_v<X.Y.Z>.mcaddon` を生成する（別バージョンの過去ビルドは保持し、同一バージョンのみ上書きする）。

1. **PNG バイナリヘッダ検証**: `pack_icon.png`（64×64）、`op_terminal.png`（16×16）、`glyph_E1.png`（256×256）のシグネチャ・解像度・32bit RGBA 形式。
2. **JSON・バージョン・表示名・BOM 検証**:
   * 全必須 JSON ファイルの構文検証。
   * BP/RP の `header.version`・全 `modules[].version`・パック間 UUID `dependencies[].version` が完全一致していること。
   * BP/RP の `header.name` および `ja_JP.lang` / `en_US.lang` の `pack.name` に `v<X.Y.Z>` が含まれていること。
   * `ja_JP.lang` / `en_US.lang` 先頭に UTF-8 BOM が混入していないこと。
3. **ES Module 検証**: 全 `.js` ファイルの相対 `import` の `.js` 拡張子およびファイル存在確認。
4. **パッケージ生成**: `hardcore_guard_bp` と `hardcore_guard_rp` を ZIP 化し、`dist/hardcore_guard_v<X.Y.Z>.mcaddon` へ出力。

---

## 8. 改訂履歴

* **v1.0.3**:
  * Bedrock Edition `v26.71`（`min_engine_version: [1, 26, 71]`）対応、`@minecraft/server: "2.12.0"`・`@minecraft/server-ui: "2.4.0"`（Stable V2 API）へ移行。
  * V2 破壊的変更への対応（`worldLoad`, `isValid` プロパティ, `runCommand`, `GameMode.Spectator`, `ModalFormData` オプション引数化）。
  * BP/RP パック表示名に `v1.0.3` を併記（固定 UUID 維持）。
  * 全プレイヤー向け監査ログ閲覧カスタムコマンド `/log`（`hc_guard:log`, チートOFF対応, `UserBusy` 2 tick × 20回リトライ, `standalone: true` モードで OP メニュー遷移完全遮断）を追加。
  * 全 OP 専用画面へ応答後の二重権限ガードを追加。
  * ビルド出力先を `dist/hardcore_guard_vX.Y.Z.mcaddon` へ変更し、バージョン整合性・表示名・`.lang` BOM 非混入チェックを追加。
  * 仕様書を `specs/HARDCORE_GUARD_SPEC.md` 1本に統合（`v1_0_3.md` / `指示書.md` を削除）。
* **v1.0.0〜v1.0.2**:
  * 初期実装、全アイテム・ブロック・ディメンション・死因の日本語辞書（`ja_dict.js`）導入、サイドバー独自フォントサイズ調整、手動テストシート作成。
