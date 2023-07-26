```
number: 75
id: 418
title: XMPP 기반 메신저 Spark와 google talk 연동하기
type: BOARD_POST
author:
  loginId: doortts
  name: doortts
  email: doortts@gmail.com
createdAt: '2009-01-05T13:37:15+0900'
updatedAt: '2009-01-05T13:37:15+0900'
owner: doortts
projectName: blog
attachments:
  - id: 836
    name: zrclip_002n426571e5.png
    hash: e6266732728c83dac72dd70e71a2628a3f5c2e30
    containerType: BOARD_POST
    mimeType: image/png
    size: 15732
    containerId: '418'
    createdDate: 1479184940000
    ownerLoginId: doortts
  - id: 837
    name: zrclip_003p72a84643.png
    hash: 7df7289a343091281f3935e371a5c6d7f99cb91e
    containerType: BOARD_POST
    mimeType: image/png
    size: 18696
    containerId: '418'
    createdDate: 1479184940000
    ownerLoginId: doortts
```
> doortts | 2009-01-05 월요일 오후 1:37 | Better SW Development | [원본](http://blog.doortts.com/75)

예전부터 메신저 기능을 위해서 [XMPP](http://xmpp.org/)를 지원하는 [Jive Software](http://www.igniterealtime.org/)의 클라이언트 Spark 와 서버 Openfire 를 사용하고 있었습니다.

XMPP 기반 메신저들은 호환이 가능한 관계로, google talk 와도 연동해서 쓰고 있습니다.

아래는 google talk와 연동시 필요한 설정 내용입니다.

![zrclip_003p72a84643.png](/files/837)})

server = gmail.com

![zrclip_002n426571e5.png](/files/836)})

advanced 버튼을 누른다음에는

* * *

"Automatically discover host and port" 언체크!

Host = talk.google.com

Port = 5223

Use OLD SSL = checked

* * *

하시면 되겠습니다.

참고로, 허드슨(hudson)과 연동도 가능합니다. (^_^);

#### Comments

좋은 정보 감사드립니다. 복 받으실 거에요!! ^^

 나그네 | 2010-11-09 화요일 오전 10:25

--