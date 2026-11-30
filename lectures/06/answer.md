# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展  
基礎  

- やったこと：  
既にあるMCPサーバーに対して  
get_lecture_summary  
ツールを追加する。  

- 結果：
無事、演習に関する回答が表示された。
traceを見るとglossary_get_lecture_summaryツールが正常に起動されていることが分かった。

```
--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
```

- 気づき・疑問：
MCPサーバー側にツールを追加することでtoolsの内容を登録できる。
登録時のtools側動作がよく分からなかった。
