### LightTable ?
* 텍스트 편집기다.  Clojure라는 언어를 주로 사용해서 만들었다고 한다.
* Chris Granger라는 사람이 KickStarter 크라우드 펀딩을 받아서 개발했고 오픈소스화했다.
* 코딩하는 사람들이 애용하는 편집기로는 Vim, Emacs 같은 오래된 것들부터 Sublime Text, Atom 등등해서 여러가지 많은데 각자 장단점이 있다.  제일 인기가 많다는  Sublime Text의 경우에는, 한글입력이 잘 안되고 유료버전이 따로 존재하는 등의 제약 때문에 사용하고 싶은 마음이 생기지 않았다.
* 그중에서도 LightTable은 최신기술로 개발된 오픈소스 에디터이므로 앞으로 전망이 좋은 듯 하다.  또한, Julia Lang을 위한 전용 편집기인 Juno가 LightTable로 만들어져 있기 때문에 활용성도 높을 것 같다.
* 기본적인 사상은, (1)단순+간단  (2)크로스플랫폼  (3)단축키권장 등인 듯 하다.  [여기](https://vimeo.com/36579366)서 영감을 받았다고 한다.

### 설치 방법
* 다운로드 : <http://lighttable.com/>
* 압축풀기 : 아무데나 풀어도 되지만 가급적 root 권한으로 `/opt/LightTable`으로 넣는 것이 좋겠다.
* 실행파일 심볼릭 링크 : 터미널에서 `sudo ln -s /opt/LightTable/LightTable /usr/bin/LightTable` 명령을 준다.
* 그럼 아무 데서나 `LightTable` 명령을 주면 그 자리에서 실행된다.

### 단축키
* Auto-Completion : `Tab`
* Evaluation : `Ctrl+Enter`
* Save File : `Ctrl+s`
* Commands : `Ctrl+Space`


### 줄번호 표시하게 설정
* Commands에서 `Settings: User behaviors` 해서 `[:editor :lt.objs.editor/line-numbers]` 삽입하면 됨.


### 마크다운 편집하는 플러그인 설치 방법
* 터미널에서 `sudo LightTable`해서 루트 권한으로 실행할 것.
* Commands에서 `Plugins: Show plugin Manager` 해서 `markdown` 검색한 다음에 Install하면 됨.
* LightTable을 종료하고, 다시 사용자권한으로 `LightTable` 실행.
* 아무 .md 파일 하나 만들어서 내용을 써 넣어 본 후, Commands에서 `Markdown: watch this editor for changes` 해 주면 랜더링된 화면이 나온다.  랜더링 화면은 편집하면 즉시 반영된다.  끝!

### 기타 자세한 설명서
* [표준설명서](http://docs.lighttable.com/)
* [일본사람이 쓴 간단한 설정 방법 설명서](http://translate.google.com/translate?hl=ko&sl=auto&tl=ko&u=http%3A%2F%2Fqiita.com%2Ftenten0213%2Fitems%2F4089179cbc88bbdd950c)


test
