#Tips

## 配列で削除する要素を指定して、別の配列の要素をまとめて削除する
```
target_array        = [1,2,3]
delete_target_array = [1,2]
        target_array = target_server_ids.filter (v, i) ->
          return !delete_target_array.includes(v)
target_array # [1] になる
```