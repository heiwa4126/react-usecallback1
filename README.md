# react-usecallback1

useCallback を使うサンプル。

[React useCallback Hook](https://www.w3schools.com/react/react_usecallback.asp)
にあったやつ。
count の+を押すと、Todos まで再レンダリングされてしまう。

App2 が望ましい実装。

- useCallback してないインライン関数
- function
- 無名関数

全部ダメ。クラスコンポーネントはまだ不明。

さらに
[意味のない useCallback とその理由と解消法 - Qiita](https://qiita.com/jonakp/items/0db6fb9e75edcec875b2)
のサンプル追加。Bpp3 参照。

## 要は

memo になってるコンポーネントに
props で関数オブジェクトを渡してるとき
その渡す関数オブジェクトを useCallback にしとかないと
memo が効かなくなるよ、ということ。

## 実行

```sh
vp i
vp dev
vp build && vp preview
```
