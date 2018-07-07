# インストール
```coffee
yarn add -D jest
```

# 使い方
- [`expect`のチートシート](https://github.com/sapegin/jest-cheat-sheet)
```js
describe('テストシナリオ名', () => {
    const value; // ここで宣言などを行い、定義は各メソッド内で行う
    beforeEach(() => {
        // 各`it`の直前に実行される
    });
    afterEach(() => {
        // 各`it`の直前に実行される
    });
    beforeAll(() => {
        // このdescribeで最初の`it`を実行する前に実行される
    });
    afterAll(() => {
        // このdescribeで最後のの`it`を実行した後に実行される
    });
    it('テスト名', () => {
        expect('検証値').toBe('期待結果');
    })
})
describe.only('唯一実行されるテストシナリオ', () => {
    it.only('唯一実行されるテスト', () => { });
})
describe.skip('実行されないテストシナリオ', () => {
    it.skip('実行されないテスト', () => { });
})
```