---
title: Semantic Search
---

# TiDB Auto Embedding を使ったセマンティック検索例

content 列はプレーンテキストで、content_vector は STORED 生成列です。
行の挿入時または content の変更時に、EMBED_TEXT() によって自動的に値が設定されます。クライアント側で埋め込みを生成するコードは不要です。
AWS 上の TiDB Cloud Zero/Starter/Essentialクラスタで実行できます

```sql
CREATE TABLE IF NOT EXISTS knowledge_base (
  id             BIGINT PRIMARY KEY AUTO_INCREMENT,
  title          VARCHAR(255) NOT NULL,
  content        TEXT         NOT NULL,
  content_vector VECTOR(1024) GENERATED ALWAYS AS (
    EMBED_TEXT("tidbcloud_free/amazon/titan-embed-text-v2", content)
  ) STORED,
  created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

```sql
-- プレーンテキストを挿入します。各行の埋め込みは TiDB が自動生成します。
INSERT INTO knowledge_base (title, content) VALUES
  ('TiDB Overview',    'TiDB is a distributed NewSQL database for HTAP workloads.'),
  ('MySQL Basics',     'MySQL is the most popular open-source relational database.'),
  ('Redis Guide',      'Redis is an in-memory key-value store used for caching.'),
  ('Vector Databases', 'Vector DBs enable semantic search over high-dim embeddings.'),
  ('AI Agent Memory',  'AI agents use databases to persist memory between sessions.'),
  ('RAG Systems',      'Retrieval-augmented generation grounds LLM answers in real data.');
```

プレーンテキストのクエリを使ったセマンティック検索です。
`VEC_EMBED_COSINE_DISTANCE` はクエリ文字列を同じモデルで埋め込み、
`content_vector`と比較するため、埋め込みを手動で実行する必要はありません。

```sql
SELECT
  title,
  content,
  ROUND(
    VEC_EMBED_COSINE_DISTANCE(content_vector, 'AI memory and databases'),
    4
  ) AS distance
FROM   knowledge_base
ORDER  BY distance ASC
LIMIT  3;
```