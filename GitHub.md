
### 일단 닥치고 따라해 보는 Git

_Git, GitHub 체계를 전혀 모르겠으면 일단 닥치고 아래 순서대로 따라해 보면 됩니다._

1. github 가입하고 repository 만들기
> 처음 만드는 repository는 "계정.github.io" 이름으로 만들 것. (메인 홈페이지 역할을 하도록 만들어주기 위해서)

2. git용 폴더만들기
<pre>
mkdir GIT
cd ./GIT
</pre>

3. 로컬 git 저장소로 환경구성
<pre>git init</pre>

4. github에 만들어둔 repository 받아오기
<pre>git clone https://github.com/계정/계정.github.io.git
cd ./계정.github.io.git</pre>

5. 수정작업후 올리기
<pre>git add *
git commit -m '간단한 설명'
git push origin master</pre>


### GitHub 마크다운 한글 설명서

<https://github.com/demun/demunCode/blob/master/Markdown/readme.md>
<https://nolboo.github.io/blog/2014/03/25/github-flavored-markdown/>
<https://github.com/haroopress/haroopress-data/blob/master/articles/haroopress-v0-dot-9/index.markdown>


