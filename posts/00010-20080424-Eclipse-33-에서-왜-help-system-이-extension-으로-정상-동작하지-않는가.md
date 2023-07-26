```
number: 10
id: 361
title: Eclipse 3.3 에서 왜 help system 이 extension 으로 정상 동작하지 않는가?
type: BOARD_POST
author:
  loginId: doortts
  name: doortts
  email: doortts@gmail.com
createdAt: '2008-04-24T17:50:46+0900'
updatedAt: '2008-04-24T17:50:46+0900'
owner: doortts
projectName: blog
attachments:
  - id: 721
    name: zrclip_009n42125b77.png
    hash: 35fda825698f34b376ccbbe1b44ef5278040cfa9
    containerType: BOARD_POST
    mimeType: image/png
    size: 32148
    containerId: '361'
    createdDate: 1479184933000
    ownerLoginId: doortts
```
> doortts | 2008-04-24 목요일 오후 5:50 | 이클립스 RCP | [원본](http://blog.doortts.com/10)

## 
org.eclipse.help.toc

extension을 추가하는 것 만으로는 help 메뉴가 동작하지가 않는다.

현재 논의 되고 있는 차기 3.4 버전에서 이 help 지원이 향상될거라고는 하는데 어쨌든 우선은 아래와 같은 plugin 들을 target platform 에 넣어주어야 한단다. (그걸 어찌 알수 있었겠소!!!)

[https://bugs.eclipse.org/bugs/show_bug.cgi?id=202160](https://bugs.eclipse.org/bugs/show_bug.cgi?id=202160)

![zrclip_009n42125b77.png](/files/721)})

#### Comments

흙내음이나오.
 당신이 삽질한 이 대지에서...

 [M-o-N](http://nephilim.tistory.com) | 2008-04-24 목요일 오후 11:59

--