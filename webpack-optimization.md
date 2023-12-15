# Webpack 최적화

### 코드 분할 (Code Splitting) 적용

초반에 아무 설정도 하지 않았을 때, webpack의 번들링 결과는 아래와 같다.
![initial-state](https://github.com/CH4MD0M/market-project/assets/54847910/7f9417c2-f6b3-4e65-9c3d-c5dfb646cc97)

하나의 번들로 묶으면 초기 로딩 시간이 길어질 수 있기 때문에 작은 청크로 나눠서 로딩 시간을 줄이고, 필요할 때만 특정 리소스를 로드하기위해 최저화하게 되었다.

아래와 같이 splitChunks 옵션을 설정하였다.

```js
// webpack.prod.js
module.exports = {
  // ...

  splitChunks: {
    chunks: 'all',
    cacheGroups: {
      vendors: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendors',
        chunks: 'initial',
        priority: 20,
      },
      appModules: {
        test: /[\\/]src[\\/]/,
        name: 'app-modules',
        chunks: 'initial',
        priority: 15,
      },
      asyncVendors: {
        test: /[\\/]node_modules[\\/]/,
        chunks: 'async',
        reuseExistingChunk: true,
        priority: 10,
        name(module) {
          const packageName = module.context.match(/[\\/]node_modules[\\/](.*?)([\\/]|$)/)[1];
          return `async-${packageName.replace('@', '')}`;
        },
      },
    },
  },
};
```

먼저 초기에 로드되는 모듈들을 하나의 청크로 분리하였다.
```js
vendors: {
  test: /[\\/]node_modules[\\/]/,
  name: 'vendors',
  chunks: 'initial',
  priority: 20,
},
``` 

<br/>

그리고 redux, 레이아웃 컴포넌트 등 초기 로딩에 필요한 컴포넌트들을 하나의 청크로 분리하였다.
```js
appModules: {
  test: /[\\/]src[\\/]/,
  name: 'app-modules',
  chunks: 'initial',
  priority: 15,
},
```

<br/>

마지막으로 비동기적으로 로드되는 라이브러리들에 대해 분리했다. 모듈들의 고유 이름을 청크의 이름으로 사용하여 해당 모듈을 쉽게 식별할 수 있도록 하였다.
```js
asyncVendors: {
  test: /[\\/]node_modules[\\/]/,
  chunks: 'async',
  reuseExistingChunk: true,
  priority: 10,
  name(module) {
    const packageName = module.context.match(/[\\/]node_modules[\\/](.*?)([\\/]|$)/)[1];
    return `async-${packageName.replace('@', '')}`;
  },
},
```

<br/>

### React 동적 임포트 (Dynamic Import)적용
또한 컴포넌트 레벨에서 필요할 때만 특정 컴포넌트를 로드하기 위해 `React.lazy`를 사용해서 동적 임포트를 적용하였다. 그리고 `webpackChunkName`을 추가하여 번들 결과에서 어떤 컴포넌트가 로드되는지 이름을 명확하게 하였다.

```jsx
const HomePage = lazy(() => import(/* webpackChunkName: "home" */ '@pages/HomePage'));
const ProductListPage = lazy(
  () => import(/* webpackChunkName: "productList" */ '@pages/ProductListPage'),
);
const ProductDetailPage = lazy(
  () => import(/* webpackChunkName: "productDetail" */ '@pages/ProductDetailPage'),
);
const CartPage = lazy(() => import(/* webpackChunkName: "cart" */ '@pages/CartPage'));
const LoginPage = lazy(() => import(/* webpackChunkName: "login" */ '@pages/LoginPage'));
const RegisterPage = lazy(() => import(/* webpackChunkName: "register" */ '@pages/RegisterPage'));
```

<br/>

위 설정을 적용한 후 번들링 결과는 다음과 같았다.

![code-splitting-after](https://github.com/CH4MD0M/market-project/assets/54847910/9668df40-f4eb-43dc-a0b2-ab6cc8bb5185)


빌드 시간이 **27초 -> 22초로 감소**하였다.

적용 전 빌드시간|적용 후 빌드시간
:--:|:--:
![initial-state-build-time](https://github.com/CH4MD0M/market-project/assets/54847910/bf156e0f-14ff-4157-a396-00bec1e8232f)|![code-splitting-build-time](https://github.com/CH4MD0M/market-project/assets/54847910/9c0c0ea3-1973-439b-a1ec-66b8c5bc3257)

<br/>

### webpack, babel cache 적용





