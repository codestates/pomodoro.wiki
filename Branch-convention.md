## 👉 branch convention

|종류|사용패턴|특징|
|---|---|--------------------|
|`main`|`main`|프로덕션 스냅샷<br>가장 최신의 배포된 버전|
|`dev`|`dev`|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|`feature`|`feature/이슈번호-테스크카드제목`<br>`feature/1-Login_컴포넌트`|dev에 병합<br>띄어쓰기는 언더바`_`를 사용한다.|
|`hotfix`|`hotfix/이슈번호`<br>`hotfix/#911`|메인에 병합|