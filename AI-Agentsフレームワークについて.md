## 種類
- LangChain/LangGraph
- OpenAI Agent
- Mastra
- Strands Agents
- Microsoft Agent Framework
- Google ADK

## それぞれのメリデメについて
### LangChain/LangGraph
**メリット**
- a
**デメリット**
- a
### OpenAI Agent
**メリット**
- a
**デメリット**
- a
### Mastra
**メリット**
- a
**デメリット**
- a
### Strands Agents
**メリット**
- a
**デメリット**
- a
### Microsoft Agent Framework
**メリット**
- a
**デメリット**
- a
### Google ADK
**メリット**
- a
**デメリット**
- a

## 比較
観点 | LangChain | Mastra | Strands Agents | Microsoft Agent Framework | Google ADK
-- | -- | -- | -- | -- | --
主戦場 | Python中心のLLMアプリ全般 | TS中心のプロダクト開発 | AWS上の自律エージェント | Enterprise（.NET/Python） | Google/Gemini＋中立設計
強みの核 | 統合エコシステム＋LangGraph | “全部入り”で作れる | AWS統合・運用前提 | 型安全・状態管理・テレメトリ | モジュラー＆互換志向
弱みの出やすい所 | 選択肢過多で設計が難化 | Python資産と距離 | AWS色が出る | 軽量PoCには重い | 周辺統合は設計次第

## 何を重視するか
- シフト生成の検証で，複数の基盤モデルを使用する想定
- 特定ネイティブモデル以外も難なく使用可能なシステム作りが必要
→ モデル使用の中立性が必要

中立性が比較的あるのは
- LangGraph
- Google ADK
