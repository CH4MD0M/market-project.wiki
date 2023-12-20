# Tree shaking 적용

### babel 설정 변경
미사용 코드를 제거함으로써 최종 번들의 크기를 줄이고, 웹 애플리케이션의 로딩 시간을 단축시키기 위해서 트리 쉐이킹을 적용하게 되었다.

```json
{
  "presets": [
    ["@babel/preset-env", { "modules": false }],
   ],
}
```

먼저, `@babel/preset-env`에 `"modules": false`를 설정한다. **modules를 false로 하면 import, export은 require, module.exports로 바뀌지 않게된다.**

트리 쉐이킹은 ES6 모듈 구문을 이용하여 사용하지 않는 코드를 제거하는 기법이다. ES6 모듈은 정적 구조를 가지고 있어, 컴파일 시간에 어떤 모듈이 실제로 사용되고 있는지 정확히 파악할 수 있다. 반면, CommonJS 모듈 시스템(require 및 module.exports)은 런타임에 모듈을 로드하기 때문에, 컴파일 시간에는 어떤 부분이 사용되는지 정확히 알 수 없다.

따라서, @babel/preset-env에서 "modules": false를 설정하면, 원래의 ES6 모듈 구문이 유지되어 트리 쉐이킹을 수행할 수 있게 되는 것이다.

<br/>

### sideEffects 속성 설정
package.json 파일의 `sideEffects` 속성을 통해 모듈이 **부수 효과(side effects)** 가 있는 모듈을 여부를 명시할 수 있다.

여기서 **부수 효과(side effects)** 는 모듈이나 특정 코드가 실행될 때 어플리케이션에 영향을 미치는 것을 의미한다. 부수효과를 갖고 있는 모듈이나 코드를 트리 쉐이킹을 통해 제거하면 이 부수 효과가 사라지게 되어 어플리케이션의 정상적인 작동에 문제가 생길 수 있다.

<br/>

#### 부수효과(sideEffects)가 없을 때
```json
{
  "sideEffects": false,
}
```
위 설정은 해당 모듈이 부수 효과가 없음을 나타낸다. 즉, 모듈의 코드가 실행되지 않아도 어플리케이션의 동작에 영향을 미치지 않는다는 의미다. 이 경우, webpack은 트리 쉐이킹을 통해 사용되지 않는 코드를 제거하게 된다.

<br/>

#### 부수효과(sideEffects)가 있을 때
위에서 설명한 것처럼 부수효과를 갖는 코드를 제거하게 되면 애플리케이션 동작에 영향을 주게된다. 따라서 이를 명시적으로 webpack에게 알려 트리쉐이킹 과정에서 제거되지 않도록 해야한다. CSS 스타일시트를 임포트하는 것과 같은 코드가 이에 해당될 수 있다.

sideEffects 속성에 추가한 것은 심지어 코드에서 직접 참조되지 않더라도 제거되지 않는다.

```json
{
  "sideEffects": [
    "*.css",
    "*.scss"
  ],
}
```
`"sideEffects": ["*.css", "*.scss"]`를 설정해서 webpack은 .css 및 .scss 파일을 트리쉐이킹 과정에서 제거하지 않도록 했다.


<br/>

### lodash 번들 크기 최적화
`lodash` 라이브러리는 commonJS 형식으로 작성되어 있어서(ES6 모듈 형식이 아니기 때문에) 트리쉐이킹이 적용되지 않는다. 따라서 사용하지 않는 모듈도 불러오게되어 번들 크기가 불필요하게 커지는 상황이 발생했다.

![treeshaking-before](https://github.com/CH4MD0M/market-project/assets/54847910/54bcedf1-eeac-4c03-b9de-9cb42994046d)

이를 해결하는 방법에는 `lodash-es`를 설치하는 방법이 있다. 이 라이브러리는 ES6 모듈 형식을 사용하여 개별 함수들을 모듈로 분리함으로써, 트리쉐이킹을 지원한다.

하지만 lodash를 사용할 때보다 번들 크기가 소폭 증가하였고, lodash 라이브러리에서 필요한 함수만 선택적으로 사용하는 체리피킹(cherry picking) 방식을 적용해보니, 결과적으로 lodash-es와 큰 차이가 없었다. 따라서, lodash 라이브러리를 체리피킹하여 사용했다.

```js
// before
import { debounce } from 'lodash';

// after
import debounce from 'lodash/debounce';
```

위 처럼 적용한 결과, **98 -> 29kb** 로 번들 크기가 감소했다.

![treeshaking-after](https://github.com/CH4MD0M/market-project/assets/54847910/745b89d8-d03f-48e6-90e9-b817a133cf04)

