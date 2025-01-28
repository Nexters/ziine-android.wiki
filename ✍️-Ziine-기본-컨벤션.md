# Ziine Android Style Guide

이 스타일 가이드는Ziine에서 개발되는 모든 안드로이드 프로젝트에 적용하기 위한 목적으로 작성되었습니다.

## Package

- package 이름은 기본적으로 소문자로 작성한다.

```
package com.example.ziine.domain
```

- 연결된 단어를 붙여서 사용해야 하는 경우에는 camelCase로 처리한다.(최대한 한단어로 끝내는것을 지향한다)

```
package com.example.ziine.testPackage
```

- underscore(`_`)는 사용하지 않는다.

```
// WRONG!
package com.example.ziine.test_ackage
```

[Kotlin의 코딩컨벤션](https://kotlinlang.org/docs/coding-conventions.html#naming-rules)(https://kotlinlang.org/docs/coding-conventions.html#naming-rules) 에서는 **camelCase를 허용**하고 있고, [안드로이드의 코딩컨벤션](https://developer.android.com/kotlin/style-guide#package_names)(https://developer.android.com/kotlin/style-guide#package_names) 에서는 **항상 소문자로만 작성**하도록 나와 있으나 팀 내부의 규칙에 따라 카멜 케이스를 허용할 수 있다