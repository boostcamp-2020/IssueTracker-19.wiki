# Prettier, eslint 적용

.eslintrc.js 파일을 통해 설정을 공유해서 같은 스타일의 코드를 유지할 수 있도록 한다

```
//한 줄 짜리는 return 키워드 생략
const myfunc = (arr, arr2) => (...);

//여러 함수가 중첩일 때는 return 키워드 쓰기
const func1 = func2 => { return arr => var1}

```

```
{ a, b, }

```

```
{
    "printWidth": 80,
    "tabWidth": 2,
    "singleQuote": true,
    "trailingComma": "all",
    "bracketSpacing": true,
    "semi": true,
    "arrowParens": "avoid",
    "endOfLine": "auto",
    "useTabs": false
}

```

```
[one-line]
if (condition) code

[multi-line]
if () {
    ...
    ...
}

```