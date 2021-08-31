브랜치를 생성할 때에는 master 브랜치로부터 생성합니다.

브랜치는 한 사람이 일주일에 하나씩 브랜치를 생성합니다.

master 브랜치로부터 새로운 브랜치를 생성하기 위해서는 먼저 master 브랜치로 이동해야겠죠?

```
$ git checkout master
```

예를 들어 김동용님이 1주차 문제풀이 브랜치을 추가하는 경우, 아래와 같이 브랜치를 생성합니다.

```
$ git checkout -b dongyong/1주차
```

작업을 마친 뒤에는 staging area(add)에 올리고, commit합니다.

```
$ git add 폰켓몬.cpp

$ git commit -m "[PG]폰켓몬 - Lv.1"
```

commit 메세지는 commit 컨벤션을 참고하여 지켜주시면 됩니다.

```
$ git push origin dongyong/1주차
```

그 다음 Github 원본저장소으로 오셔서 Pull Request를 날려주세요.

Pull Request 제목은 PR컨벤션을 지켜주세요.
```
김동용 1주차 알고리즘 문제풀이입니다.
```

안에 구현한 내용도 상세하게 적어주시면 더욱 좋습니다.

pr이 merge되면 작업하셨던 브랜치를 삭제해주세요.(confirm merge를 누르면 브랜치 삭제 버튼이 나옵니다.)

## 원본 저장소로부터 최신 소스 받아오기
local의 master 브랜치로 이동해서 최신 소스를 받아옵니다.

```
$ git checkout master

$ git fetch master

$ git merge master
```