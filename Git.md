    git remote
    git remote add
    gti remote update
    git fetch
    git pull
    // pull = fetch + merge

    origin/master
    git pull --rebase

    git clone
    git init

    git add <filename>
    git commit -m "complete first line of dialog"
    git log 

### rebase 
rebase 명령으로 한 브랜치에서 변경된 사항을 다른 브랜치에 적용 
### 상태
1. Committed  : 데이터가 로컬 데이터베이스에 안전하게 저장됐다는 것을 의미
1. Modified : 수정한 파일을 아직 로컬 데이터베이스에 커밋하지 않은 것을 의미
1. Stageed: 현재 수정한 파일을 곧 커밋할 것이라고 표시한 상태를 의미 

# CH2 기초 
* GIT 저장소 만들기
* 수정하고 저장소에서 저장
* 커밋, 히스토리 조회
* 되돌리기
* 리모트 저장소 
* Tag
* Git alias
# CH3. 브랜치
	$ git checkout –b iss53
	$ git branche iss53
	$ git checkout iss53
	commit
	
	$ git checkout master
	
	$ git checkout –b hotfix
	Commit
	
	$ git checkout master
 	$ git merge hotfix
	
	$ git branch –d hotfix 
	
	$ git checkout iss53
	Modify & commit


> -t : 원격저장소의 이름을 그대로 사용 	

    $ git checkout -t origin/hotfix

> -b : 브랜치를 만들면서 체크아웃까지 한번에 

    $ git checkout -b hotfix origin/hotfix 

> merge

    $ git co develop
    $ git merge hotfix

## Long-Running 브랜치
개발 과정에서 필요한 용도에 따라 브랜치를 만들어 두고 계속 사용할 수 있다. 
그리고 정기적으로 브랜치를 다른 브랜치로 merge 한다. 

## 토픽 브랜치
어떤 한 가지 주제나 작업을 위해 만든 짧은 호흡의 브랜치 

## 리모트 브랜치 
리모트 Refs : 리모트 저장소에 있는 포인터인 레퍼런스
    $ git ls –remote [remote]  # 모든 리모트 Refs 조회
    $ git remote show [remote] # 모든 리모트 브랜치와 그 정보 조회 

## 리모트 트래킹 브랜치 
리모트 브랜치를 추적하는 레퍼런스 
<remote>/<branch> 형식 
Ex) origin/master
Ex) origin/iss53

### $ git fetch origin
리모트 서버로부터 저장소 정보를 동기화 
Origin 서버의 주소 정로를 찾아서 
현재 로컬의 저장소가 갖고 있지 않은 새로운 정보가 있으면 모두 내려받고, 
받은 데이터를 로컬 저장소에 업데이트 하고 나서,
origin/master 포인터의 위치를 최신 커밋으로 이동 

### $ git remote add 
현재 작업 중인 프로젝트에 팀의 저장소를 추가 
이름은 teamone 으로 짓고 긴 서버 주소 대신 사용 

### [push하기]
    $ git push <remote> <branch>
    $ git push origin serverfix

### [브랜치 추적]
    $ git checkout –track origin/serverfix
    $ git checkout serverfix
    $ git checkout –b sf oriigin/serverfix
    $ git branch –u origin/serverfix
    $ git branch –vv

### [리모트 브랜치 삭제]
    $ git push origin –delete serverfix

# CH4. 서버 
# CH5. 분산 환경에서의 Git
# CH6. GitHub
# CH7. 도구 
# CH8. 맞춤
# CH9. 여타 버전 관리 시스템 
# CH10. 내부 
# A1. 다양한 환경에서 Git 사용하기
# A2. 애플리케이션에 Git 넣기 
# A3. Git 명령어

# CRLF, LF
## core.autocrlf
윈도우는 CR/LF 사용, 맥과 리눅스는 LF 만 사용 

    $ git config --global core.autocrlf true
커밋할때 crlf 를 lf 로 변환해주고 체크아웃 할 때 lf 를 crlf 로 변환해주는 기능 

    $ git config --global core.autocrlf input
윈도에서는 crlf 사용, 맥/리눅스에서는 lf 사용 

    $ git config --global core.whitespace trailing-space,space-before-tab,indent-with-non-tab
git diff를 실행하면 컬러로 표시, 
git apply 로 패치 적용할때도 이 설정 이용가능. 

    $ git apply --whitespace=warn <patch>

# 여러개의 git 저장소로 이루어진 프로젝트 관리
> http://pseg.or.kr/pseg/index.php?mid=infouse&document_srl=7337&listStyle=viewer

    git clone c:\repo\projectrepo .
    git submodule add c:\repo\subrepo subrepo 
    git commit -m "add submodule"
    git push

    git clone --recurse-submodules c:\repo\projectrepo .

    .git/config edit
    [receive]
        denyCurrentBranch = warn

    git clone --recurse-submodules c:\repo\projectrepo .
    git log 
    # subrepo 의 해쉬 확인 

    cd subrepo
    git checkout hashcode~~~~~~~
    cd ..
    git commit -am "update subrepo version"
    git push

    git submodule update --recursive 