# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 946 | 16220 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1916 | 13249 | live |
| base-sql-few | sql | few | 0.31 | 0.17 | 0.70 | 471 | 1623 | live |
| adapted-tool-zero | tool | zero | 0.94 | 0.93 | 1.00 | 1052 | 3531 | live |
| adapted-sql-few | sql | few | 0.42 | 0.33 | 1.00 | 471 | 1223 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 13249,
  "adapted": 3531
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.3333,
  "delta": 0.1666
 }
}
```
