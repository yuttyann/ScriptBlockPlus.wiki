# 概要
v2.1.4にて、自動アップデート機能を各プラグインで実装できるようにする予定です。  
指定内容の**XML**と**ファイル名を指定可能なアップロードサイト**が必要となります。

## XMLの構成
メインとなる要素で、アップデート情報とダイレクトリンクを記載していきます。  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<plugin xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <update version="最新のプラグインのバージョン(比較の仕様上、x.xやx.x.x等の形式に絞ってください。)">
    <download url="アップデート先のダイレクトリンク(.jar)" />
    <changelog url="更新内容等のダイレクトリンク(.txt)" />
    <details>
      <text info="更新" />
      <text info="内容" />
      <text info="$を利用することで、階層状に表示することも可能です。" />
    </details>
  </update>
</plugin>
```

**記述例**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<plugin xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <update version="2.1.3">
    <download url="https://dl.dropboxusercontent.com/s/jnwmeblap1ez64f/ScriptBlockPlus%20v2.1.3.jar" />
    <changelog url="https://dl.dropboxusercontent.com/s/uqyoywxu74px90g/ChangeLog.txt" />
    <details>
      <text info="【API Updates】" />
      <text info="$JsonAPIの仕様を変更" />
      <text info="【Bug Fixes】" />
      <text info="$特定の条件下でスクリプトが正常に保存されない不具合を修正" />
    </details>
  </update>
</plugin>
```