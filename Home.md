<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2299.5">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Helvetica Neue'}
p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px}
p.p3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #dca10d}
p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Hiragino Sans'}
p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 16.0px}
li.li3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
span.s1 {font: 9.0px Menlo}
span.s2 {font: 13.0px 'Helvetica Neue'}
table.t1 {border-collapse: collapse}
td.td1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #9a9a9a #9a9a9a #9a9a9a #9a9a9a; padding: 1.0px 5.0px 1.0px 5.0px}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1"><b>JS primer</b></p>
<p class="p2"><br></p>
<p class="p3"><b>変数と宣言</b></p>
<p class="p4"><a href="https://jsprimer.net/basic/variables/">https://jsprimer.net/basic/variables/</a></p>
<p class="p2"><br></p>
<p class="p3">const</p>
<p class="p3">再代入できない</p>
<p class="p3">再定義できない</p>
<p class="p2"><br></p>
<p class="p3">let</p>
<p class="p3">再代入できる</p>
<p class="p3">再定義できない</p>
<p class="p2"><br></p>
<p class="p3">var</p>
<p class="p3">再代入できる</p>
<p class="p3">再定義できる</p>
<p class="p2"><br></p>
<p class="p3">使用NG</p>
<p class="p3">理由：同じ名前の変数を再定義できるため、意図せずに同じ変数名で定義してもエラーとならずに、値を上書きしてしまう</p>
<p class="p3">varの巻き上げ</p>
<p class="p3">letとconstは undefinedを出力する代わりに参照エラーを介して動作します。しかし、var宣言より前に参照してもエラーにならないでundefinedとなってしまう。</p>
<p class="p2"><br></p>
<p class="p3">console.log(x); // =&gt; undefined</p>
<p class="p3">var x = "varのx";</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">// varは巻き上げられる</p>
<p class="p3">a = 5;</p>
<p class="p3">console.log(a);</p>
<p class="p3">var a; // 5</p>
<p class="p2"><br></p>
<p class="p3">// letは巻き上げられない</p>
<p class="p3">a = 5;</p>
<p class="p3">console.log(a);</p>
<p class="p3">let a; // ReferenceError</p>
<p class="p2"><br></p>
<p class="p3">// constは巻き上げられない</p>
<p class="p3">a = 5;</p>
<p class="p3">console.log(a);</p>
<p class="p3">const a; // syntax error</p>
<p class="p2"><br></p>
<p class="p3">定義と代入の意味の違い</p>
<p class="p3">変数の定義は変数を宣言する段階であり、変数の代入はその変数に値を設定する操作</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3"><b>データ型とリテラル</b></p>
<p class="p4"><a href="https://jsprimer.net/basic/data-type/">https://jsprimer.net/basic/data-type/</a></p>
<p class="p2"><br></p>
<p class="p3">データ型</p>
<p class="p3">値の型のこと</p>
<p class="p2"><br></p>
<p class="p3">分類</p>
<p class="p3"><b>プリミティブ型</b>と<b>オブジェクト</b></p>
<p class="p2"><br></p>
<p class="p3">プリミティブ型（基本型）</p>
<p class="p3">特性：一度作成したらその値自体を変更できないイミュータブル（immutable）</p>
<p class="p3">オブジェクト（複合型）</p>
<p class="p3">特性：一度作成した後もその値自体を変更できるミュータブル（mutable）</p>
<p class="p3">値そのものではなく値への参照を経由して操作されるため、参照型のデータ</p>
<p class="p2"><br></p>
<ul class="ul1">
<li class="li3"><span class="s1"></span>プリミティブ型（基本型）</li>
<ul class="ul1">
<li class="li3"><span class="s1"></span>真偽値（Boolean）: trueまたはfalseのデータ型</li>
<li class="li3"><span class="s1"></span>数値（Number）: 42 や 3.14159 などの数値のデータ型</li>
<li class="li3"><span class="s1"></span>巨大な整数（BigInt）: ES2020から追加された9007199254740992nなどの任意精度の整数のデータ型</li>
<li class="li3"><span class="s1"></span>文字列（String）: "JavaScript" などの文字列のデータ型</li>
<li class="li3"><span class="s1"></span>undefined: 値が未定義であることを意味するデータ型</li>
<li class="li3"><span class="s1"></span>null: 値が存在しないことを意味するデータ型</li>
<li class="li3"><span class="s1"></span>シンボル（Symbol）: ES2015から追加された一意で不変な値のデータ型</li>
</ul>
<li class="li3"><span class="s1"></span>オブジェクト（複合型）</li>
<ul class="ul1">
<li class="li3"><span class="s1"></span>プリミティブ型以外のデータ</li>
<li class="li3"><span class="s1"></span>オブジェクト、配列、関数、クラス、正規表現、Dateなど</li>
</ul>
</ul>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">typeof演算子</p>
<p class="p3">プリミティブ型またはオブジェクトかを判定するもの</p>
<p class="p3">配列([])とオブジェクト({})は、どちらも"object"という判定結果になる</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">falsyな値とは、Booleanで真偽値に変換した場合にfalseになる値のこと</p>
<p class="p4"><a href="https://developer.mozilla.org/ja/docs/Glossary/Falsy">https://developer.mozilla.org/ja/docs/Glossary/Falsy</a></p>
<p class="p2"><br></p>

<img width="383" alt="Pasted Graphic" src="https://github.com/riefuchi220/vue_project/assets/72483292/d9d3f09e-6d7f-4b26-a3c3-c26f985cc94d">


false | boolean | 疑値
-- | -- | --
0 | number | 数値の0
-0 | number | 数値の-0
NaN | number | Not a Number
0n | bigint | 整数値の0
"" | string | 空文字列
null | null | null
undefined | undefined | undefined


<p class="p2"><br></p>
<p class="p3"><b>演算子</b></p>
<p class="p4"><a href="https://jsprimer.net/basic/operator/">https://jsprimer.net/basic/operator/</a></p>
<p class="p2"><br></p>
<p class="p3">　三項演算子</p>
<p class="p3">条件演算子（?と:）は三項をとる演算子であるため、三項演算子</p>
<p class="p2"><br></p>
<p class="p3">条件式 ? Trueのとき処理する式 : Falseのとき処理する式;</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">厳密等価演算子（===）</p>
<p class="p3">同じ型で同じ値であるかの厳重判定</p>
<p class="p3">console.log(1 === 1); // =&gt; true</p>
<p class="p3">console.log(1 === "1"); // =&gt; false</p>
<p class="p6"><b></b><br></p>
<p class="p3">空のオブジェクトリテラル({})同士を比較しています。 オブジェクトリテラルは、新しいオブジェクトを作成します。 そのため、異なるオブジェクトを参照する変数を===で比較するとfalseを返します。</p>
<p class="p2"><br></p>
<p class="p3">// {} は新しいオブジェクトを作成している</p>
<p class="p3">const objA = {};</p>
<p class="p3">const objB = {};</p>
<p class="p3">// 生成されたオブジェクトは異なる参照となる</p>
<p class="p3">console.log(objA === objB); // =&gt; false</p>
<p class="p3">// 同じ参照を比較している場合</p>
<p class="p3">console.log(objA === objA); // =&gt; true</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">等価演算子（==）</p>
<p class="p3">オペランド同士が同じ型となるように暗黙的な型変換をしてから、比較します。</p>
<p class="p3">// 異なる型である場合に暗黙的な型変換が行われる</p>
<p class="p3">console.log(1 == "1"); // =&gt; true</p>
<p class="p3">console.log(0 == false); // =&gt; true</p>
<p class="p3">console.log(10 == ["10"]); // =&gt; true</p>
<p class="p2"><br></p>
<p class="p3">意図しない挙動になるからほぼ使用しないこと！！！</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">Nullish coalescing演算子(??)は、左辺の値が<b>nullish</b>（nullまたはundefined）であるならば、右辺の評価結果を返す</p>
<p class="p2"><br></p>
<p class="p3">const inputValue = 任意の値または未定義;</p>
<p class="p3">// `inputValue`がfalsyの場合は、`value`には`42`が入る</p>
<p class="p3">// `inputValue`が`0`の場合は、`value`に`42`が入ってしまう</p>
<p class="p3">const value = inputValue || 42;</p>
<p class="p3">console.log(value);</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3"><b>JSON</b></p>
<p class="p4"><a href="https://jsprimer.net/basic/json/">https://jsprimer.net/basic/json/</a></p>
<p class="p2"><br></p>
<p class="p3">機械がパースしやすくするために仕様で定められた制約</p>
<p class="p3">・オブジェクトリテラルのキーを必ずダブルクォートで囲む</p>
<p class="p3">・小数点から書きはじめる数値リテラルや先頭がゼロからはじまる数値リテラル使えない</p>
<p class="p2"><br></p>
<p class="p3"><b>オブジェクト</b></p>
<p class="p4"><a href="https://jsprimer.net/basic/object/">https://jsprimer.net/basic/object/</a></p>
<p class="p3">配列や関数などもオブジェクトの一種です。 JavaScriptには、あらゆるオブジェクトの元となるObjectというビルトインオブジェクトがあります。 ビルトインオブジェクトは、実行環境にあらかじめ定義されているオブジェクトのことです。 ObjectというビルトインオブジェクトはECMAScriptの仕様で定義されているため、あらゆるJavaScriptの実行環境で利用できます。</p>
<p class="p2"><br></p>
<p class="p3"><b>{}はObjectのインスタンスオブジェクト</b></p>
<p class="p3">オブジェクトリテラル（{}）は、このビルトインオブジェクトであるObjectを元にして新しいオブジェクトを作成するための構文です。</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3">プロパティへのアクセス方法</p>
<p class="p3">・ドット記法（.）を使う方法</p>
<p class="p3">obj.123</p>
<p class="p3">・ブラケット記法（[]）</p>
<p class="p3">obj[123]</p>
<p class="p2"><br></p>
<p class="p3">分割代入</p>
<p class="p3">const languages = {</p>
<p class="p3"><span class="Apple-converted-space">    </span>ja: "日本語",</p>
<p class="p3"><span class="Apple-converted-space">    </span>en: "英語"</p>
<p class="p3">};</p>
<p class="p2"><br></p>
<p class="p3">// 右辺のオブジェクトから対応するプロパティ名が、左辺で定義した変数に代入されます。</p>
<p class="p3">const { ja, en } = languages;</p>
<p class="p3">console.log(ja); // =&gt; "日本語"</p>
<p class="p3">console.log(en); // =&gt; "英語"</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p3"><b> Optional chaining演算子（?.）</b></p>
<p class="p3">Optional chaining演算子（?.）は左辺のオペランドがnullish（nullまたはundefined）の場合は、それ以上評価せずにundefinedを返します。一方で、プロパティが存在する場合は、そのプロパティの評価結果を返します。</p>
<p class="p2"><br></p>
<p class="p3">const obj = {</p>
<p class="p3"><span class="Apple-converted-space">    </span>a: {</p>
<p class="p3"><span class="Apple-converted-space">        </span>b: "objのaプロパティのbプロパティ"</p>
<p class="p3"><span class="Apple-converted-space">    </span>}</p>
<p class="p3">};</p>
<p class="p2"><br></p>
<p class="p3">// obj.a.b は存在するので、その評価結果を返す</p>
<p class="p3">console.log(obj?.a?.b); // =&gt; "objのaプロパティのbプロパティ"</p>
<p class="p3">// 存在しないプロパティのネストも`undefined`を返す</p>
<p class="p3">// ドット記法の場合は例外が発生してしまう</p>
<p class="p3">console.log(obj?.notFound?.notFound); // =&gt; undefined</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
</body>
</html>
