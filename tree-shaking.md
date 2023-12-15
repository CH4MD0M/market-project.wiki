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

### sideEffects 옵션 설정


### lodash 번들 크기 최적화

