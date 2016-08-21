## 概要

ダンジョンの定義に必要な定義部分になります。dungeon.xmlでは主に以下の事が定義が出来ます。

* 識別ID、サポートバージョン
* ダンジョン名、ダンジョンバージョン
* 作者、貢献者
* スクリプト情報
* 自動生成設定

dungeon.xmlは<dungeon>タグで始まる必要があります。また文字コードをUTF-8にする必要があります。

## 定義例

```xml
<?xml version="1.0" encoding="utf-8"?>
<dungeon id="example_id.example" support="1.0.0">

    <!-- ダンジョン名 -->
    <name>ExampleDungeon</name>

    <!-- バージョン -->
    <version>1.0.0</version>

    <!-- 製作者 -->
    <author name="example_id" contribution="main">ffffffffffffffffffffffffffffffff</author>

</dungeon>
```

## xml定義一覧

### dungeon

```xml
<dungeon id="製作者のID.ダンジョンID"></dungeon>
```

全ての定義を囲む為に使用するタグです。必ず先頭から定義を行ってください。

<table>
<tr><th>属性</th><th>説明</th><tr>
<tr><td>id</td><td>ダンジョンの識別に使われるIDです。制作を行った主なユーザー名とダンジョンIDで構成を行う必要があります。</td></tr>
<tr><td>support</td><td>ResouceDungeonsにサポートを受けるIDを表します。現在は常に1.0.0で構いません。</td></tr>
</table>

