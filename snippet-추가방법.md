```
{
  "백준 Input": {
    "prefix": "my-codingtest",
    "body": [
			"// 문제출처: ",
      "const fs = require(\"fs\");",
      "const file = process.platform === \"linux\" ? \"dev/stdin\" : \"../../../input-wh.txt\";",
      "const splitter = file ? \"\\n\" : \"\\r\\n\";",
      "const input = fs.readFileSync(file).toString().trim().split(splitter);",
      "$0"
    ],
    "description": "Read input from file in Node.js"
  }
}
```

1. my 를 입력하고 codingtest 가 나오면 enter 를 눌러주세요.
2. 7 번째 line 에서 file 부분에서 -wh 을 -jy 으로 바꾸시면 됩니다.
