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

    // totalPage 이하인 경우에만 해당 page GET 요청
    if (page <= _totalPage) dispatch(getPostPageDB(page));

    // currentPage를 redux에 저장   
    //   => 페이지 이동 후 메인으로 돌아와도 이전 데이터부터 이어서 스크롤 가능
    dispatch(currentPage(page + 1));
    setIsLoading(false);
  }, [page]); // page 값이 변하면 useEffect 안의 함수 실행

  useEffect(() => {
    if (inView && !isLoading) {
      // inView 가 true이고, 로딩 중이 아닌 경우 page 1씩 증가
      setPage((prev) => prev + 1);
    }
  }, [inView, isLoading]);

...

// 페이지 하단의 inViewRef element가 보이는 경우 inView 값이 true로 변함
<div ref={inViewRef}></div>

...
```

```javascript
// src/redux/modules/post.js
// redux middleware
...

export const getPostPageDB = (page) => {
  return async function (dispatch) {
    try {
      const response = await apis.loadPage(page);
      dispatch(totalPage(response.data.totalPages)); // totalPage 값 저장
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

    // 첫번째 페이지인 경우 initialState 대체
    if (state.postList.length === 1) draft.postList = payload.postList;

    // 두번째 페이지부터 배열 더해줌 (기존 데이터 + 새로 불러온 데이터)
    else draft.postList = [...draft.postList, ...payload.postList];
  }),

...
```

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
      dispatch(reset()); // 현재 state를 initialState로 초기화
      dispatch(currentPage(0)); // currentPage 0으로 초기화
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

// redux에서 데이터 모두 처리된 후 페이지 이동
dispatch(addPostDB(id, formData)).then(() => navigate("/"));

...
```

## 2. 게시글 작성, 수정

### 이미지 미리보기

```javascript
// src/pages/PostNewEdit.js
...

const onChangeFile = (event) => {
  const {
    target: { files },
  } = event;
  const file = files[0];

  // 파일 선택 취소한 경우 기존 미리보기 삭제
  if (!file) {
    setPreview(null);
    return false;
  }

  // FileReader 객체 생성
  const reader = new FileReader();

  // preview에 base64 방식으로 인코딩된 데이터 저장
  reader.onloadend = (finishedEvent) => {
    const {
      currentTarget: { result },
    } = finishedEvent;
    setPreview(result);
  };
  reader.readAsDataURL(file);
};

...
```

### 게시물 작성, 수정

```javascript
// src/pages/PostNewEdit.js
...

  const { id } = useParams();

  let post = useSelector((state) => state.post.postOne);
  // id가 없는 경우(새로 작성하는 경우) 이전 값을 가져오지 않도록 한다.
  if (!id) post = null;

...
  
  // 수정으로 진입한다면 해당 게시물의 데이터를 보여준다.
  const sizeRef = useRef(post?.size);
  const typeRef = useRef(post?.type);
  const styleRef = useRef(post?.style);
  const areaRef = useRef(post?.area);
  const fileRef = useRef();
  const contentRef = useRef(post?.content);

  const onSubmit = (event) => {
    event.preventDefault();

    if (!preview || areaRef.current.value === "-1") {
      window.alert("사진과 공간은 필수 항목입니다.");
      return false;
    }

    // 서버에 전송할 FromData 객체 만들기
    const formData = new FormData(event.target);
    // option을 선택하지 않았으면 default 값 추가
    if (sizeRef.current.value === "평수") formData.append("size", "평수");
    if (typeRef.current.value === "주거형태")
      formData.append("type", "주거형태");
    if (styleRef.current.value === "스타일") formData.append("style", "스타일");

    dispatch(addPostDB(id, formData)).then(() => navigate("/")); 
  };
```

```javascript
// src/redux/modules/post.js
...

export const addPostDB = (id, formData) => {
  return async function (dispatch) {
    try {
      if (id) { // id 가 존재하면 PUT 요청
        await apis.editPost(id, formData);
      } else { // id 가 존재하지않으면 POST 요청
        await apis.addPost(formData);
      }
...
```
## 3. 게시글 삭제

```javascript
// src/pages/Detail.js
...

  const onClickDelete = () => {
    const yes = window.confirm("정말로 삭제하시겠습니까?");
    if (yes) {
      dispatch(deletePostDB(params.id)).then(() => navigate("/"));
    }
  };

...
```

```javascript
// src/redux/modules/post.js
...

export const deletePostDB = (id) => {
  return async function (dispatch) {
    try {
      await apis.deletePost(id);

      dispatch(currentPage(0));
      dispatch(reset());
    } catch (error) {
      alert("게시물 삭제 중에 오류가 발생했습니다.");
      console.log(error);
    }
  };
};

...
```