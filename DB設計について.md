# シフト作成エージェント DB定義書

## 1. 目的

本ドキュメントは，シフト作成エージェントのアプリ開発において，現時点で決定しているDB設計方針を整理するための定義書である．

本システムでは，メンバー，タスク，参加可否，制約，リソース，シフト生成結果を構造化して管理し，シフト生成・検証・再生成・履歴管理を行う．

前年シフト表では，個人別の15分刻みシフト，局・部門・学年・新入生フラグ，タスク名，指揮官・サポート，授業・他団体などの不可情報，軽トラ・支援課トラック・TAトラックなどのリソースが混在していた．そのため，本システムでは表示用の横長表とは別に，内部データを正規化された縦持ち形式で管理する．

---

## 2. DB選定方針

### 2.1 採用方針

現時点では，DBとして **RDB（PostgreSQL想定）** を採用する方針とする．

### 2.2 RDBを採用する理由

シフト作成では，以下のようにデータ間の関係が強い．

- メンバーと所属局・部門の関係
- メンバーと参加可否の関係
- タスクと必要役割・必要人数の関係
- タスクと必要リソースの関係
- 割当結果とメンバー・タスク・生成runの関係
- シフト生成結果と検証結果の関係
- ロック済み割当と再生成対象の関係

また，以下のような整合性確認が頻繁に発生する．

- 同じ人が同時刻に複数タスクへ入っていないか
- 不可時間に割当されていないか
- タスクごとの必要人数を満たしているか
- 指揮官が必要なタスクに指揮官が配置されているか
- 軽トラなどのリソースが同時刻に重複使用されていないか
- 前回生成結果と今回生成結果にどのような差分があるか

これらは，リレーショナルな参照・結合・集計が中心となるため，RDBが適している．

### 2.3 JSONBの併用方針

ただし，以下の情報は仕様変更が起きやすいため，PostgreSQLのJSONBカラムとして柔軟に保持する．

- LLMが生成したルール案
- Solverに渡した入力スナップショット
- Solverの設定
- Validation結果の詳細
- Explanation Agentによる説明文
- 将来的に変更されうる制約パラメータ

つまり，基本方針は以下とする．

```text
関係性が強い中核データ → RDBのテーブルで管理
柔軟性が必要な補助データ → JSONBで管理
```

---

## 3. 設計原則

### 3.1 内部データは縦持ちで管理する

前年シフト表のような横長形式は，人間が確認するには適しているが，プログラムでの制約検証や再生成には向かない．

そのため，内部では以下の形式を基本とする．

```text
誰が / いつから / いつまで / どのタスクに / どの役割で入るか
```

### 3.2 表示用データと内部データを分離する

- 内部データ：assignmentsテーブルで縦持ち管理
- 表示データ：個人別シフト表，タスク別シフト表，Google Sheets出力などに変換

### 3.3 時間はslot化して扱う

シフト生成・検証時には，日時を整数スロットに変換する．

例：

```text
6:00  → slot 0
6:15  → slot 1
6:30  → slot 2
...
22:00 → slot 64
```

DBには，表示・検索用に `start_time`, `end_time` を持たせ，Solver用に `start_slot`, `end_slot` も保持する．

### 3.4 生成履歴をrun単位で管理する

シフトは一度で完成するものではなく，生成・検証・修正・再生成を繰り返す．

そのため，すべての割当結果は `schedule_runs` に紐づける．

### 3.5 人間の修正をロックできるようにする

人間が確定した割当は `is_locked = true` として保存し，再生成時に動かさない．

---

## 4. エンティティ一覧

| テーブル名 | 役割 |
|---|---|
| bureaus | 局マスタ |
| departments | 部門マスタ |
| members | メンバー基本情報 |
| member_skills | メンバーのスキル情報 |
| availability | メンバーの参加可否・不可時間 |
| locations | 場所マスタ |
| resources | 車両・場所・物品などのリソース |
| tasks | タスク本体 |
| task_requirements | タスクごとの必要役割・必要人数 |
| resource_requirements | タスクに必要なリソース |
| constraints | 制約ルール |
| schedule_runs | シフト生成run |
| assignments | シフト割当結果 |
| resource_bookings | リソース使用割当 |
| validation_results | 検証結果 |
| validation_violations | 検証で見つかった違反詳細 |
| audit_logs | 操作履歴 |

---

## 5. テーブル定義

## 5.1 bureaus

局情報を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| bureau_id | UUID | Yes | 局ID |
| name | VARCHAR(100) | Yes | 局名 |
| description | TEXT | No | 説明 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 例

```json
{
  "bureau_id": "uuid",
  "name": "総務局",
  "description": "設営・物品・会場管理などを担当"
}
```

---

## 5.2 departments

部門情報を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| department_id | UUID | Yes | 部門ID |
| bureau_id | UUID | No | 所属局ID |
| name | VARCHAR(100) | Yes | 部門名 |
| description | TEXT | No | 説明 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `departments.bureau_id` → `bureaus.bureau_id`

---

## 5.3 members

メンバーの基本情報を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| member_id | UUID | Yes | メンバーID |
| display_name | VARCHAR(100) | Yes | 表示名 |
| bureau_id | UUID | No | 所属局ID |
| department_id | UUID | No | 所属部門ID |
| grade | VARCHAR(20) | No | 学年．例：B1，B2，B3，B4，M1 |
| is_newcomer | BOOLEAN | Yes | 新入生フラグ |
| role_title | VARCHAR(100) | No | 局長，副局長，部門長など |
| can_lead | BOOLEAN | Yes | 指揮官可否 |
| can_drive | BOOLEAN | Yes | 運転可否 |
| active | BOOLEAN | Yes | 有効なメンバーか |
| notes | TEXT | No | 備考 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `members.bureau_id` → `bureaus.bureau_id`
- `members.department_id` → `departments.department_id`

### 備考

実データでは本名を扱う可能性があるため，ダミーデータ生成時は `dummy_001` のような仮名を使用する．

---

## 5.4 member_skills

メンバーが持つスキルを管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| member_skill_id | UUID | Yes | メンバースキルID |
| member_id | UUID | Yes | メンバーID |
| skill_code | VARCHAR(100) | Yes | スキルコード |
| skill_level | INTEGER | No | スキルレベル．1〜5など |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### skill_code例

| skill_code | 意味 |
|---|---|
| leader | 指揮官可能 |
| electrical | 配線・電力作業 |
| logistics | 物品移動 |
| tent_setup | テント設営 |
| truck_driver | トラック運転 |
| goods_management | 物品管理 |
| newcomer_support | 新入生サポート |

### 主なリレーション

- `member_skills.member_id` → `members.member_id`

---

## 5.5 availability

メンバーの参加可否・不可時間を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| availability_id | UUID | Yes | 参加可否ID |
| member_id | UUID | Yes | メンバーID |
| event_date | DATE | Yes | 対象日 |
| start_time | TIMESTAMP | Yes | 開始日時 |
| end_time | TIMESTAMP | Yes | 終了日時 |
| start_slot | INTEGER | Yes | 開始slot |
| end_slot | INTEGER | Yes | 終了slot |
| status | VARCHAR(30) | Yes | available / unavailable / maybe / unknown |
| reason | VARCHAR(255) | No | 授業，他団体，インターン可能性など |
| priority | VARCHAR(30) | Yes | hard / soft |
| source | VARCHAR(50) | No | form / import / manual など |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### status定義

| status | 意味 | 割当可否 |
|---|---|---|
| available | 参加可能 | 原則可 |
| unavailable | 不可 | 不可 |
| maybe | 要確認 | 原則避ける |
| unknown | 希望未取得 | 原則避ける |

### 注意

22:00以降など希望取得範囲外の時間は，`available` ではなく `unknown` として扱う．

### 主なリレーション

- `availability.member_id` → `members.member_id`

---

## 5.6 locations

作業場所を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| location_id | UUID | Yes | 場所ID |
| name | VARCHAR(100) | Yes | 場所名 |
| location_type | VARCHAR(50) | No | 倉庫，作業場所，受取場所など |
| description | TEXT | No | 説明 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 例

- 体育館
- 24下倉庫
- 講義棟
- SECOMホール
- 支援課
- 入試課

---

## 5.7 resources

車両・部屋・機材など，人以外のリソースを管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| resource_id | UUID | Yes | リソースID |
| name | VARCHAR(100) | Yes | リソース名 |
| resource_type | VARCHAR(50) | Yes | vehicle / room / equipment / key / item |
| capacity | INTEGER | No | 同時利用可能数．通常は1 |
| location_id | UUID | No | 通常保管場所・利用場所 |
| available_from | TIMESTAMP | No | 利用可能開始日時 |
| available_to | TIMESTAMP | No | 利用可能終了日時 |
| notes | TEXT | No | 備考 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 例

- 軽トラック1
- 軽トラック2
- 支援課トラック
- TAトラック
- 体育館
- 鍵

### 主なリレーション

- `resources.location_id` → `locations.location_id`

---

## 5.8 tasks

シフト作成対象となるタスク本体を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| task_id | UUID | Yes | タスクID |
| name | VARCHAR(200) | Yes | タスク名 |
| category | VARCHAR(100) | No | 設営，物品移動，配線，受付など |
| event_date | DATE | Yes | 実施日 |
| start_time | TIMESTAMP | Yes | 開始日時 |
| end_time | TIMESTAMP | Yes | 終了日時 |
| start_slot | INTEGER | Yes | 開始slot |
| end_slot | INTEGER | Yes | 終了slot |
| location_id | UUID | No | 実施場所 |
| is_fixed_time | BOOLEAN | Yes | 時間固定か |
| can_split | BOOLEAN | Yes | 途中交代可能か |
| priority | VARCHAR(30) | Yes | high / medium / low |
| description | TEXT | No | 作業説明 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 例

- 鍵・支援課物品借用
- テント借用
- テント受取・体育館内設置
- 24下倉庫物品移動
- 講義棟内物品移動
- 配線
- 参団本部設営
- 国際本部設営
- パーテシール貼り

### 主なリレーション

- `tasks.location_id` → `locations.location_id`

---

## 5.9 task_requirements

タスクごとの必要役割・必要人数・必要条件を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| requirement_id | UUID | Yes | 要件ID |
| task_id | UUID | Yes | タスクID |
| role_code | VARCHAR(100) | Yes | leader / support / driver など |
| required_count | INTEGER | Yes | 必要人数 |
| min_grade | VARCHAR(20) | No | 最低学年 |
| allow_newcomer | BOOLEAN | Yes | 新入生を許可するか |
| required_skills_json | JSONB | No | 必須スキル配列 |
| preferred_skills_json | JSONB | No | 推奨スキル配列 |
| preferred_department_id | UUID | No | 推奨部門 |
| notes | TEXT | No | 備考 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `task_requirements.task_id` → `tasks.task_id`
- `task_requirements.preferred_department_id` → `departments.department_id`

### 例

```json
{
  "task": "配線",
  "role_code": "leader",
  "required_count": 1,
  "min_grade": "B3",
  "allow_newcomer": false,
  "required_skills_json": ["leader", "electrical"]
}
```

---

## 5.10 resource_requirements

タスクに必要なリソースを管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| resource_requirement_id | UUID | Yes | リソース要件ID |
| task_id | UUID | Yes | タスクID |
| resource_type | VARCHAR(50) | Yes | vehicle / room / equipment など |
| resource_id | UUID | No | 特定リソースを指定する場合 |
| required_count | INTEGER | Yes | 必要数 |
| notes | TEXT | No | 備考 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `resource_requirements.task_id` → `tasks.task_id`
- `resource_requirements.resource_id` → `resources.resource_id`

### 備考

`resource_id` がNULLの場合は，「軽トラが1台必要」のような種別指定とする．

---

## 5.11 constraints

制約ルールを管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| constraint_id | UUID | Yes | 制約ID |
| name | VARCHAR(200) | Yes | 制約名 |
| constraint_type | VARCHAR(100) | Yes | no_overlap / respect_availability など |
| strength | VARCHAR(30) | Yes | hard / soft |
| enabled | BOOLEAN | Yes | 有効か |
| params_json | JSONB | No | 制約パラメータ |
| description | TEXT | No | 説明 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### constraint_type例

| constraint_type | 意味 |
|---|---|
| no_member_overlap | 同じ人の同時刻重複禁止 |
| respect_availability | 不可時間への割当禁止 |
| meet_required_count | 必要人数充足 |
| require_leader | 指揮官必須 |
| avoid_unknown_time | unknown時間への割当回避 |
| no_resource_overlap | リソース重複禁止 |
| max_continuous_work | 最大連続勤務時間 |
| balance_workload | 負担平準化 |
| avoid_newcomer_only | 新入生のみの配置回避 |

---

## 5.12 schedule_runs

シフト生成の実行単位を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| run_id | UUID | Yes | 生成run ID |
| name | VARCHAR(200) | No | run名 |
| status | VARCHAR(50) | Yes | pending / running / success / failed / invalid |
| target_start_date | DATE | No | 対象開始日 |
| target_end_date | DATE | No | 対象終了日 |
| solver_type | VARCHAR(100) | No | 使用Solver |
| solver_version | VARCHAR(100) | No | Solverバージョン |
| input_hash | VARCHAR(255) | No | 入力データのハッシュ |
| objective_score | INTEGER | No | 目的関数スコア |
| input_snapshot_json | JSONB | No | Solver入力スナップショット |
| solver_config_json | JSONB | No | Solver設定 |
| explanation_json | JSONB | No | LLMによる説明 |
| created_by | VARCHAR(100) | No | 作成者 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### status定義

| status | 意味 |
|---|---|
| pending | 生成待ち |
| running | 生成中 |
| success | 生成成功 |
| failed | 生成失敗 |
| invalid | 生成されたが検証NG |

---

## 5.13 assignments

メンバーのタスク割当結果を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| assignment_id | UUID | Yes | 割当ID |
| run_id | UUID | Yes | 生成run ID |
| task_id | UUID | Yes | タスクID |
| requirement_id | UUID | No | 対応するタスク要件ID |
| member_id | UUID | Yes | メンバーID |
| role_code | VARCHAR(100) | Yes | leader / support / driver など |
| start_time | TIMESTAMP | Yes | 開始日時 |
| end_time | TIMESTAMP | Yes | 終了日時 |
| start_slot | INTEGER | Yes | 開始slot |
| end_slot | INTEGER | Yes | 終了slot |
| source | VARCHAR(50) | Yes | optimizer / manual / imported |
| is_locked | BOOLEAN | Yes | 再生成時に固定するか |
| notes | TEXT | No | 備考 |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `assignments.run_id` → `schedule_runs.run_id`
- `assignments.task_id` → `tasks.task_id`
- `assignments.requirement_id` → `task_requirements.requirement_id`
- `assignments.member_id` → `members.member_id`

---

## 5.14 resource_bookings

リソースの利用割当を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| resource_booking_id | UUID | Yes | リソース予約ID |
| run_id | UUID | Yes | 生成run ID |
| task_id | UUID | Yes | タスクID |
| resource_id | UUID | Yes | リソースID |
| start_time | TIMESTAMP | Yes | 開始日時 |
| end_time | TIMESTAMP | Yes | 終了日時 |
| start_slot | INTEGER | Yes | 開始slot |
| end_slot | INTEGER | Yes | 終了slot |
| is_locked | BOOLEAN | Yes | 固定するか |
| created_at | TIMESTAMP | Yes | 作成日時 |
| updated_at | TIMESTAMP | Yes | 更新日時 |

### 主なリレーション

- `resource_bookings.run_id` → `schedule_runs.run_id`
- `resource_bookings.task_id` → `tasks.task_id`
- `resource_bookings.resource_id` → `resources.resource_id`

---

## 5.15 validation_results

シフト生成結果の検証結果を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| validation_result_id | UUID | Yes | 検証結果ID |
| run_id | UUID | Yes | 生成run ID |
| is_valid | BOOLEAN | Yes | 検証OKか |
| violation_count | INTEGER | Yes | 違反数 |
| warning_count | INTEGER | Yes | 警告数 |
| summary_json | JSONB | No | 検証サマリ |
| created_at | TIMESTAMP | Yes | 作成日時 |

### 主なリレーション

- `validation_results.run_id` → `schedule_runs.run_id`

---

## 5.16 validation_violations

検証で見つかった違反・警告の詳細を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| violation_id | UUID | Yes | 違反ID |
| validation_result_id | UUID | Yes | 検証結果ID |
| severity | VARCHAR(30) | Yes | error / warning / info |
| violation_type | VARCHAR(100) | Yes | member_overlap など |
| message | TEXT | Yes | 表示用メッセージ |
| member_id | UUID | No | 関連メンバーID |
| task_id | UUID | No | 関連タスクID |
| resource_id | UUID | No | 関連リソースID |
| start_time | TIMESTAMP | No | 関連開始日時 |
| end_time | TIMESTAMP | No | 関連終了日時 |
| details_json | JSONB | No | 詳細情報 |
| created_at | TIMESTAMP | Yes | 作成日時 |

### 主なリレーション

- `validation_violations.validation_result_id` → `validation_results.validation_result_id`
- `validation_violations.member_id` → `members.member_id`
- `validation_violations.task_id` → `tasks.task_id`
- `validation_violations.resource_id` → `resources.resource_id`

---

## 5.17 audit_logs

操作履歴を管理する．

| カラム名 | 型 | 必須 | 説明 |
|---|---|---:|---|
| audit_log_id | UUID | Yes | 操作ログID |
| actor | VARCHAR(100) | No | 操作者 |
| action | VARCHAR(100) | Yes | create / update / delete / generate / validate など |
| target_table | VARCHAR(100) | No | 対象テーブル |
| target_id | UUID | No | 対象ID |
| before_json | JSONB | No | 変更前 |
| after_json | JSONB | No | 変更後 |
| created_at | TIMESTAMP | Yes | 作成日時 |

---

## 6. 主なリレーション

```text
bureaus 1 --- N departments
bureaus 1 --- N members
departments 1 --- N members
members 1 --- N member_skills
members 1 --- N availability
locations 1 --- N tasks
locations 1 --- N resources
tasks 1 --- N task_requirements
tasks 1 --- N resource_requirements
resources 1 --- N resource_requirements
schedule_runs 1 --- N assignments
schedule_runs 1 --- N resource_bookings
schedule_runs 1 --- N validation_results
tasks 1 --- N assignments
members 1 --- N assignments
resources 1 --- N resource_bookings
validation_results 1 --- N validation_violations
```

---

## 7. 主要制約

## 7.1 Hard Constraints

| 制約 | 内容 | 対象テーブル |
|---|---|---|
| 同時刻重複禁止 | 同じmember_idが同じ時間帯に複数assignmentを持たない | assignments |
| 不可時間割当禁止 | unavailableの時間にassignmentを作らない | availability, assignments |
| 必要人数充足 | task_requirements.required_countを満たす | task_requirements, assignments |
| 指揮官必須 | leaderが必要なタスクにはleaderを配置する | task_requirements, assignments |
| リソース重複禁止 | 同じresource_idを同時刻に複数bookingしない | resource_bookings |
| unknown時間回避 | unknown時間には原則割当しない | availability, assignments |

## 7.2 Soft Constraints

| 制約 | 内容 |
|---|---|
| 連続勤務時間を抑える | 一定時間以上連続で入れない |
| 休憩を確保する | 長時間勤務者に休憩を入れる |
| 負担を平準化する | 総勤務時間の偏りを減らす |
| 局・部門の偏りを減らす | 特定局に負担が集中しないようにする |
| 新入生単独配置を避ける | 経験者と新入生を組ませる |
| 推奨スキルを優先する | できるだけ適性のある人を入れる |

---

## 8. インデックス設計

## 8.1 基本インデックス

```sql
CREATE INDEX idx_members_bureau_id
ON members(bureau_id);

CREATE INDEX idx_members_department_id
ON members(department_id);

CREATE INDEX idx_availability_member_time
ON availability(member_id, start_time, end_time);

CREATE INDEX idx_tasks_event_date
ON tasks(event_date);

CREATE INDEX idx_tasks_time
ON tasks(start_time, end_time);

CREATE INDEX idx_assignments_run_id
ON assignments(run_id);

CREATE INDEX idx_assignments_member_time
ON assignments(member_id, start_time, end_time);

CREATE INDEX idx_assignments_task_id
ON assignments(task_id);

CREATE INDEX idx_resource_bookings_resource_time
ON resource_bookings(resource_id, start_time, end_time);

CREATE INDEX idx_validation_violations_result_id
ON validation_violations(validation_result_id);
```

## 8.2 slotベースのインデックス

SolverやValidatorでslotを多用する場合，以下を追加する．

```sql
CREATE INDEX idx_assignments_member_slot
ON assignments(member_id, start_slot, end_slot);

CREATE INDEX idx_availability_member_slot
ON availability(member_id, start_slot, end_slot);

CREATE INDEX idx_resource_bookings_resource_slot
ON resource_bookings(resource_id, start_slot, end_slot);
```

---

## 9. 代表的な検証クエリ

## 9.1 同じ人の同時刻重複

```sql
SELECT
  a1.member_id,
  a1.assignment_id AS assignment_1,
  a2.assignment_id AS assignment_2
FROM assignments a1
JOIN assignments a2
  ON a1.run_id = a2.run_id
 AND a1.member_id = a2.member_id
 AND a1.assignment_id < a2.assignment_id
 AND a1.start_time < a2.end_time
 AND a2.start_time < a1.end_time
WHERE a1.run_id = :run_id;
```

## 9.2 unavailable時間への割当

```sql
SELECT
  a.assignment_id,
  a.member_id,
  av.availability_id,
  av.reason
FROM assignments a
JOIN availability av
  ON a.member_id = av.member_id
 AND a.start_time < av.end_time
 AND av.start_time < a.end_time
WHERE a.run_id = :run_id
  AND av.status = 'unavailable';
```

## 9.3 タスク必要人数の不足

```sql
SELECT
  tr.task_id,
  tr.role_code,
  tr.required_count,
  COUNT(a.assignment_id) AS assigned_count
FROM task_requirements tr
LEFT JOIN assignments a
  ON tr.task_id = a.task_id
 AND tr.role_code = a.role_code
 AND a.run_id = :run_id
GROUP BY tr.task_id, tr.role_code, tr.required_count
HAVING COUNT(a.assignment_id) < tr.required_count;
```

## 9.4 リソース重複

```sql
SELECT
  rb1.resource_id,
  rb1.resource_booking_id AS booking_1,
  rb2.resource_booking_id AS booking_2
FROM resource_bookings rb1
JOIN resource_bookings rb2
  ON rb1.run_id = rb2.run_id
 AND rb1.resource_id = rb2.resource_id
 AND rb1.resource_booking_id < rb2.resource_booking_id
 AND rb1.start_time < rb2.end_time
 AND rb2.start_time < rb1.end_time
WHERE rb1.run_id = :run_id;
```

---

## 10. Solverへの受け渡し形式

SolverにはDB全体を渡さず，対象範囲に必要な情報のみを渡す．

```json
{
  "run_id": "RUN_001",
  "time_unit_minutes": 15,
  "scope": {
    "start_date": "2026-09-12",
    "end_date": "2026-09-12",
    "start_slot": 0,
    "end_slot": 72
  },
  "members": [
    {
      "member_id": "M001",
      "grade": "B4",
      "bureau_id": "BUREAU_001",
      "department_id": "DEPT_001",
      "skills": ["leader", "electrical"],
      "can_lead": true,
      "can_drive": false
    }
  ],
  "availability": [
    {
      "member_id": "M001",
      "start_slot": 12,
      "end_slot": 24,
      "status": "unavailable",
      "reason": "授業"
    }
  ],
  "tasks": [
    {
      "task_id": "T001",
      "name": "配線",
      "start_slot": 48,
      "end_slot": 56,
      "requirements": [
        {
          "requirement_id": "REQ001",
          "role_code": "leader",
          "required_count": 1,
          "required_skills": ["leader", "electrical"],
          "allow_newcomer": false
        }
      ]
    }
  ],
  "resources": [],
  "locked_assignments": []
}
```

---

## 11. Validation結果の受け渡し形式

Validatorは以下の形式で結果を返す．

```json
{
  "run_id": "RUN_001",
  "is_valid": false,
  "violation_count": 1,
  "warning_count": 1,
  "violations": [
    {
      "severity": "error",
      "violation_type": "member_overlap",
      "message": "M001が18:00〜19:00に複数タスクへ割り当てられています",
      "member_id": "M001",
      "start_slot": 48,
      "end_slot": 52,
      "related_assignment_ids": ["A001", "A002"]
    }
  ],
  "warnings": [
    {
      "severity": "warning",
      "violation_type": "long_continuous_work",
      "message": "M010の連続勤務が300分を超えています",
      "member_id": "M010"
    }
  ]
}
```

---

## 12. 生成・検証フロー

```text
1. 入力データを登録する
   - members
   - availability
   - tasks
   - task_requirements
   - resources
   - resource_requirements

2. schedule_runsを作成する
   - status = pending

3. Solver用inputを構築する
   - 対象日
   - 対象タスク
   - 候補メンバー
   - ロック済み割当
   - 有効な制約

4. Solverを実行する
   - status = running

5. assignments / resource_bookingsを保存する

6. Validatorを実行する

7. validation_results / validation_violationsを保存する

8. 検証OKならschedule_runs.status = success
   検証NGならschedule_runs.status = invalid

9. LLM Explanation Agentが説明を生成し，schedule_runs.explanation_jsonに保存する

10. UIまたはGoogle Sheetsへ出力する
```

---

## 13. 初期MVPで実装するテーブル

最初からすべて実装せず，MVPでは以下を優先する．

| 優先度 | テーブル | 理由 |
|---:|---|---|
| 1 | members | 割当対象 |
| 2 | availability | 不可時間管理 |
| 3 | tasks | タスク定義 |
| 4 | task_requirements | 必要人数・役割 |
| 5 | schedule_runs | 生成履歴 |
| 6 | assignments | 割当結果 |
| 7 | validation_results | 検証結果 |
| 8 | validation_violations | 違反詳細 |

次フェーズで以下を追加する．

| テーブル | 追加理由 |
|---|---|
| resources | 車両・場所・物品を扱うため |
| resource_requirements | タスクに必要なリソースを表すため |
| resource_bookings | リソース重複を検証するため |
| member_skills | スキルベース割当を行うため |
| constraints | 制約を動的に管理するため |
| audit_logs | 手動修正・再生成履歴を追うため |

---

## 14. 今後の検討事項

| 項目 | 検討内容 |
|---|---|
| 認証・権限 | 管理者，編集者，閲覧者の分離 |
| 個人情報管理 | 本名・連絡先の扱い，ダミーデータ化 |
| Google Sheets同期 | インポート・エクスポート方式 |
| 休憩ルール | 何時間勤務で何分休憩を必須にするか |
| Solver方式 | OR-Tools，ヒューリスティック，LLM補助の切り分け |
| 差分再生成 | 一部変更時にどこまで再計算するか |
| ロック粒度 | assignment単位，member単位，task単位のどれを許可するか |
| 履歴比較 | run間差分の表示方法 |
| 出力形式 | 個人別，タスク別，時間帯別，Google Sheets形式 |

---

## 15. まとめ

本システムでは，RDBを中心に，シフト作成に必要な人・タスク・時間・制約・リソース・生成履歴を管理する．

重要な設計方針は以下である．

```text
1. 内部データは縦持ちで管理する
2. 表示用の横長シフト表とは分離する
3. シフト生成結果はrun単位で履歴管理する
4. 人間が修正した割当はロック可能にする
5. SolverとValidatorを分離する
6. 変更されやすいルール・説明・検証詳細はJSONBで柔軟に保持する
```

この設計により，初期PoCから本番運用まで段階的に拡張できる．
