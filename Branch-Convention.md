- 기능 단위로 브랜치를 분기해 주세요.
- 이름을 통일해 주세요 → `feature/login/이름`
    
    ```jsx
    $ git checkout -b feature/login/heesoo dev
    ```
    
- merge된 브랜치는 삭제해 주세요. 
    
    ```jsx
    $ git merge --no-ff feature/login/heesoo
    $ git branch -d feat/login/heesoo
    ```