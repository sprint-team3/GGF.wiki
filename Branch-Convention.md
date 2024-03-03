- 기능 단위로 브랜치를 분기한다.
- 브랜치명을 통일한다 → `feature/login/이름`
    
    ```jsx
    $ git checkout -b feature/login/heesoo dev
    ```
    
- merge된 브랜치는 삭제한다. 
    
    ```jsx
    $ git merge --no-ff feature/login/heesoo
    $ git branch -d feat/login/heesoo
    ```