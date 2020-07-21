まず以下のサイトからプラグインをインストール．

https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools

インストール方法は↓の画像を参照．

<img width="1440" alt="スクリーンショット 2019-06-05 0 48 52" src="https://user-images.githubusercontent.com/19218690/58894180-79021080-872c-11e9-8332-8e36db6826f1.png">

VSCodeで`settings.json`を開き，以下を追加．

```json
// // ワークスペース内の.clang-formatファイルを探してそのスタイルを適用する．存在しない場合，C_Cpp.clang_format_fallbackStyleの設定が適用される．
"C_Cpp.clang_format_style": "file",
// 保存時に自動整形
"editor.formatOnSave": true,
// エディタで区切りを入力後に自動でフォーマットをするかどうか
"editor.formatOnType": true
```

これで保存時に自動整形してくれるはずです．（<kbd>Ctrl</kbd> + <kbd>s</kbd> または <kbd>Command</kbd> + <kbd>s</kbd>で保存）

整形しない場合は，VSCodeを再起動してください．

この設定は，プロジェクト内の.clang-formatファイルにしたがって整形します．

---
### 参考資料
[C/C++ for Visual Studio Code (Preview)](https://code.visualstudio.com/docs/languages/cpp)

[vscodeのC++用コード整形設定(clang-formatの設定)](https://fastapple.hatenablog.com/entry/vscode/clang-format)

[VisualStudioCodeに自動整形機能があった](https://qiita.com/maron8676/items/017cd830ab0c5fb8bcac)
