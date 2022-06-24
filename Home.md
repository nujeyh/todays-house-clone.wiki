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
- 페이지 하단의 inViewRef element가 보이는 경우 inView 값이 true로 변함
- inView 가 true이고, 로딩 중이 아닌 경우 page 1씩 증가
- page 값이 변하면 useEffect 안의 함수 실행
- 해당 page GET 요청, currentPage를 redux에 저장