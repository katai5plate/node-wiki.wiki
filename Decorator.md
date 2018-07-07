# VSCODEで使えるようにする
1. `jsconfig.json`をルートに置き、以下のように定義する
```json
{
  "compilerOptions": {
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "module": "amd",
    "target": "ES6" 
  }
}
```
2. 開き直す