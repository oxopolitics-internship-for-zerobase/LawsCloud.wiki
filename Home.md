## 영훈 담당

### `<Title />`

- 기능
    - Title - Home(워드클라우드 페이지)으로 이동
    - SearchIcon - 발의안 목로으로 이동

### 단일 워드클라우드 페이지 `<WordCloudPage>`

- props - `setSearch` : 검색어 state를 set하는 함수를 넣어주면 됩니다.
- **하위 컴포넌트**
    - 워드클라우드 섹션 `<WordCloudSection>`
        - `agesAndYears` - 기수별 첫번째 해와 유지 기간을 저장하는 배열
        - props
            - `setSearch` - 검색어 state 관리 함수
            - `size` - 워드클라우드 크기(100 기본값)
            - `elemId` - 워드클라우드를 그릴 상위요소(div)의 id 값
        - 워드클라우드 렌더링 컴포넌트 `<WordCloud>`
        - 연도구분 `<YearSelect>`
        - 의회 기수 선택 `<AgeSelect>`

### 비교 워드클라우드 페이지 `<ComparedWordCloudPage>`

- props - `setSearch` : 검색어 state를 set하는 함수를 넣어주면 됩니다.
- **하위 컴포넌트**
    - 비교 워드클라우드 섹션 `<ComparedWordCloudSection>`
        - props
            - `setSearch` - 검색어 state set 함수
            - `compareNumber` - 비교할 워드클라우드의 갯수
            - `cloudSize` - 각 워드클라우드의 크기(100 기본값)
        - 워드클라우드 섹션 `<WordCloudSection>`
            - `agesAndYears` - 기수별 첫번째 해와 유지 기간을 저장하는 배열
            - props
                - `setSearch` - 검색어 state 관리 함수
                - `size` - 워드클라우드 크기(100 기본값)
                - `elemId` - 워드클라우드를 그릴 상위요소(div)의 id 값
                - 워드클라우드 렌더링 컴포넌트 `<WordCloud>`
                - 연도구분 `<YearSelect>`
                - 의회 기수 선택 `<AgeSelect>`

---

### 인우 담당

- 발의안 목록 모음 `(BillsList)`
- 발의안 목록 디자인 `(Bills)`
    - 페이지네이션 구현 모달 `(PageNationSession)`
- 목록표 엑셀버튼 `(ExcelFilterButton)`

---

### 관우 담당

- 조회수 표시 `(TotalViews)`
    - props
        - `billsId` 선택한 발의안 id (string)
- 댓글수 표시 `(TotalComments)`
    - props
        - `billsId` 선택한 발의안 id (string)
- 발의안 주요 내용 `(BillsContents)`
    - props
        - `billsInformation` 선택한 발의안 정보 (object)
- 발의안 주요내용 Iframe  `(BillsDetail)`
    - props
        - `billId` 검색할 발의안의 id (string)
- 상세검색 (돋보기) 버튼 `(SearchButton)`

---

### 승훈

- 좋아요(하트) 기능 `(ToggleLike)`
- 댓글
    - 댓글 아이디 입력창 `(ReplyId)`
    - 댓글 비밀번호 입력창 `(ReplyPassword)`
    - 댓글 작성창 `(InputReply)`
    - 댓글 삭제 버튼 `(DeleteCommentButton)`
- 댓글창 전체보기 `(ReplyList`)
    - 작성한 댓글 `(Replys)`
    - 댓글 수정 버튼 `(EditReply)`