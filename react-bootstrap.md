# インストール
```coffee
yarn add react-bootstrap react-helmet
```
- 必要に応じて
```coffee
yarn add react-router-bootstrap
```

# 導入例
1. `layouts`フォルダを作る。
2. そのフォルダの中に`index.jsx`を作り以下をコピペ
```jsx
import React from 'react';
import Helmet from 'react-helmet';
export default () => (
    <Helmet
        link={[
            {
                rel: 'stylesheet',
                href: 'https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css'
            }
        ]}
    />
);
```
3. トップとなるjsxコードに以下を追記
```jsx
// 宣言部に
import Layouts from '../index';
// render内に
<Layouts />
```