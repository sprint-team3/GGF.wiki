<html>
<body>
<!--StartFragment--><blockquote>
<p>Commit Messge 구조</p>
</blockquote>
<p>커밋 메시지는 제목 파트만 적용하며 <code>한글</code>로 작성합니다.</p>
<pre><code>type: subject ⭕️

body ❌

footer ❌
</code></pre>
<blockquote>
<p>Commit Type</p>
</blockquote>
<p>타입의 첫 문자는 <code>소문자</code>로 작성합니다.</p>
<pre><code class="language-jsx">feat: 버튼 컴포넌트 구현
</code></pre>

Type | Description
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 코드 리팩토링
style | 코드 스타일, 포맷팅 수정
docs | 문서(주석) 추가 및 수정
chore | 패키지 매니저 수정 ex) .gitignore
design | UI 스타일 파일 추가 및 수정
build | 빌드 관련 파일 수정
remove | 파일 삭제
ci | CI관련 수정
test | 테스트 코드 추가 및 수정
release | 버전 릴리즈


<blockquote>
<p>Subject</p>
</blockquote>
<p>제목은 최대 50글자가 넘지 않도록 하고 특수기호 및 이모지 사용을 금지합니다.</p>
<p>명령형으로 작성합니다.</p>
<blockquote>
<p>Commit 단위</p>
</blockquote>
<p>커밋 단위를 고려하여 작성합니다.</p>
<pre><code>커밋 1: UI 구현 + SCSS 스타일
커밋 2: utils
커밋 3: hooks
</code></pre>
<ul>
<li>UI 구현 + SCSS 스타일 하나의 커밋으로 묶일 수 있습니다.</li>
<li>이외의 파일은 다른 커밋 단위입니다.</li>
</ul>
<blockquote>
<p>Commit 할 때 주의할 점</p>
</blockquote>
<p><code>git add .</code> 와 같이 한 번에 커밋 하려는 행동을 금지합니다.</p>
<p>스테이징 된 파일은 한 번 더 확인 후 커밋 합니다.</p>
<p>❌ 안 좋은 커밋</p>
<pre><code class="language-jsx">feat: &quot;커스텀 훅 생성&quot;
</code></pre>
<p>⭕️ 좋은 커밋</p>
<pre><code class="language-jsx">feat: &quot;토글 관련 전역 커스텀 훅 생성&quot;
</code></pre>
<p>tool 사용하지 않고 vscode terminal을 사용하여 커밋 합니다.</p>
<!-- notionvc: b1523afc-a777-4e16-8afb-8d229ad4e1a8 --><!--EndFragment-->
</body>
</html>### # 