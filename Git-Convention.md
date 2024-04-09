> 브랜치 규칙
>

- 기능 단위로 브랜치를 분기한다.
- 브랜치명을 통일한다 → `feat/login/이름`
    
    ```jsx
    $ git checkout -b feat/login/heesoo dev
    ```
    
- merge된 브랜치는 삭제한다. 
    
    ```jsx
    $ git merge --no-ff feat/login/heesoo
    $ git branch -d feat/login/heesoo
    ```

> conflict 해결
>
- 리모트에서 컨플릭트를 해결하지 않습니다.
- 머지 커밋을 생성하지 않습니다.
- feature 브랜치에서 리베이스를 받은 후, 커밋을 --force하여 리모트 브랜치로 push합니다.

> git 규칙
>

- git commit 및 push 전에는 `git pull --rebase origin dev`를 반드시 실행하여, 최신화된 dev 소스를 가져온다.
- PR은 dev에 리베이스 방식으로 머지한다.
- dev에 PR을 머지할 시 머지한다고 반드시 팀 채널에 채팅을 남긴다.
- conflict가 났을 경우 즉시 팀 채널 채팅을 남겨 상황을 공유한다.
- `git add .` 명령어는 가급적이면 사용하지 않는다.

> git commit 전 확인할 사항
- 파일을 올바른 디렉토리에 위치시켰는지
- 디렉토리명과 파일명 대소문자가 잘 맞는지
- console.log()와 의미없는 주석을 지웠는지
- mixin을 올바르게 사용했는지
- px 대신 rem을 사용하였는지
- 컴포넌트 import시 절대 경로를 사용했는지, 내부 파일은 상대경로를 사용했는지
- 미리 git pull --rebase origin dev를 했는지
- 상수 객체의 변수는 대문자로 선언했는지
- 커밋의 단위가 적절한지
- vscode 내장 터미널에서 `git commit -m` 명령어로 커밋을 남기고 있는지