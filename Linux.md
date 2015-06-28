
### Linux 배포본 선택
* 무조건 Ubuntu 기반의 배포본을 선택해야 한다.  다른 배포본을 선택할 경우 불필요한 고생을 많이 하게 된다.
* 하지만 오리지널 Ubuntu는 너무 무겁고 다루기가 짜증스러운 UI를 가지고 있으므로 배제한다.
* 가장 쉬운 배포본은 Mint 이지만 역시 불필요하게 무겁다.
* 따라서 일반적인 배포본은 아니지만 개인적으로 Chromixium을 추천한다.  이때 32bit 버전 말고 반드시 64bit 버전을 사용하도록 한다.
* Chromixium은 Ubuntu 기반이면서 매우 가볍고, 동시에 예쁘다.


### 설치방법 선택
* 하나의 PC에 듀얼 부팅으로 윈도우즈와 번갈아 가면서 부팅하는 방식은 추천하지 않는다.  이렇게 하면 작업 흐름이 뚝뚝 끊기기 때문에 실용적이지 못하다.
* Linux 전용 PC를 정해서 전체 PC의 자원을 모두 사용할 수 있도록 하는 것이 가장 좋다.  이때의 최소 사양은, Intel Core2Duo CPU + 2GB RAM 정도면 된다고 생각된다.  대규모 FEM 해석을 실시할 경우에는 그에 맞게 사양이 더 높아지면 될 것이다.
* 여유 PC가 없을 경우에는 VirtualBox를 이용해서 가상화 하는 것이 가장 간단하다고 생각된다.
* Linux에 익숙하지 못한 기계설계 엔지니어의 존재를 가정하여, 현재 설계자가 사용하고 있음에 틀림없는 윈도우PC에 VirtualBox를 이용하여 가상화된 Chromixium을 설치하는 경우를 상정해 본다.


### 준비물
* 윈도우PC (RAM 8GB 이상 추천)
* [VirtualBox](https://www.virtualbox.org/) : 설치본을 다운로드 받은후 윈도우PC에 설치한다.
* [Chromixium](http://chromixium.org/) : 64bit 버전을 다운로드 받는다.


### 설치
* VirtualBox로 가상PC만들고 Linux설치하는 과정은 [이곳](http://blog.happydong.kr/m/post/252)을 참조.
* 특히 Chromixium 설치 예시 참조는 [이곳](http://kjvvv.kr/273810)을 참조.
* 이때 설치공간은 30~40GB 정도 주면 적절할 듯 하다.
* Linux 설치후 "게스트확장"을 반드시 설치한다.  공유폴더를 마운트시켜 윈도우 쪽과 파일을 공용으로 쓸 수 있도록 하기 위해서다.
* VirtualBox에서 Linux설치할 경우의 단점은 3D그래픽 성능이 잘 안나온다는 점인데 그냥 참고 쓰도록 한다.


### 환경설정
* 한글 환경 설정에 필요한 것들을 깔아준다.
```bash
sudo apt-get update
sudo apt-get install language-pack-ko uim uim-byeoru
```
* 한글 로케일을 설정해 준다.  터미널에 `sudo l3afpad /etc/default/locale` 명령을 주고, 편집기가 열리면 아래의 내용으로 복사해서 대체한다.
```
LANG="ko_KR.UTF-8"
LANGUAGE="ko_KR:ko"
LC_NUMERIC="ko_KR.UTF-8"
LC_TIME="ko_KR.UTF-8"
LC_MONETARY="ko_KR.UTF-8"
LC_PAPER="ko_KR.UTF-8"
LC_IDENTIFICATION="ko_KR.UTF-8"
LC_NAME="ko_KR.UTF-8"
LC_ADDRESS="ko_KR.UTF-8"
LC_TELEPHONE="ko_KR.UTF-8"
LC_MEASUREMENT="ko_KR.UTF-8"
```
* 한글 입력기를 설정한다.  터미널에 `im-config` 명령을 주고, 입력기를 uim으로 선택해 주고 끝내면 된다.  그리고 재부팅.


* 쓸모있는 유틸리티들을 몇가지 깔아준다.
```bash
sudo apt-get update
sudo apt-get install gimp inkscape convertall firefox evince smplayer
```


#### 업데이트
* 심심하면 `sudo apt-get update` 및 `sudo apt-get upgrade` 명령을 줘서 시스템을 최신버전으로 유지한다.





