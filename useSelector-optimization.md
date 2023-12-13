# useSelector 최적화

- [해당 PR 링크](https://github.com/CH4MD0M/market-project/pull/44)

<br/>

### 최적화 배경
상품 목록의 필터기능을 `redux-toolkit`으로 전역 상태 관리를 하는데 불필요한 렌더링이 발생하는 것을 발견했다. AttributesFilter만 변경하였는데 다른 모든 필터들이 렌더링되는 것을 확인하였다.

<img width="1680" alt="useSelector-before" src="https://github.com/CH4MD0M/market-project/assets/54847910/08f32133-d2cb-421d-9a33-5f9bc081b261">

<br/>

```js
const AttributesFilter = () => {
  const { categories } = useAppSelector((state) => state.category);
  const { attrsFromCategory, attrsFilter, categoryFilter } = useAppSelector((state) => state.filter);

  // ...

};
```

위 코드처럼 AttributesFilter에서 뿐만 아니라 다른 필터 컴포넌트에서도 `useSelector`를 무분별하게 구조분해 할당으로만 사용했기 때문에 발생한 문제였다. <br/>
객체는 참조 값에 의해 비교가 되기 때문에 값이 변경되지 않아도 매 렌더링마다 새로운 객체가 생성되고 이는 항상 변경되었다고 간주되어 불필요하게 렌더링이 발생하는 것이다.

<br/>

### 해결과정

```js
const AttributesFilter = () => {
  const categories = useAppSelector((state) => state.category.categories);
  const attrsFromCategory = useAppSelector((state) => state.filter.attrsFromCategory);
  const categoryFilter = useAppSelector((state) => state.filter.categoryFilter, shallowEqual);
  const attrsFilter = useAppSelector((state) => state.filter.attrsFilter, isEqual);

  // ...

};
```

<br/>

이를 해결하기 위해 위 코드처럼 useSelector를 여러 번 사용하여 선택한 상태가 최소화 되도록 하였다. 그리고 적절히 shallowEqual과 equalityFn을 사용해서 객체를 관리할 수 있도록 했다. <br/>
그 결과, 이전과 다르게 AttributesFilter를 변경했을 때 다른 변경되지 않은 필터들은 렌더링 되지 않게 되었다.
<img width="1680" alt="useSelector-after" src="https://github.com/CH4MD0M/market-project/assets/54847910/86a3fc08-8525-4c19-95d1-f61952f4987b">

위 내용과 관련해서 [블로그](https://chamdom.blog/useselector-optimization/)에 정리해 두었다.