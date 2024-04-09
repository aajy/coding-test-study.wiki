```
{
  "백준 Input": {
    "prefix": "my-codingtest",
    "body": [
			"// 문제출처: ",
      "const fs = require(\"fs\");",
      "const file = process.platform === \"linux\" ? \"dev/stdin\" : \"./input.txt\";",
      "const splitter = file ? \"\\n\" : \"\\r\\n\";",
      "const input = fs.readFileSync(file).toString().trim().split(splitter);",
      "$0"
    ],
    "description": "Read input from file in Node.js"
  }
}
```

my 를 입력하고 codingtest 가 나오면 enter 를 눌러주세요.

