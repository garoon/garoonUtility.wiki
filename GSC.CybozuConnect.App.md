<h1>GSC.CybozuConnect.App</h1>
<p>連携 API を実行するためのクラス</p>
<h2>Constuctors</h2>
<h3>GSC.CybozuConnect.App(url, username, password)</h3>
<blockquote>
<h4>Arguments</h4>
<ul>
<li><b>url</b><tt> (String)</tt>
<blockquote>アクセス先のURL。URlは ag.exe(cgi) または grn.exe(cgi) で終わる必要がある。</blockquote>
</li>
<li><b>username</b><tt> (String)</tt>
<blockquote>省略可。username と password を指定した場合、クラス生成時に auth を実行する。</blockquote>
</li>
<li><b>password</b><tt> (String)</tt>
<blockquote>省略可。username と password を指定した場合、クラス生成時に auth を実行する。</blockquote>
</li>
</ul>
</blockquote>
<h2>Fields</h2>
<h3>.debug</h3>
<blockquote><tt>(Boolean)</tt><br />
デバッグモードか否か</blockquote>
<h3>.error</h3>
<blockquote><tt>(Object)</tt><br />
直前のエラー情報</blockquote>
<h3>.user</h3>
<blockquote><tt>(Object)</tt><br />
認証を行ったユーザー情報</blockquote>
<h3>.userId</h3>
<blockquote><tt>(String)</tt><br />
認証を行ったユーザーのID</blockquote>
<h2>Methods</h2>
<h3>.auth()</h3>
<pre>
auth(username, password)
</pre>
<blockquote>
<p> APIに対して認証を行う。auth 実行後、query, exec を呼び出すことができる。</p>
<h4>Arguments</h4>
<ul>
<li><b>username</b><tt> (String)</tt>
<blockquote>ログイン名</blockquote>
</li>
<li><b>password</b><tt> (String)</tt>
<blockquote>パスワード</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
true: 成功、false: 失敗
</blockquote>
</blockquote>
<h3>.clearAuth()</h3>
<pre>
clearAuth()
</pre>
<blockquote>
<p>認証をクリアする。再度 auth を実行しない限り、query, exec を呼び出すことはできなくなる。</p>
</blockquote>
<h3>.exec()</h3>
<pre>
exec(service, method, params, alertIfError, debug)
</pre>
<blockquote>
<p>APIを実行する。</p>
<h4>Arguments</h4>
<ul>
<li><b>service</b><tt> (String)</tt>
<blockquote>アプリケーション識別子 (Base/Schedule/...)</blockquote>
</li>
<li><b>method</b><tt> (String)</tt>
<blockquote>API名</blockquote>
</li>
<li><b>params</b><tt> (Object)</tt>
<blockquote>APIへのパラメータ</blockquote>
</li>
<li><b>alertIfError</b><tt> (Boolean)</tt>
<blockquote>true のとき、API実行時にエラーが出た場合、アラートボックスを表示する。</blockquote>
</li>
<li><b>debug</b><tt> (Boolean)</tt>
<blockquote>true のとき、デバッグモードになり、APIへのリクエストおよびレスポンスのXMLの内容が、アラートボックスに表示される。</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
(obj).response にAPIからの戻り値のXMLが入る。エラーの場合 (obj).error.code にエラーコード、(obj).error.message にエラーメッセージが入る。
</blockquote>
</blockquote>
<h3>.getRequestToken()</h3>
<pre>
getRequestToken()
</pre>
<blockquote>
<p>リクエストトークンを返す。</p>
</blockquote>
<h3>.isSSO()</h3>
<pre>
isSSO()
</pre>
<blockquote>
<p>Cookie認証が有効化どうかを返す。</p>
</blockquote>
<h3>.query()</h3>
<pre>
query(service, method, params, alertIfError, debug)
</pre>
<blockquote>
<p>APIのうち、データ取得系についてのみ実行する。誤ってデータを更新することを防ぐことができる。引数と戻り値は exec と同様。</p>
<h4>Arguments</h4>
<ul>
<li><b>service</b><tt></tt></li>
<li><b>method</b><tt></tt></li>
<li><b>params</b><tt></tt></li>
<li><b>alertIfError</b><tt></tt></li>
<li><b>debug</b><tt></tt></li>
</ul>
</blockquote>
<h3>.sso()</h3>
<pre>
sso()
</pre>
<blockquote>
<p>Cookie認証を有効にする。</p>
</blockquote>
<h3>.update()</h3>
<pre>
update(service, method, params, alertIfError, debug)
</pre>
<blockquote>
<p>APIのうち、データ更新系についてのみ実行する。Cookie認証が有効のときデータ更新系ではリクエストトークンが必要となるが、このAPIではリクエストトークンのセットを代行する。</p>
<h4>Arguments</h4>
<ul>
<li><b>service</b><tt></tt></li>
<li><b>method</b><tt></tt></li>
<li><b>params</b><tt></tt></li>
<li><b>alertIfError</b><tt></tt></li>
<li><b>debug</b><tt></tt></li>
</ul>
</blockquote>