### 초기 설정

```
git config --global user.name "sober012"
git config --global user.email "sober012@naver.com"
```

### 로컬 저장소 생성
소스가 있는 폴더로 이동한다

```
git init 
```

### 로컬 저장소의 파일 추가

```
git add . 
```

특정 파일(test.txt)이면 
git add test.txt

### 로컬 저장소의 파일 상태 확인
```
git status
```

### 로컬 저장소에 커밋

```
git commit -m '원하는 메세지'
```

### 깃허브 원격 저장소 추가

```
git remote add origin https://github.com/sober012/coding.git
git remote -v
```

### 깃허브에 코드 업로드(push)

```
git branch
git push origin master
```


### 깃허브에 코드 다운로드(pull & fetch)
pull : merge 명령어 사용
fetch : merge 명령어 사용하지 않음

```
git fetch origin
git log --decorate --all --oneline
git diff HEAD origin/master
```

```
git pull origin master
git log --decorate --all --oneline
```

### 깃허브 원격 저장소 clone

```
git clone https://github.com/sober012/coding.git
```

