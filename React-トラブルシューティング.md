# VSCODE
- `Ctrl+@`でターミナルを表示する
- `Auto Close Tag`を入れておくと便利

# create-react-app
## エラー
- 'jsx-a11y/href-no-hash' was not found
  - `yarn remove eslint-plugin-jsx-a11y && yarn add --dev eslint-plugin-jsx-a11y@^5.1.1`
- '' is missing in props validation react/prop-types
  - `npm i -save prop-types`
- ESLint couldn't find the plugin "eslint-plugin-jsx-a11y".
  - `npm i eslint-plugin-jsx-a11y@latest --save-dev`
- Parsing error: Unexpected token =
  - `npm install babel-eslint --save-dev`
  - .eslint.ymlに`parser: babel-eslint`を1行追加
- Component should be written as a pure function react/prefer-stateless-function
  - 該当ソースに`/* eslint react/prefer-stateless-function: 1 */`を1行追加
- "window" is not defined / "documents" is not defined
  - package.jsonに`"globals": { "documents": true, "window": true }`を追加

## jestがうまく動かない
- `jest-cli`を再インスコする。失敗したらもう一度やってみる。
`npm install jest-cli --save`

# eslint
## `react/prefer-stateless-function`
- 一時的に警告止まりにするなら、ソースに直接これを書く。
```js
/* eslint react/prefer-stateless-function: 1 */
```
永久的にオフにするなら、.eslintrc.ymlをこうする
```yml
rules:
  react/prefer-stateless-function:
    - 1
```
ステートを変更する予定がある場合：
```jsx
/* eslint react/prefer-stateless-function: 1 */

class Hello extends React.Component {
  render() {
    return (
      <div className="hellowa">
        <h1>Hello-WA, {this.props.val}</h1>
      </div>
    );
  }
}
Hello.propTypes = {
  val: PropTypes.string,
};
Hello.defaultProps = {
  val: 'your-name',
};
```
ステートを変更しない場合：
```jsx
function Hello({ val }) {
  return (
    <div className="hellowa">
      <h1>Hello-WA, {val}</h1>
    </div>
  );
}
Hello.propTypes = {
  val: PropTypes.string,
};
Hello.defaultProps = {
  val: 'your-name',
};
```
よりモダンに書くなら：
```diff
/* eslint react/prefer-stateless-function: 1 */

class Hello extends React.Component {
+ static defaultProps = { var: 'your-name' };
+ static propTypes = { var: PropTypes.string };
  render() {
    return (
      <div className="hellowa">
        <h1>Hello-WA, {this.props.var}</h1>
      </div>
    );
  }
}
-Hello.propTypes = {
-  var: PropTypes.string,
-};
-Hello.defaultProps = {
-  var: 'your-name',
-};
```