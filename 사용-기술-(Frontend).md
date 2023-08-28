# wiki 내용

## Pre-Loading

```jsx
export function preloadImage(src = null) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = function () {
      resolve(img);
    };
    img.onerror = img.onabort = function () {
      reject(src);
    };
    img.src = src;
  });
}
```

이미지 파일의 소스링크를 prop으로 받아 img.src에 넣어준 promise 객체를 활용해 사용자의 브라우저에 이미지를 미리 캐싱합니다.

```jsx
const [preLoadData, setPreLoadData] = useState([]);

  function preloadImages() {
    preLoadData.forEach((ele) => {
      ele.forEach((item) => window.requestIdleCallback(() => preloadImage(item.imgUrl)));
    });
  }
```

프리로딩할 데이터를 `setPreLoadData`로 `useState`에서 관리하며 이 데이터들을 `requestIdelCallback()` 함수를 사용하여 사용자의 호출을 방해하지 않으며 메인 스레드가 비어있을때 이미지를 프리로딩하는 방식으로 구현하였습니다.
<br/> <br/> <br/>

## CreatePortal

기존 modal을 띄울때 만든 부모의 위치에 구속되어 위치 조절이 쉽지 않았습니다.

여러 구글링을 통해 `createPortal()`이라는 함수를 알게되어 적용하였습니다.

prop으로 내용과, 위치를 전달하는 방식으로 사용하는데

```jsx
function Layout() {
  return (
    <StWrapper>
      <StContainer id={"modal"}>
        <Header />
        <Outlet />
        <Footer />
      </StContainer>
    </StWrapper>
  );
}
```

위치는 위의 id값으로 저장한 “modal”로 찾은 `DOM element`로 전달하여 사용합니다.

```jsx
return createPortal(
    <ModalContainer>
			...
    </ModalContainer>,
    document.getElementById(modalPosition="modal")
  );
```

`createPortal()`을 활용하여 Modal의 위치를 자유자재로 선정할 수 있었습니다.

<br/> <br/> <br/>
## 상태관리 - props drilling

![image](https://github.com/softeerbootcamp-2nd/A5-Idle/assets/39405559/c757de11-f5a9-406d-bc66-8eb280692c8a)

props drilling을 해결하기 위해 중앙 집중식 state 관리 방법에 redux와 같은 라이브러리도 있지만, 

리액트 내에서 지원하는 `useContext`, `useReducer Hook`을 이용해 동일한 방식으로 해결할 수 있다.

useContext에서 필요한 개념은 3가지다. 

- createContext

```jsx
import { createContext } from "react";

export const carContext = createContext();
```

context 객체를 생성하고

- Provider

```jsx
<carContext.Provider value={{ car, dispatch }}>
	{children}
<carContext.Provider/>
```

생성된 carContext를 하위 컴포넌트에게 전달하면

- Consumer

```jsx
import { useContext } from "react";
import { carContext } from "../store/context";

const { car, dispatch } = useContext(carContext);
```

하위 컴포넌트에서 carContext의 변화를 감지하고, value 값들을 사용할 수 있다.

이 `useContext`와 `useReducer`를 동시에 사용할 경우 redux의 동작 방식을 흉내낼 수 있다.

- useReducer의 사용 방법은 다음과 같다.

```jsx
import { useReducer } from "react";

const [car, dispatch] = useReducer(carReducer, globalCar);
```

첫 번째 파라미터는 reducer, 두 번째 파라미터는 초기 state를 넣어준다. 생성한 car, dispatch를 context의 provider의 value 값으로 넣어줌으로써 하위 컴포넌트에서 사용 가능해진다.

- 첫 번째 파라미터에 들어가는 reducer는 상태를 변경시키는 로직이다.

```jsx
export function carReducer(car, { type, payload }) {
  switch (type) {
    case CHANGE_TRIM:
      return { ...car, trim: payload };

    case CHANGE_EXTERIOR_COLOR:
      return {
        ...car,
        color: {
          exterior: payload,
          interior: car.color.interior,
        },
      };

    case CHANGE_INTERIOR_COLOR:
      return {
        ...car,
        color: {
          exterior: car.color.exterior,
          interior: payload,
        },
      };

    case CHANGE_ENGINES:
      return {
        ...car,
        detail: {
          engines: payload,
          drivingMethods: car.detail.drivingMethods,
          bodyTypes: car.detail.bodyTypes,
        },
      };

    case CHANGE_DRIVING_METHODS:
      return {
        ...car,
        detail: {
          engines: car.detail.engines,
          drivingMethods: payload,
          bodyTypes: car.detail.bodyTypes,
        },
      };

    case CHANGE_BODY_TYPES:
      return {
        ...car,
        detail: {
          engines: car.detail.engines,
          drivingMethods: car.detail.drivingMethods,
          bodyTypes: payload,
        },
      };
  }
}
```

type과 payload를 인자로 받아 type별로 해당하는 로직을 수행하여 새로운 상태를 반환한다.

- 상태를 변화시키고자 할 때는 다음과 같이 dispatch를 사용한다.

```jsx
import { useContext } from "react";
import { carContext } from "../../../store/context";

const { car, dispatch } = useContext(carContext);

dispatch({
      type: CHANGE_EXTERIOR_COLOR,
      payload: { exteriorId: id, name: name, price: price },
    });
```

distpach는 어떠한 액션을 발생시키는 함수라고 이해하고, type과 payload를 넣어주면 정의해둔 reducer에서 이를 처리하여 결과적으로 상태가 변하게 된다.

- 주의할 점 - useReducer는 로직 순서를 보장하지 않는다

```jsx

function clickCheck() {
    const payload = {
      selectFunctions: [],
    };
    state.selectedOption.map((item) => {
      payload.selectFunctions.push({ functionId: item });
    });
  clickExit(2500);
  stateDispatch({ type: SET_SHOWOPTION_ALERT, payload: true });
  stateDispatch({ type: SET_SELECTED_OPTION, payload: [] });
  const result = await getWithQueryAPI(PATH.FIND.SUBMIT, {
    trimId: state.tempCar.trim.trimId,
    selectFunctions: state.selectedOption,
  });
  state.tempCar.option.additional = [];
  result.forEach((item) => {
    stateDispatch({ type: PUSH_OPTION_ALERT, payload: item.optionName });
    state.tempCar.option.additional.push({
      optionId: item.optionId,
      name: item.optionName,
      price: item.optionPrice,
    });
  });  
  dispatch({ type: CHANGE_ALL, payload: state.tempCar });
}
```

만약 다음과 같이 여러 개의 dispatch를 사용할 때 stateDispatch({ type: PUSH_OPTION_ALERT, payload: item.optionName }); 이후에 dispatch({ type: CHANGE_ALL, payload: state.tempCar });이 실행이 보장되지 않는다. (비동기 방식으로 처리되기 때문에)

- 따라서 다음과 같이 수정하여 로직 순서를 보장해주어야 한다.

```jsx
async function postFunc() {
    const payload = {
      selectFunctions: [],
    };
    state.selectedOption.map((item) => {
      payload.selectFunctions.push({ functionId: item });
    });
    stateDispatch({ type: SET_SELECTED_OPTION, payload: [] });
    const result = await getWithQueryAPI(PATH.FIND.SUBMIT, {
      trimId: state.tempCar.trim.trimId,
      selectFunctions: state.selectedOption,
    });
    state.tempCar.option.additional = [];
    result.forEach((item) => {
      stateDispatch({ type: PUSH_OPTION_ALERT, payload: item.optionName });
      state.tempCar.option.additional.push({
        optionId: item.optionId,
        name: item.optionName,
        price: item.optionPrice,
      });
    });
  }
async function clickCheck() {
  clickExit(2500);
  stateDispatch({ type: SET_SHOWOPTION_ALERT, payload: true });
  await postFunc();
  dispatch({ type: CHANGE_ALL, payload: state.tempCar });
}
```
<br/> <br/> <br/>
## 이미지 360회전

```jsx
const [currentImg, setCurrentImage] = useState(0);

data[0]?.carImgUrls?.map((item, idx) => 
(<StImage alt={"ItemImg"} key={idx} src={item.imgUrl} 
$display={currentImg === idx} />))
```

백엔드와의 통신으로 받은 60장의 이미지를 현재 보여줄 index를 `currentImg`로 state 관리를 하며  `$display` 속성을 변화시켜 이미지를 보여줍니다.

```jsx
function turnCar(e) {
    if (isMouseDown && e.clientX != beforeX) {
      if (e.clientX - beforeX > 2) {
        turnRight();
        setBeforeX(e.clientX);
      } else if (beforeX - e.clientX > 2) {
        turnLeft();
        setBeforeX(e.clientX);
      }
    }
  }
```

```jsx
function turnLeft() {
    if (currentImg === imgCount) {
      setCurrentImage(0);
    } else {
      setCurrentImage((before) => before + 1);
    }
  }
  function turnRight() {
    if (currentImg === 0) {
      setCurrentImage(imgCount);
    } else {
      setCurrentImage((before) => before - 1);
    }
  }
```

마우스의 클릭 유무를 체크한 후, 이전의 마우스속성의 x값과 이동후의 x값을 비교하여 좌우 이동을 구분하며 각각의 함수를 호출하여 이미지를 변경하는 방식으로 구현하였습니다.
<br/> <br/> <br/>
## LazyLoading & Suspense

Lazy Loading은 코드를 분할해서 모든 컴포넌트가 번들링 된 파일을 받는것이 아니라 필요할때 동적으로 컴포넌트를 불러오는 기법입니다.

```jsx
// 기존 import 방식
// import TrimPage from "../pages/trimPage";
// import DetailModelPage from "../pages/detailModelPage";

// LazyLodaing import 방식
const TrimPage = React.lazy(() => import("../pages/trimPage"));
const DetailModelPage = React.lazy(() => import("../pages/detailModelPage"));
```

파일을 필요할때 동적으로 받아오도록 `React.lazy()` 를 통해 동적으로 import 한 후

```jsx
<Suspense fallback={<Loading />}>
        <Routes>
          <Route path="/" element={<MainPage />} />
						...
          <Route path="/error" element={<ServerErrorPage />} />
        </Routes>
</Suspense>
```

`<Suspense>` 로 감싸 `fallback`의 인자로 로딩중에 대체로 보여줄 컴포넌트 및 함수를 활용하여 로딩 페이지 및 컴포넌트를 구현하였습니다.
<br/> <br/> <br/>
## ErrorBoundary

```jsx
class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = {
      hasError: false,
    };
  }
...
```

ErrorBoundary를 컴포넌트로 클래스를 구현한 후, private 변수로 hasError를 선언해주었습니다.

```jsx
...
static getDerivedStateFromError(error) {
    return { hasError: true };
  }
setError(bool) {
    return { hasError: bool };
  }
...
```

error가 발생하면 `getDerivedStateFromError(error)`를 통해내부 hasError를 true로 바꾸어 주어 

```jsx
render(setError) {
    if (this.state.hasError) {
      return <ServerErrorPage setError={setError} />;
    }

    return this.props.children;
  }
```

`render(setError)`로 원하는 컴포넌트 및 페이지를 렌더링 하는 방식으로 `ErrorBoundary` 를 구현하였습니다.

```jsx
<ErrorBoundary>
     <Routes>
			...
     </Routes>
</ErrorBoundary>
```

에러 예외처리를 하고싶은 페이지를 `ErrorBoundary`로 감싸주어 통신 에러 발생시에 `ServerErrorPage` 컴포넌트가 렌더링 되도록 구현하였습니다.