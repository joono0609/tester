## 4. 화면(라우트) 구성

| 주소 | 화면 | 설명 |
|---|---|---|
| `/` | HomePage | 정리마당 홈으로 최근 계시글 5개 표시 |
| `/boards` | BoardListPage | 목록, 상태 필터, 검색 |
| `/boards/new` | BoardCreatePage | 신규등록 폼 |
| `/boards/:id` | BoardDetailPage | 상세 조회, 삭제 |
| `/boards/:id/edit` | BoardEditPage | 수정 폼 |
| `/about` | AboutPage | 정리마당 소개 |
| `*` | NotFoundPage | 잘못된 페이지 |

```mermaid

graph LR
    NAV[Navbar] -->|홈| H[/]
    NAV -->|게시판| L[/boards]
    NAV -->|글쓰기| C[/boards/new]
    NAV -->|소개| A[/about]

    H -->|전체 보기| L
    H -->|제목 클릭| D[/boards/:id]
    L -->|제목 클릭| D
    L -->|글쓰기 버튼| C
    C -->|등록 완료| D
    D -->|수정 버튼| E[/boards/:id/edit]
    E -->|수정 완료| D
    D -->|삭제 완료| L
    X[잘못된 주소] --> NF[NotFound *]
    NF -->|홈으로| H
    NF -->|게시판으로| L

```

### 정리마당 배포페이지 결과 화면
