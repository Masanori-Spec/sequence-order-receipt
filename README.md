# SequenceOrderReceipt

[配布ZIPをダウンロード](./SequenceOrderReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較・検証（配布ZIP内: `verification/README.md`）

**XML在庫レコードのスキーマ改訂で、要素の順序だけを変更すれば新版XSDに適合するか、元の要素バイトを変えずに検査・整列する無料オフラインCLI。**

旧フォーマットでは商品名、数量、倉庫の順序が求められなかった場合でも、改訂版が xs:sequence で厳密に指定すると、正しい値が順序理由で拒否されます。本作は順序だけの変更で解決できる場合と、項目数・値・ルート件数などの問題を区別。先に監査結果で各レコードの順序と保留理由を確認し、全件が対象XSDに合格できる場合のみ別XMLを書き出します。XMLを再シリアライズせず、移動対象の要素そのものの原バイトを交換し、空白スロット・外側構造・コメント・同名要素の元の順序を保ちます。

## 試す

Python 3.10+ と無料のlxml（6.1.1、5.4.0で実測）。利用可能な信頼済みlxmlを使用してください。本体はネットワークを呼びません。

~~~sh
# 順序変化あり。監査終了3は想定どおり
python3 sequence_order_receipt.py audit examples/order/old.xsd examples/order/new.xsd examples/order/source.xml
# 全件を新スキーマで検証して別ファイルに出す
python3 sequence_order_receipt.py prepare examples/order/old.xsd examples/order/new.xsd examples/order/source.xml --out prepared.xml
# 別の合成例（値が不適合）。終了1、XMLは作らない
python3 sequence_order_receipt.py prepare examples/value-hold/old.xsd examples/value-hold/new.xsd examples/value-hold/source.xml --out held.xml
~~~

Windowsでは python3 を py -3 に置換。audit は標準出力JSONのみ、prepare はJSONと新規XML。終了0は準備成功または既に新スキーマの順序、3は監査のみで整列可能な変更がある、1は全体出力保留、2は対象外・旧XSD不適合・不正入力・I/O等。既存パスを上書きする機能はありません。書き込みエラーの際に新規部分ファイルが残る場合があります。失敗時のそのファイルは使わないでください。

## 対象スキーマ

XSD 1.0の限定した自己完結型。旧版・新版のルート名とレコード名・名前空間が同一で、ルートには1種類のレコード要素が並び、そのレコードは1段の単純型フィールドだけを含みます。旧版グループは xs:all または xs:sequence、新版は xs:sequence。各フィールドの名前は同じグループ内で重複不可。宣言された順序を目標に安定整列します。旧版は原本全体が合格することが必須。追加／削除／数量補正／値の変換はしません。

~~~xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="catalog">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="item" minOccurs="0" maxOccurs="unbounded">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="qty" type="xs:integer"/>
              <xs:element name="sku" type="xs:string"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
~~~

- 名前空間なし、または targetNamespace と elementFormDefault="qualified" の単一名前空間。明示的XSD名前空間接頭辞付き単純型 string、normalizedString、token、integer、decimal、boolean、date。
- ルート1種類、直接レコード1種類、フィールド1〜32宣言（レコードあたり最大64フィールド）、原本最大256レコード・2,048フィールド。minOccurs/maxOccurs（レコード最大256、フィールド最大64、unbounded はアプリ上限内）。xs:all は0/1。XML最大1 MiB、各XSD最大128 KiB、XML1.0 UTF-8 BOMなし。名前は英字または_で始まるASCII名、最大48文字。
- XSDの外部参照、include/import、型派生、choice、任意要素、属性、既定値／固定値、nillable、ID制約、複雑なグループ・名前空間規則は対象外。実装の限定文法で拒否。
- 原本は属性なし（名前空間宣言を除く）。DTD・カスタム実体・PI、混合文字データ・ネストされたフィールド、レコード内のフィールドとフィールドの間のコメントは拒否。フィールド内部のコメント、CDATA、組み込み実体や数値文字参照は原バイトごと保持。ルート内でレコード外のコメントも保持します。フィールド間の隙間に許容するのは文字通りのASCII XML空白のみで、文字参照・CDATA空白は拒否。整列対象の意味を推測しません。

## 結果と保証の範囲

record は1始まりのレコード位置、source_offset は元XMLの0始まりバイト位置。source_fields は各フィールドの位置・展開名・要素原バイトSHA-256。target_from_source_positions は新版順序でどの元位置を入れるかの並び。minimum_adjacent_swaps は同名の元順を維持する安定整列を実現する最少の隣接交換回数です。レコード内のカウントや値に問題がある場合、出力できない理由を数えます。

- already_ordered: 並び替え不要で個別新版検証に合格。
- ready: 安定整列した個別レコードが新版合格。
- count_hold: 未宣言フィールドまたはmin/max違反。
- value_hold: 順序を直しても個別新版のnative検証に不合格。

個別検証には新版のレコード件数だけを1にした検証用XSDを使います。ルート件数違反や1件でも保留があれば配布XMLは生成しません。全体候補ができれば**変更していない本来の新版XSD**で全体を検証し、原要素の全バイトと安定順序も確認。元の要素バイトの移動以外は元のXMLバイトを保持します。出力にフィールドの内容ハッシュは記載、値そのものは出しませんが文書自体には内容があります。

業務上の意味、順序依存の下流プログラム、他のXML/XSD検証系、署名や実取引の整合性は保証しません。項目の順が意味を持つ場合は並べ替え前に確認してください。合成文書のみで利用、個人情報／秘密／実データを入れないこと。MITライセンス。

## 再現

~~~sh
python3 tests/oracle.py
python3 tests/guards.py
~~~

オラクルは既存のsystem libxml2 C APIを追加で使用（Linuxで実測）。本体はlxmlのみ。新規作業コピーで examples を別名に退避し python3 tests/fixtures.py を実行するとCLI合成例を再生成できます。
