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
웹 애플리케이션은 초기 로딩 시 모든 컴포넌트를 한 번에 로드하게 된다. 하지만 `React.lazy`를 사용하면 사용자가 실제로 필요로 하는 시점에만 특정 컴포넌트를 로드할 수 있다.

```jsx
// PublicRoutes.tsx

const HomePage = lazy(() => import('@pages/HomePage'));
const ProductListPage = lazy(() => import('@pages/ProductListPage'));
const ProductDetailPage = lazy(() => import('@pages/ProductDetailPage'));
// ...
```

React.lazy로 불러온 컴포넌트는 React.Suspense 컴포넌트로 하위에서 렌더링되어야 한다. React.Suspense는 fallback props를 통해 자식 컴포넌트들이 로드되는 동안 대체 콘텐츠(로딩 스피너, 안내 메시지 등)를 사용자에게 보여줄 수 있다.

```jsx
// App.tsx

const App = () => {
  return (
    <BrowserRouter>
      <Suspense fallback={<LoadingPage />}>
        <Routes>
          {/* public routes */}
          <Route element={<ProtectedRoutes />}>{generateRoutes(PublicRoutes)}</Route>

          // ...

        </Routes>
      </Suspense>
    </BrowserRouter>
  );
};
```

<br/>

### webpackChunkName 설정

Bundlyzer결과|Network 탭
:--:|:--:
![bundle-analyzer](https://github.com/CH4MD0M/market-project/assets/54847910/2e50b152-dc8d-41a0-a8ae-a3050452a9e3)|![network-tab](https://github.com/CH4MD0M/market-project/assets/54847910/b3cf8a73-0362-43ed-8636-6b1fc167801c)

<br/>

여기까지 설정하면 위 이미지처럼 번들링 된 파일명이 해쉬값으로 생성되면서 어떤 파일이 로드되는지 식별하기 어렵다. 따라서 webpackChunkName 주석을 사용해서 filename을 생성하도록 해줘야 한다.

```js
module.exports = {
  // ...
  output: {
    // ...    
    chunkFilename: 'js/[name].[chunkhash:8].chunk.js',
  },
};
```
chunkFilename은 webpackChunkName에 작성된 이름을 가져와서 사용하게 된다.

```jsx
const EditProfilePage = lazy(
  () => import(/* webpackChunkName: "userEditProfile" */ '@pages/user/EditProfilePage'),
);

// ...
```
webpackChunkName을 설정해서 아래와 같은 결과를 얻을 수 있었고 어떤 파일이 로드되는지 쉽게 식별할 수 있었다.

Bundlyzer결과|Network 탭
:--:|:--:
![after-bundle-analyzer](https://github.com/CH4MD0M/market-project/assets/54847910/fe1de78a-5d26-4e1f-bf8d-5f569e9e677b)|![after-network-tab](https://github.com/CH4MD0M/market-project/assets/54847910/2ac8f877-42ff-4246-9d09-0d7a59cd92ff)


<br/>



![code-splitting-after](https://github.com/CH4MD0M/market-project/assets/54847910/9668df40-f4eb-43dc-a0b2-ab6cc8bb5185)


code splitting과 dynamic import를 적용한 후 번들링 결과는 위와 같았고, 빌드 시간이 **26.5초 -> 22.3초로 감소**하였다.

적용 전 빌드시간|적용 후 빌드시간
:--:|:--:
![initial-state-build-time](https://github.com/CH4MD0M/market-project/assets/54847910/bf156e0f-14ff-4157-a396-00bec1e8232f)|![code-splitting-build-time](https://github.com/CH4MD0M/market-project/assets/54847910/9c0c0ea3-1973-439b-a1ec-66b8c5bc3257)

<br/>


# 캐싱 적용
### webpack 캐싱 적용
이미 처리된 모듈이나 파일은 캐시에서 재사용할 수 있어 전체 빌드 프로세스가 빨라지기 때문에 빌드 속도 개선을 위해 webpack과 babel에 cache 옵션을 설정하였다.

기본적으로 dev 모드에서는 `type: memory`가 활성화되고 prod 모드에서는 비활성화 된다. <br/>
하지만, 장기적인 캐시 지속성을 보장하고 반복적인 빌드에서 시간을 절약하기 위해 prod에서 filesystem 캐싱을 적용했다.

```js
// webpack.dev.js
module.exports = merge(common, {
  mode: 'development',
  cache: {
    type: 'memory',
  },
  // ...
};
```

```js
// webpack.prod.js
module.exports = merge(common, {
  mode: 'production',
  cache: {
    type: 'filesystem',
  },
  // ...
};
```

### babel-loader 캐싱 적용
`babel-loader`에서도 캐싱를 활성화할 수 있다. 설정 옵션을 다음과 같이 설정했다.
```js
module.exports = {
  // ...
  module: {
    rules: [
      {
        test: /\.tsx?$/i,
        exclude: /node_modules/,
        loader: 'babel-loader',
        options: {
          cacheDirectory: true,
          cacheCompression: false,
        },
      },
    ],
  },
};
```

#### cacheDirectory

`cacheDirectory`는 기본 값은 `false`다. 이 옵션을 활성화하면 Babel 변환 결과가 지정된 디렉토리(`node_modules/.cache/babel-loader`)에 캐시된다. 이후의 빌드에서 Webpack은 이 캐시를 활용하여 이미 처리된 파일을 다시 컴파일하지 않을 수 있다.

#### cacheCompression
`cacheCompression`의 기본 값은 `true`다. 따라서 캐시 파일을 Gzip으로 압축하는데 이를 비활성화 하였다. 압축을 비활성화하면, 트랜스파일링 프로세스가 더 빨라질 수 있다. 그리고 프로젝트의 규모가 커지면 압축과정이 빌드 시간에 상당한 영향을 미칠 수 있기 때문에 비활성화하는 것이 유리하다고 한다.

캐싱을 적용한 결과, 재빌드를 수행할 때 빌드 시간이 상당히 줄어든 것을 확인할 수 있었다.

![cache-time](https://github.com/CH4MD0M/market-project/assets/54847910/be9b77f7-b050-4e4b-9547-635278c8af0c)
