標準入力のdataイベントで文字列を受け取る時は、末尾のNULL文字に気をつける
-------------------------------------------------------------

```javascript
process.stdin.on('data', buffer => {
  // 処理
});
```

これは、標準入力から値を受け取って処理を行うコードです。
`buffer` には、前回Enterキーが押された後から、今回Enterキーが押されるまでの、
今回のEnterを含む値が格納されています。

> なお、Enterを押さなくても、入力がバッファサイズの最大に到達した時も処理が実行されるようです。

この `buffer` から文字列を作るには、`buffer.toString()` として改行文字を除去すればいい……
と思ってましたが、違いました。

```javascript
process.stdin.on('data', buffer => {
  const value = buffer.toString().replace(/[\r\n]/g, '');
  console.log(value);
  console.log(value === 'a');
});
```

このコードを実行して `a` `Enter` と押すと、画面には

    a
    false

と表示されます。"a" と表示されているのに "a" ではないのです。
これは、`buffer` に埋められた 0 が、文字列に変換された時に __NULL文字__ になってしまうからのようです。

つまり、`buffer.toString()` は、 `"a\n"` ではなく、 `"a\n" + 残りバッファ分のNULL文字` だったわけです。

```javascript
process.stdin.on('data', buffer => {
  const value = buffer.toString().replace(/[\s\0]+$/, '');
  console.log(value);
  console.log(value === 'a');
});
```

このように、末尾の空白文字 + NULL文字を全て除去すると、期待通りの挙動になります。
