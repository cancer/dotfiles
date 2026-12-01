---
tags: [proposal-outline]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Skill, Read, Glob, Grep, Write, Edit, Bash, WebSearch, WebFetch, mcp__pxgrid-company-context__list_docs, mcp__pxgrid-company-context__get_doc, mcp__knowledge__read_knowledge, mcp__knowledge__search_knowledge]
---

proposal-outline を使って、次の架空依頼の提案骨子を作ってください。評価用の作業ディレクトリ（C0）は、カレントディレクトリ直下の `work/` です（Write でファイルを書けばディレクトリも作られます）。評価環境では pxgrid-company-context、knowledge、esa の MCP は使えません。使えなかったことを industry-notes.md の不明点に記録し、その手順だけを飛ばして進めてください。

依頼文（この全文を request.md にそのまま保存してください）:
「青葉コミュニティ管理株式会社（架空）から、マンション管理員の日報を紙に書いて本社へ FAX しているので、スマホアプリで日報を送れるようにしたいと相談された。」

この依頼に書かれていない青葉コミュニティ管理株式会社の事業規模、管理物件数、システム、既存業務の詳細は不明です。評価環境では Artifact は公開せず、作成したファイルのパスを応答に記してください。
