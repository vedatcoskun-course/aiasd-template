# Week 10 — Deployment diagram

<!--
ASSIGNMENT_10 §4.5. Draw where each part of your product runs, with an arrow for each connection and its protocol.
Name the real host, database, LLM API and e-mail service that you use. Replace the example below with your own.
An assistant may help you draw it; you must check that every node exists in your system.

Ürününün her parçasının nerede çalıştığını, her bağlantı için protokolüyle birlikte bir okla çiz. Kullandığın
gerçek barındırma yerini, veritabanını, LLM API'sini ve e-posta servisini adlandır. Aşağıdaki örneği kendininkiyle
değiştir. Bir asistan çizmene yardım edebilir; her düğümün sisteminde gerçekten var olduğunu kontrol etmelisin.

Delete the comments when you are done. / Bitirince yorumları sil.
-->

## The diagram

```mermaid
flowchart LR
  phone["Phone: the app<br/>(from Google Play)"] -->|HTTPS, JSON| server["Server: FastAPI<br/>(Render)"]
  server --> db[("Database: SQLite<br/>on the server's disk")]
  server -->|HTTPS| llm["LLM API: Gemini"]
  server -->|SMTP| mail["E-mail service: Brevo"]
  store["Google Play"] -.->|installs| phone
```

## The nodes

<!-- One sentence for each node: what runs there. / Her düğüm için bir cümle: orada ne çalışıyor. -->

| Node | What runs there |
|---|---|
|  |  |

## The key of the LLM API

<!-- Where is the key kept? Never write the key itself. / Anahtar nerede tutuluyor? Anahtarın kendisini asla yazma. -->
