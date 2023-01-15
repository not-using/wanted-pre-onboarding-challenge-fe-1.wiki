## 기본 개념

### [Redux 시작하기](https://ko.redux.js.org/introduction/getting-started#%EA%B8%B0%EB%B3%B8-%EC%98%88%EC%A0%9C)
- 상태 트리를 하나의 저장소 store의 객체 트리에 저장
- 상태 트리를 변경하기 위해서는 어떤 변화가 일어날지 서술하는 객체 액션 action을 보내야 함
- 액션이 상태트리를 변경할지 명시하는 리듀서 reducers 작성 필요
`(state, action) => state`

```tsx
import { createStore } from 'redux'

// reducer 정의
function counter(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1
    case 'DECREMENT':
      return state - 1
    default:
      return state
  }
}

// store 생성
let store = createStore(counter)

// action 객체를 보내서 상태 변화
store.dispatch({ type: 'INCREMENT' }) // state.getState() -> 1
store.dispatch({ type: 'INCREMENT' }) // state.getState() -> 2
store.dispatch({ type: 'DECREMENT' }) // state.getState() -> 1
```

### [Redux 핵심 튜토리얼, 개요 및 개념](https://ko.redux.js.org/tutorials/essentials/part-1-overview-concepts#redux-terms-and-concepts)
전역 상태를 포함하는 단일 중앙 집중식 형태

- 상태는 불변성을 가짐
    - 기존 상태를 수정할 수 없고 새로운 복제를 반환해야
- reducer의 이름은 [Array.reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) 에서 따옴
    - array.reduce의 콜백함수 → redux의 reducer
    - 이전 결과 state를 현재 항목action을 이용해서 새 상태값을 결정
- `store.getState()`: 현재 상태값 반환
- `store.dispatch()`: 액션을 인자로 리듀서 호출
- selectors:  상태의 일부를 추출하는 함수, 반복되는 로직을 피하기 위한 커스텀 함수

```tsx
const selectCounterValue = state => state.value

const currentValue = selectCounterValue(store.getState()) // currentValue -> 2
```


## [Store](https://ko.redux.js.org/api/store) 자세히 보기
전체 상태 트리를 가지는 저장소

몇가지 메서드가 들어있는 객체 NOT CLASS!

### getState()

- 현재 상태 트리 반환
- reducer가 마지막으로 반환한 값

### dispatch(action)

- 상태 변화 트리거

### subscribe(listener)

- dispatch가 호출되어 상태가 변경될 때마다 실행될 listener 추가
- listener 안에서 getState() 호출 가능
- listener 안에서 dispatch 호출은 무한 루프 가능성있음
- 구독 해제하는 함수 반환

### replaceReducer(reducer)
- reducer를 갱신
