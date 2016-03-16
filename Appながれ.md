|機能|class|メソッド|dispatch|
|---|---|---|---|
|得意先|customer|list|/customer/list/|
|得意先|customer|list|/customer/list/@page|

# /customer/list/

## Request

```
{
    "count" => "10",
}
```

## Response

```
{
    result => "ok" | "fail",
    errmsg => [],
    count => 0,
}
```

