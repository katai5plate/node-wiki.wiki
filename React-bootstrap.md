# react-bootstrap
## インストール
```coffee
yarn add react-bootstrap react-helmet
```
## 導入例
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
## 使用例
```jsx
import React from 'react';
import Layouts from '../index';

import { Button } from 'react-bootstrap'

export default () => (
    <div>
        <Layouts />

        <Button>はろーはろー</Button>

    </div>
);
```
## 公式リファレンス
- [コンポーネント](https://v4-alpha.getbootstrap.com/components/alerts/)

# react-router-bootstrap
## インストール
```coffee
yarn add react-router-bootstrap
```
## 使用例
### Buttonのhrefがrouterの影響を受けないようにする
```html
<Button href="/foo/bar">Foo</Button>

<!-- ↓ -->

<LinkContainer to="/foo/bar">
  <Button>Foo</Button>
</LinkContainer>
```