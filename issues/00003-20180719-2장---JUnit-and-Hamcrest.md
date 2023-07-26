```
number: 3
id: 2686
title: 2장 - JUnit and Hamcrest
type: ISSUE_POST
author:
  loginId: doortts
  name: doortts
  email: doortts@gmail.com
createdAt: '2018-07-19T21:40:57+0900'
updatedAt: '2020-02-05T12:58:28+0900'
owner: doortts
projectName: blog
state: OPEN
labels:
  - labelName: TDD 실천법과 도구
    labelColor: '#00bcd4'
    category: 기술
refUrl: 'https://repo.yona.io/doortts/blog/issue/3'
attachments:
  - id: 3951
    name: 02-JUnit-and-Hamcrest.pdf
    hash: 3c9c223307d7924023c6342a645819a0635186634d573cda5bd7e9c6c521c493
    containerType: ISSUE_POST
    mimeType: application/pdf
    size: 1960086
    containerId: '2686'
    createdDate: 1532002530000
    ownerLoginId: doortts
  - id: 3955
    name: 370-20187-19-2122-25.png
    hash: 52a8ac098e83ef83ee73bea40e069922673cb6795f1e2806e681b781710191f2
    containerType: ISSUE_POST
    mimeType: image/png
    size: 17101
    containerId: '2686'
    createdDate: 1532002864000
    ownerLoginId: doortts
  - id: 3956
    name: 495-20187-19-2125-17.png
    hash: 88b5235c63d40fdce28401b5acd6b03dff8b16b8722491f4f5b6ea1cf148b7f4
    containerType: ISSUE_POST
    mimeType: image/png
    size: 126231
    containerId: '2686'
    createdDate: 1532003036000
    ownerLoginId: doortts
  - id: 3959
    name: 971-20187-19-2129-7.png
    hash: b9823d5b266588547a52672174fe9b082829a075b1f3e0c194edf89f9666b1ba
    containerType: ISSUE_POST
    mimeType: image/png
    size: 41140
    containerId: '2686'
    createdDate: 1532003266000
    ownerLoginId: doortts
  - id: 3960
    name: 659-20187-19-2136-34.png
    hash: 9cda3c3e30e84d148d9e793e836206b9431bb24fc4ced0547f79d4a40760a3d7
    containerType: ISSUE_POST
    mimeType: image/png
    size: 111539
    containerId: '2686'
    createdDate: 1532003713000
    ownerLoginId: doortts
  - id: 3961
    name: 558-20187-19-2140-45.png
    hash: 636c983099d3d159bd296f87b97fe3bc3e2907149dc36a87739a7b4174f6a61d
    containerType: ISSUE_POST
    mimeType: image/png
    size: 102706
    containerId: '2686'
    createdDate: 1532003964000
    ownerLoginId: doortts
comments:
  - id: 4088
    author:
      loginId: mjpark03-yona
      name: 박미정
      email: mjpark03@gmail.com
    createdAt: '2018-07-24T11:05:00+0900'
    body: '- **쉽게 읽히는 코드**에 대한 수원님 철학은 이 시절에도 ing 중이었군요..'
```
이전: [1장 - 테스트주도개발 Test Driven Development](https://repo.yona.io/doortts/blog/issue/2)
다음: [3장 - TDD 좀 더 잘하기](https://repo.yona.io/doortts/blog/issue/4)

### 2장 본문
[02-JUnit-and-Hamcrest.pdf](/files/3951)


읽기 전에
-- 
- 지금은 JUnit 5를 쓰는 시절이라 말그대로 개정이 필요한 챕터입니다. 절판의 이유 중 하나가 된 챕터이겠네요.
  - Java 개발자라면 https://junit.org/junit5/docs/current/user-guide/ 를 참고하시는 편이 나을 것 같습니다.
![370-20187-19-2122-25.png](/files/3955) 
  - See: https://www.ibm.com/developerworks/library/j-introducing-junit5-part1-jupiter-api/index.html
![971-20187-19-2129-7.png](/files/3959) 
- Hamcrest 는 단순히 몇 개의 assertXXX 시리즈로 동작하던 Junit의 assertion 을 좀 더 확장해서 읽기 편하기 만들어주던 유창한 비교 표현식(Fluent Assertion) library 였습니다. 
- 요즘엔 이런 Fluent Assertion 라이브러리로 구글의 Truth 도 많이 쓴다고 들었습니다. http://google.github.io/truth/
- 다시 본다면 저는 테스트는 정직한 Junit 으로만 작성하던가 아니면 Kotlin + Truth 조합으로 할 것 같습니다.
- 책 출간 당시 기준으로 꽤 유용했던 부분은 Juni4의 Rule 들이었습니다.
![495-20187-19-2125-17.png](/files/3956) 
- 라이브러리와 도구 사용법이 위주였던 이 챕터의 현재 시점에서의 의의는 마지막 저자 한마디쯤이 아닐까 싶습니다.
![659-20187-19-2136-34.png](/files/3960)


3장 예고. TDD 좀 더 잘하기
---
![558-20187-19-2140-45.png](/files/3961)