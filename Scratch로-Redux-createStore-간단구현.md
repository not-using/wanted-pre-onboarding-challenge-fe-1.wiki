# Redux 이해하기
[기본학습](https://github.com/notusing11/wanted-pre-onboarding-challenge-fe-1/wiki/Redux-%EA%B8%B0%EB%B3%B8-%ED%95%99%EC%8A%B5)

## [Redux 코드](https://github.com/reduxjs/redux/blob/master/src/createStore.ts) 분석 후 Scratch로 createStore 구현해보기
공식문서를 참고하여 코드의 내용을 scratch 로직으로 변환시켜보았습니다. 

[Scratch 프로젝트 링크](https://scratch.mit.edu/projects/788467292)

## 스크린샷 및 코드와의 비교
### createStore
<img width="512" alt="createStore" src="https://user-images.githubusercontent.com/74622889/212544868-8d05559d-174c-49aa-94fc-5d16af373345.png">
<img width="564" alt="image" src="https://user-images.githubusercontent.com/74622889/212544772-71e8ca11-1b97-4250-b8c8-2983beba8138.png">

- INIT type action으로 dispatch를 호출하여 state 초기화 후 
- 여러 메서드를 저장한 store 반환 

### store.dispatch
<img width="512" alt="dispatch" src="https://user-images.githubusercontent.com/74622889/212545363-09d8bcbf-4a91-4136-855e-441f7dc623c2.png">
<img width="638" alt="image" src="https://user-images.githubusercontent.com/74622889/212544691-635fdd18-e460-4d54-b322-666b74cdf808.png">

- currentState를 currentReducer로 갱신
- 상태 변화 후에 구독중인 리스너들을 실행

### store.subscribe
<img width="742" alt="image" src="https://user-images.githubusercontent.com/74622889/212545835-584184cc-4a7e-4875-8d95-2032254e5194.png">
<img width="629" alt="image" src="https://user-images.githubusercontent.com/74622889/212544682-387f9b6e-5e2e-4db9-9549-eadd52911048.png">

- ensureCanMutateNextListeners: nextListener를 currentListeners를 얕은 복사


### store.getState
<img width="541" alt="getState" src="https://user-images.githubusercontent.com/74622889/212544160-5960316d-9a1c-4be9-8de1-7eecf070457c.png">
<img width="554" alt="image" src="https://user-images.githubusercontent.com/74622889/212544674-f27359fb-0bb1-4d5f-a853-870d965c57a1.png">


- 저장된 currentState 반환
- dispatch 내부에서 getState 호출되지 않도록 보호되어 있음

### store.replaceReducer
<img width="340" alt="image" src="https://user-images.githubusercontent.com/74622889/212545990-dc8ad573-0e90-4727-bca4-47b10c919b0c.png">
<img width="593" alt="image" src="https://user-images.githubusercontent.com/74622889/212544703-1c96120d-b096-45f6-b80c-7a31cfb67355.png">

- currentReducer 교체 후
- currentState도 REPLACE type action으로 초기화
- 새로운 store 반환