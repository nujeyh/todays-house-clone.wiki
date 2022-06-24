# 구현한 주요 기능

## 1. 무한 스크롤

- react-intersection-observer 라이브러리 사용

```javascript
// src/pages/Main.js
...

  const _totalPage = useSelector((state) => state.post.totalPage);
  const _currentPage = useSelector((state) => state.post.currentPage);

  const [inViewRef, inView] = useInView();
  const [page, setPage] = useState(_currentPage);
  const [isLoading, setIsLoading] = useState(true);

...

  useEffect(() => {
    setIsLoading(true);
    if (page <= _totalPage) dispatch(getPostPageDB(page));
    dispatch(currentPage(page + 1));
    setIsLoading(false);
  }, [page]);

  useEffect(() => {
    if (inView && !isLoading) {
      setPage((prev) => prev + 1);
    }
  }, [inView, isLoading]);

...

<div ref={inViewRef}></div>

...
```
1. 페이지 하단의 inViewRef element가 보이는 경우 inView 값이 true로 변함
1. inView 가 true이고, 로딩 중이 아닌 경우 page 1씩 증가
1. page 값이 변하면 useEffect 안의 함수 실행
1. totalPage 이하인 경우에만 해당 page GET 요청
1. currentPage를 redux에 저장   
    => 페이지 이동했다 메인으로 돌아와도 이전 데이터부터 이어서 스크롤 가능

```javascript
// src/redux/modules/post.js
// redux middleware
...

export const getPostPageDB = (page) => {
  return async function (dispatch) {
    try {
      const response = await apis.loadPage(page);
      dispatch(totalPage(response.data.totalPages));
      dispatch(getPostList(response.data));
    } catch (error) {
      alert("게시물을 불러오는 중에 오류가 발생했습니다.");
      console.log(error);
    }
  };
};

...

// reducer

...

[GET_POST_LIST]: (state, { payload }) =>
  produce(state, (draft) => {
    if (state.postList.length === 1) draft.postList = payload.postList;
    else draft.postList = [...draft.postList, ...payload.postList];
  }),

...
```
- totalPage 값 저장
- 첫번째 페이지인 경우 initialState 대체
- 두번째 페이지부터 배열 더해줌 (기존 데이터 + 새로 불러온 데이터)

### 게시물 생성, 수정, 삭제하는 경우
- 게시물 생성, 수정, 삭제 시 메인페이지로 이동
- 첫번째 페이지부터 다시 불러오도록 설정 (오늘의집과 동일)

```javascript
// src/redux/modules/post.js
// redux middleware
...

export const addPostDB = (id, formData) => {
  return async function (dispatch) {
    try {
      if (id) {
        await apis.editPost(id, formData);
      } else {
        await apis.addPost(formData);
      }
      dispatch(currentPage(1));
      dispatch(reset());
      dispatch(getPostPageDB(0));
    } catch (error) {
      window.alert("게시물 등록 중에 오류가 발생했습니다.");
      console.log(error);
    }
  };
};

...

// reducer

...

    [CURRENT_PAGE]: (state, { payload }) =>
      produce(state, (draft) => {
        draft.currentPage = payload.page;
      }),

...

    [RESET]: (state) =>
      produce(state, (draft) => {
        draft.postList = initialState.postList;
      }),

...
```

```javascript
// src/pages/PostNewEdit.js

...

dispatch(addPostDB(id, formData)).then(() => navigate("/"));

...
```

## 2. 게시글 작성, 수정

## 3. 게시글 삭제