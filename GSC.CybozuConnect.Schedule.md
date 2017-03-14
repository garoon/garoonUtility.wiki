<h1>GSC.CybozuConnect.SchedulePersonalProfile</h1>
<p>スケジュールの個人設定を表すクラス</p>
<h2>Constuctors</h2>
<h3>GSC.CybozuConnect.SchedulePersonalProfile(res)</h3>
<blockquote>
<h4>Arguments</h4>
<ul>
<li><b>res</b><tt> (Object)</tt>
<blockquote>APIからのレスポンス</blockquote>
</li>
</ul>
</blockquote>
<h2>Methods</h2>
<h3>.plan_menu()</h3>
<pre>
plan_menu()
</pre>
<blockquote>
<p>予定メニュー</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
予定メニュー項目の配列
</blockquote>
</blockquote>
<h1>GSC.CybozuConnect.ScheduleSystemProfile</h1>
<p>スケジュールのシステム設定を表すクラス</p>
<h2>Constuctors</h2>
<h3>GSC.CybozuConnect.ScheduleSystemProfile(res)</h3>
<blockquote>
<h4>Arguments</h4>
<ul>
<li><b>res</b><tt> (Object)</tt>
<blockquote>APIからのレスポンス</blockquote>
</li>
</ul>
</blockquote>
<h2>Methods</h2>
<h3>.plan_menu()</h3>
<pre>
plan_menu()
</pre>
<blockquote>
<p>予定メニュー</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
予定メニュー項目の配列
</blockquote>
</blockquote>
<h3>.show_group_event()</h3>
<pre>
show_group_event()
</pre>
<blockquote>
<p>グループの予定を表示するか否か</p>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
</blockquote>
</blockquote>
<h1>GSC.CybozuConnect.Schedule</h1>
<p>Scheduleで提供されるAPIを実行するクラス</p>
<p><b>予定を取得する期間の指定について</b>
<p>
例えば 2011-01-16 から 2011/01/22 までの予定を取得する場合、
開始日時として 2011-01-16 00:00:00 を指定し、
終了日時として 2011-01-23 00:00:00 を指定する。
<p>
<b>予定情報の属性</b>
<pre>
var event = {
    id: "1",                             // 予定ID
    allDay: false,                       // 終日予定（バナー予定を含む）か否か
    start: new Date(2011, 0, 28, 10, 0), // 開始日時
    end: new Date(2011, 0, 28, 11, 0),   // 終了日時
    event_type: "repeat",                // 予定の種類
    public_type: "public",               // 公開方法（"public": 公開、"private": 非公開）
    plan: "会議",                        // 予定メニュー
    detail: "進捗",                      // 予定詳細
    title: "会議:進捗",                  // 予定メニュー＋予定詳細
    description: "要議事録",             // メモ
    timezone: "Asia/Tokyo",              // タイムゾーン
    start_only: false,                   // 開始時刻のみ設定されているか否か
    users: [],                           // 参加するユーザーの配列（予定取得時）
    organizations: [],                   // 参加する組織の配列（予定取得時）
    facilities: [],                      // 参加する設備の配列（予定取得時）
    userIdList: ["1", "2"],              // 参加するユーザーのIDの配列（予定追加・変更時）
    orgIdList: ["1"],                    // 参加する組織のIDの配列（予定追加・変更時）
    facilityIdList: ["5"],               // 参加する設備のIDの配列（予定追加・変更時）

    repeatInfo: {                 // 繰り返し情報（繰り返し予定の場合）
        type: "week",             // 繰り返しの種類
        day: "28",                // type=="month" の場合の日指定
        week: "5",                // type=="week"/"1stweek"/"2ndweek"/"3rdweek"/"4thweek"/"lastweek" の場合の曜日指定
        start_date: "2011-01-28", // 繰り返し期間の開始日付（xsd:date）
        end_date: "2011-02-28",   // 繰り返し期間の終了日付（xsd:date）
        start_time: "10:00:00",   // 開始時刻（xsd:time）
        end_time: "11:00:00"      // 終了時刻（xsd:time）
    }
};
</pre>
<p>
<b>予定の種類</b>
<p>
<li>"normal": 通常予定
<li>"banner": バナー（期間）予定
<li>"repeat": 繰り返し予定
<li>"temporary": 仮予定
<p>
<b>繰り返しの種類</b>
<p>
<li>"day": 毎日
<li>"weekday": 平日
<li>"week": 毎週
<li>"1stweek": 毎月第１何曜日
<li>"2ndweek": 毎月第２何曜日
<li>"3rdweek": 毎月第３何曜日
<li>"4thweek": 毎月第４何曜日
<li>"lastweek": 毎月最終何曜日
<li>"month": 毎月何日
<p>
<b>設備情報の属性</b>
<pre>
var facility = {
    id: "5",                      // 設備ID
    key: "5",                     // 設備ID
    name: "会議室１",             // 設備名
    description: "",              // メモ
    belong_facility_group_id: "1" // 所属する設備グループ
};
</pre>
<b>設備グループの属性</b>
<pre>
var facilityGroup = {
    id: "1",                       // 設備グループID
    key: "1",                      // 設備グループID
    name: "会議室",                // 設備グループ名
    facilityIdList: ["5"],         // 所属する設備のIDの配列
    parent_facility_group_id: null // 親設備グループ
};
</pre>
</p>
<h2>Constuctors</h2>
<h3>GSC.CybozuConnect.Schedule(app)</h3>
<blockquote>
<h4>Arguments</h4>
<ul>
<li><b>app</b><tt> (GSC.CybozuConnect.App)</tt>
<blockquote></blockquote>
</li>
</ul>
</blockquote>
<h2>Methods</h2>
<h3>.addEvent()</h3>
<pre>
addEvent(event, visStart, visEnd)
</pre>
<blockquote>
<p>予定を追加する。</p>
<h4>Arguments</h4>
<ul>
<li><b>event</b><tt> (Object)</tt>
<blockquote>追加する予定の情報</blockquote>
</li>
<li><b>visStart</b><tt> (Date)</tt>
<blockquote>（戻り値としての予定を）取得する期間の開始日時</blockquote>
</li>
<li><b>visEnd</b><tt> (Date)</tt>
<blockquote>（戻り値としての予定を）取得する期間の終了日時</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
追加された予定の配列
</blockquote>
</blockquote>
<h3>.addFollow()</h3>
<pre>
addFollow(event, followText)
</pre>
<blockquote>
<p>フォローを予定に追加する。</p>
<h4>Arguments</h4>
<ul>
<li><b>event</b><tt> (Object/String)</tt>
<blockquote>フォローを追加する先の予定、または予定ID</blockquote>
</li>
<li><b>followText</b><tt> (String)</tt>
<blockquote>フォロー内容</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
フォローが追加された予定
</blockquote>
</blockquote>
<h3>.addFollows()</h3>
<pre>
addFollows(follows)
</pre>
<blockquote>
<p>フォローを予定に追加する。</p>
<h4>Arguments</h4>
<ul>
<li><b>follows</b><tt> (Object/Array)</tt>
<blockquote>フォロー（の配列）</blockquote>
<h4>Sample</h4>
<blockquote><pre>[
    {'event_id': '1','content': 'myContentA'}, 
    {'event_id': '2','content': 'myContentB'}
  ]</pre>
</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
フォローが追加された予定の配列
</blockquote>
</blockquote>
<h3>.addFollowsToRepeatEvent()</h3>
<pre>
addFollowsToRepeatEvent(follows)
</pre>
<blockquote>
<p>フォローを繰り返し予定に追加する。</p>
<h4>Arguments</h4>
<ul>
<li><b>follows</b><tt> (Object/Array)</tt>
<blockquote>フォロー（の配列）</blockquote>
<h4>Sample</h4>
<blockquote><pre>
[
  {'event_id': '1', 'date': '2017-03-13', 'content': 'myContentA'}, 
  {'event_id': '2', 'date': '2017-03-14', 'content': 'myContentB'}
]</pre>
</blockquote>
</li>
</ul>
</blockquote>
<h3>.addFollowToRepeatEvent()</h3>
<pre>
addFollowToRepeatEvent(event, date, followText)
</pre>
<blockquote>
<p>フォローを繰り返し予定に追加する。</p>
<h4>Arguments</h4>
<ul>
<li><b>event</b><tt> (Object/String)</tt>
<blockquote>フォローを追加する先の予定、または予定ID</blockquote>
</li>
<li><b>date</b><tt> (Date)</tt>
<blockquote>フォローを追加する先の予定の日付</blockquote>
</li>
<li><b>followText</b><tt> (String)</tt>
<blockquote>フォロー内容</blockquote>
</li>
<h4>Sample</h4>
<blockquote><pre>
  {'1', '2017-03-13', 'Hello'}
</pre>
</blockquote>
</ul>
</blockquote>
<h3>.facility()</h3>
<pre>
facility(facilityId)
</pre>
<blockquote>
<p>指定した設備の情報を取得する</p>
<h4>Arguments</h4>
<ul>
<li><b>facilityId</b><tt> (String)</tt>
<blockquote>設備ID</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
設備情報
</blockquote>
</blockquote>
<h3>.facilityGroup()</h3>
<pre>
facilityGroup(groupId)
</pre>
<blockquote>
<p>指定した設備グループの情報を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>groupId</b><tt> (String)</tt>
<blockquote>設備グループID</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Object)</tt><br />
設備グループ情報
</blockquote>
</blockquote>
<h3>.facilityGroupList()</h3>
<pre>
facilityGroupList()
</pre>
<blockquote>
<p>トップレベルの設備グループを返す</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
設備グループ情報の配列
</blockquote>
</blockquote>
<h3>.facilityList()</h3>
<pre>
facilityList()
</pre>
<blockquote>
<p>全設備を取得する。</p>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
設備の配列
</blockquote>
</blockquote>
<h3>.facilitySearch()</h3>
<pre>
facilitySearch(text)
</pre>
<blockquote>
<p>設備を検索する</p>
<h4>Arguments</h4>
<ul>
<li><b>text</b><tt> (String)</tt>
<blockquote>検索文字列</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
ヒットした設備情報の配列
</blockquote>
</blockquote>
<h3>.getEvents()</h3>
<pre>
getEvents(options)
</pre>
<blockquote>
<p>指定した複数の対象の予定を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>options</b><tt></tt></li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
予定の配列
</blockquote>
</blockquote>
<h3>.getEventsByTarget()</h3>
<pre>
getEventsByTarget(options)
</pre>
<blockquote>
<p>指定した対象の予定を返す。</p>
<h4>Arguments</h4>
<ul>
<li><b>options</b><tt></tt></li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Array)</tt><br />
予定の配列
</blockquote>
<h4>Remarks</h4>
<p>ユーザーID、組織ID、および設備IDのうち、いずれか１つだけ指定できる。</p>
</blockquote>
<h3>.inMembers()</h3>
<pre>
inMembers(userId, event)
</pre>
<blockquote>
<p>指定したユーザーが予定の参加者に含まれるか否か</p>
<h4>Arguments</h4>
<ul>
<li><b>userId</b><tt> (String)</tt>
<blockquote>ユーザーID</blockquote>
</li>
<li><b>event</b><tt> (Object)</tt>
<blockquote>予定</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
</blockquote>
</blockquote>
<h3>.isHierarchical()</h3>
<pre>
isHierarchical()
</pre>
<blockquote>
<p>設備グループが階層的か否か</p>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
</blockquote>
</blockquote>
<h3>.leaveEvent()</h3>
<pre>
leaveEvent(eventId)
</pre>
<blockquote>
<p>（繰り返し以外の）予定から抜ける。</p>
<h4>Arguments</h4>
<ul>
<li><b>eventId</b><tt> (String)</tt>
<blockquote>予定ID</blockquote>
</li>
</ul>
</blockquote>
<h3>.leaveEventFromRepeatEvent()</h3>
<pre>
leaveEventFromRepeatEvent(eventId, type, date)
</pre>
<blockquote>
<p>繰り返し予定から抜ける。</p>
<h4>Arguments</h4>
<ul>
<li><b>eventId</b><tt> (String)</tt>
<blockquote>予定ID</blockquote>
</li>
<li><b>type</b><tt> (String)</tt>
<blockquote>抜ける範囲（"this"/"after"/"all"）</blockquote>
</li>
<li><b>date</b><tt> (Date)</tt>
<blockquote>抜ける範囲の基準日付</blockquote>
</li>
</ul>
</blockquote>
<h3>.modifyEvent()</h3>
<pre>
modifyEvent(event)
</pre>
<blockquote>
<p>（繰り返し以外の）予定を変更する。</p>
<h4>Arguments</h4>
<ul>
<li><b>event</b><tt> (Object)</tt>
<blockquote>変更する予定の情報</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
true: 成功、false: 失敗
</blockquote>
</blockquote>
<h3>.modifyRepeatEvent()</h3>
<pre>
modifyRepeatEvent(event, modifyType, baseDate, modifyDate)
</pre>
<blockquote>
<p>繰り返し予定を変更する。</p>
<h4>Arguments</h4>
<ul>
<li><b>event</b><tt> (Object)</tt>
<blockquote>変更する予定の情報</blockquote>
</li>
<li><b>modifyType</b><tt> (String)</tt>
<blockquote>変更する範囲（"this": baseDate で指定した日付のみ、"after": baseDate 以降について、"all": すべて）</blockquote>
</li>
<li><b>baseDate</b><tt> (Date)</tt>
<blockquote>変更する範囲の基準日付（modifyType の項を参照）</blockquote>
</li>
<li><b>modifyDate</b><tt> (Date)</tt>
<blockquote>modifyType=="this" のとき、変更先の日付。modifyType=="after" のとき、変更後予定の繰り返し期間の開始日付。</blockquote>
</li>
</ul>
<h4>Returns</h4>
<blockquote><tt>(Boolean)</tt><br />
true: 成功、false: 失敗
</blockquote>
</blockquote>
<h3>.personalProfile()</h3>
<pre>
personalProfile()
</pre>
<blockquote>
<p>スケジュールの個人設定を返す。</p>
<h4>Returns</h4>
<blockquote><tt>(GSC.CybozuConnect.SchedulePersonalProfile)</tt><br />
</blockquote>
</blockquote>
<h3>.removeEvent()</h3>
<pre>
removeEvent(eventId)
</pre>
<blockquote>
<p>（繰り返し以外の）予定を削除する。</p>
<h4>Arguments</h4>
<ul>
<li><b>eventId</b><tt> (String)</tt>
<blockquote>予定ID</blockquote>
</li>
</ul>
</blockquote>
<h3>.removeEventFromRepeatEvent()</h3>
<pre>
removeEventFromRepeatEvent(eventId, type, date)
</pre>
<blockquote>
<p>繰り返し予定を削除する。</p>
<h4>Arguments</h4>
<ul>
<li><b>eventId</b><tt> (String)</tt>
<blockquote>予定ID</blockquote>
</li>
<li><b>type</b><tt> (String)</tt>
<blockquote>削除する範囲（"this"/"after"/"all"）</blockquote>
</li>
<li><b>date</b><tt> (Date)</tt>
<blockquote>削除する範囲の基準日付</blockquote>
</li>
</ul>
</blockquote>
<h3>.removeFollows()</h3>
<pre>
removeFollows(followIds)
</pre>
<blockquote>
<p>フォローを削除する。</p>
<h4>Arguments</h4>
<ul>
<li><b>followIds</b><tt> (String/Array)</tt>
<blockquote>フォローID（の配列）</blockquote>
</li>
</ul>
</blockquote>
<h3>.systemProfile()</h3>
<pre>
systemProfile()
</pre>
<blockquote>
<p>スケジュールのシステム設定を返す。</p>
<h4>Returns</h4>
<blockquote><tt>(GSC.CybozuConnect.ScheduleSystemProfile)</tt><br />
</blockquote>
</blockquote>
