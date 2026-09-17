
# TYPE

> **TYPE = 世界・データ・依頼・仕事・認知・行為を記述するための共通の型体系**

TYPEは、プログラミングの変数型だけを扱うものではない。

「これは何か？」を記述するための型を、データから仕事、認知、エージェントまで拡張する。

---

## 1. TYPEが扱うもの

```text
TYPE
├── Data       データ・値・文書
├── Request    依頼・質問・命令
├── Work       仕事・研究・制作・修正
├── Cognition  認知・思考・判断
├── Entity     人・組織・場所・物・概念
├── Event      出来事・変更・実行
├── Relation   関係
└── Output     結果・成果物
```

---

## 2. 「型」は何のためにあるか

型は、対象を分類するだけではない。

```text
型
↓
何であるか
↓
何を持つか
↓
何ができるか
↓
何と関係するか
↓
どう変化するか
```

つまりTYPEは、

> **対象を理解し、対象に働きかけるための形式**

として型を扱う。

---

## 3. Type と Instance

TYPEでは「型」と「具体的なもの」を分ける。

```text
Type
 ↓
Instance
 ↓
State
 ↓
Event
 ↓
New State
```

例えば、

```text
Type:
ResearchRequest

Instance:
「TYPEについて調査する」

State:
未着手

Event:
research started

State:
調査中
```

---

## 4. Request Type

依頼そのものにも型がある。

```text
Request
├── Question
├── Command
├── Instruction
├── ResearchRequest
├── CreationRequest
├── ModificationRequest
├── SearchRequest
└── DecisionRequest
```

同じ文章でも、依頼の型が違えば必要な処理が変わる。

```text
「TYPEについて教えて」
→ Question

「TYPEのREADMEを作って」
→ CreationRequest

「TYPEを調査して」
→ ResearchRequest

「READMEを更新して」
→ ModificationRequest
```

---

## 5. Work Type

依頼を実際の仕事に変換する。

```text
Work
├── Research
├── Build
├── Fix
├── Analyze
├── Design
├── Review
├── Test
├── Deploy
└── Maintain
```

```text
Request
   ↓
Work
```

---

## 6. Cognition Type

仕事の中で行われる認知も型として扱う。

```text
Cognition
├── Observe
├── Identify
├── Classify
├── Compare
├── Infer
├── Hypothesize
├── Evaluate
├── Decide
├── Explain
└── Predict
```

例えばResearchは、

```text
Observe
 ↓
Identify
 ↓
Classify
 ↓
Compare
 ↓
Infer
 ↓
Explain
```

という認知の組み合わせとして記述できる。

---

## 7. Workflow

Workflowは「型そのもの」ではなく、

> **型を持つものが、どのように変換・遷移するか**

を表す。

```text
ResearchRequest
      ↓
ResearchWork
      ↓
Observe
      ↓
Collect
      ↓
Classify
      ↓
Analyze
      ↓
ResearchOutput
```

したがって、

> **Workflow = typed transformations + state transitions**

と考えられる。

---

## 8. Agent

AgentもTYPEで記述できる。

```text
Agent
├── Input
│   └── Request
│
├── Cognition
│   ├── Observe
│   ├── Reason
│   └── Decide
│
├── Work
│   ├── Research
│   ├── Build
│   └── Review
│
└── Output
    ├── Answer
    ├── Artifact
    └── Action
```

つまり、

```text
Agent
=
Input
+
Cognition
+
Work
+
Output
```

---

## 9. TYPE と bonsai

TYPEは、bonsaiの各概念を記述する共通語彙になる。

```text
TYPE
 │
 ├── intent     → Request / Intent Type
 ├── goal       → Goal Type
 ├── epic       → WorkGroup Type
 ├── issue      → WorkItem Type
 ├── aw         → Action / Workflow Type
 ├── workflow   → Transition Type
 ├── research   → ResearchWork Type
 ├── agent      → Agent Type
 └── output     → Output Type
```

TYPEはこれらを実装するものではなく、

**それぞれを記述するための共通の型語彙**

として機能する。

---

## 10. Type Schema

最小構造は以下。

```yaml
type:
name:
description:

input:
  -

output:
  -

constraints:
  -

relations:
  -

operations:
  -

transitions:
  -
```

必要に応じてドメイン固有の属性を追加できる。

---

## 11. Plato → Type

TYPEを考える上で重要なのが「型は何なのか」という古典的な問題である。

プラトンの **Form / Idea** は、

> 個々のものの背後にある普遍的な形式

として考えられる。

一方、ITにおけるTypeは、

> 個々のデータや対象を扱うための形式

として機能する。

両者は同一ではない。

```text
Form
  ↓
普遍的な形式

Type
  ↓
操作可能な形式
```

TYPEでは、この違いを踏まえながら、

**「型とは、世界を理解し、世界に働きかけるための形式ではないか」**

という問いを扱う。

---

## 12. TYPEの原則

### Type ≠ Instance

型と具体例を混同しない。

### Type ≠ Workflow

型は「何か」を記述し、Workflowは「どう変化するか」を記述する。

### TypeはComposable

```text
Request
+
Cognition
+
Work
+
Output
```

のように組み合わせられる。

### TypeはExtensible

```text
Core Type
   ↓
Domain Type
   ↓
Project Type
   ↓
Instance
```

---

## 13. TYPEを使うときの問い

新しい概念を作ったら、

```text
これは何のTypeか？
```

を問う。

さらに、

```text
何をInputにするか？
何をOutputするか？
何ができるか？
何と関係するか？
どんな制約があるか？
どう状態遷移するか？
```

を定義する。

---

## 14. TYPEの中心モデル

```text
                 TYPE
                  │
      ┌───────────┼───────────┐
      ↓           ↓           ↓
    Data       Request       Entity
      │           │           │
      └──────┬────┴────┬──────┘
             ↓         ↓
           Work     Cognition
             │         │
             └────┬────┘
                  ↓
                Event
                  ↓
               Output
```

そして、それらをRelationとWorkflowが接続する。

---

## 15. TYPEと世界

TYPEはプログラムだけの話ではない。

```text
世界
 ↓
観察
 ↓
分類
 ↓
概念化
 ↓
型
 ↓
データ
 ↓
処理
 ↓
行為
 ↓
世界の変化
```

つまりTYPEは、

**世界をデータ化するための型**

だけではなく、

**世界を認識し、仕事として扱い、再び世界へ作用するための型**

を目指す。

---

## 16. One-line Definition

> **TYPE is the canonical vocabulary for describing data, requests, work, cognition, actions, entities, events, relations, and outputs as one composable type system.**

日本語では、

> **型とは、世界を理解し、世界に働きかけるための形式である。**
