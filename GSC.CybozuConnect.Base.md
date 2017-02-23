<h1>GSC.CybozuConnect.Base</h1>
<p>Baseで提供されるAPIを実行するためのクラス</p>
<p><b>ユーザー情報の属性</b>
<pre>
var user = {
    id: "1",                      // ユーザーID
    key: "1",                     // ユーザーID
    login_name: "sato",           // ログイン名
    name: "佐藤",                 // 名前
    status: 1,                    // ユーザーの使用状況
    email: "sato@example.com",    // E-mail アドレス
    primary_organization_id: "1", // 優先する組織のID
    orgIdList: ["1", "2"]         // 所属する組織のIDの配列
};
</pre>
<b>組織情報の属性</b>
<pre>
var org = {
    id: "1",               // 組織ID
    key: "1",              // 組織ID
    name: "営業部",        // 組織名
    userIdList: ["1", "2"] // 所属するユーザーのIDの配列
};
</pre>
</p>
<h2>Constuctors</h2>
<h3>GSC.CybozuConnect.Base(app)</h3>
<blockquote>
<h4>Arguments</h4>
<ul>
<li><b>app</b><tt> (GSC.CybozuConnect.App)</tt>
<blockquote></blockquote>
</li>
</ul>
</blockquote>
<h2>Methods</h2>
<h3>.isHierarchical()</h3>
<pre>
isHierarchical()
</pre>
<blockquote>
<p>組織構造が階層的か否かを返す。</p>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
</blockquote>
</blockquote>
<h3>.organization()</h3>
<pre>
organization(orgId)
</pre>
<blockquote>
<p>指定した組織IDの組織情報を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>orgId</b><tt> (String)</tt>
<blockquote>組織ID</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
組織情報
</blockquote>
</blockquote>
<h3>.organizationList()</h3>
<pre>
organizationList()
</pre>
<blockquote>
<p>トップレベルの組織情報を返す。</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
組織情報の配列
</blockquote>
</blockquote>
<h3>.primaryOrganization()</h3>
<pre>
primaryOrganization(userId, getFirstIfNotBelong)
</pre>
<blockquote>
<p>指定したユーザーの優先する組織を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>userId</b><tt> (String)</tt>
<blockquote>ユーザーID</blockquote>
</li>
<li><b>getFirstIfNotBelong</b><tt></tt>
<blockquote>true のとき、指定したユーザーが組織に所属していなかった場合、null ではなく、全組織のうち最初の組織を返す。</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
組織情報
</blockquote>
</blockquote>
<h3>.user()</h3>
<pre>
user(userId)
</pre>
<blockquote>
<p>指定したユーザーIDのユーザー情報を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>userId</b><tt> (String)</tt>
<blockquote>ユーザーID</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
ユーザー情報。存在しない場合は null。
</blockquote>
</blockquote>
<h3>.userList()</h3>
<pre>
userList()
</pre>
<blockquote>
<p>全ユーザー情報を返す。</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
ユーザー情報の配列
</blockquote>
</blockquote>
<h3>.userSearch()</h3>
<pre>
userSearch(userText)
</pre>
<blockquote>
<p>ユーザー情報を検索する。</p>
<h4>Arguments</h4>
<ul>
<li><b>userText</b><tt> (String)</tt>
<blockquote>検索文字列（ユーザー名、もしくはメールアドレス）</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
ヒットしたユーザー情報の配列
</blockquote>
</blockquote>
