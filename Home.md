Welcome to the GoogleMapTest wiki!

やりたいこと  
経路検索  

方法1  
・マップURL　GoogleMapのアプリを起動し検索やルート検索をできる→別アプリ起動になるのでNG  
方法2  
・Directions API　自分のアプリ内で完結。Googleのサーバーと通信する必要がある。有料($5/1000requestsのお金がかかる。$300相当の無料年間トライアルあり)。  
「The Directions API is a service that calculates directions between locations using an HTTP request.」  
概要  
https://developers.google.com/maps/documentation/directions/intro  
料金体系  
https://cloud.google.com/maps-platform/pricing  

アプリで経路データを取得する流れ  
1. アプリ内で検索クエリの情報を含んだURLを作成  
2. https通信により1.で作成したURLにアクセス  
3. Googleのサーバーが検索結果をJSON形式にして返す  
4. アプリ側で3.のJSONファイルを受け取り、必要な情報を抽出する  

URLは始点と終点、移動方法(徒歩、車、電車、「高速道路を使わない」など)、API keyなどの情報を含む。  
URLの生成方法は上のドキュメント参照。  
URLの例  
新宿駅〜西早稲田キャンパスの経路  
https://maps.googleapis.com/maps/api/directions/json?origin=35.689862,139.700523&destination=35.706031,139.706818&key=AIzaSyDiyMJF8nyHzfuSTbuZIjJiOEFNDAloKbY  
 (クリックした分お金がかかるので連打はやめてね)  

JSONが見づらい場合  
→JSONを自動整形してくれるGoogleChromeの拡張機能を入れよう。  
JSONView  
https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc  


経路は複数のstepsから表される。(カーナビの経路案内みたいなイメージ)  
各stepは距離(distance)や始点終点の座標(start_location, end_location)、経路の情報(polyline)など、様々なデータを持つ。
しかし今回は、overview_polyline(全体の経路)のpointsを用いる。pointsは経路の情報をエンコードした文字列である(エンコード規則: https://developers.google.com/maps/documentation/utilities/polylinealgorithm)。
SwiftではGMSMutablePath(fromEncodedPath: points)を用いてpathを生成し、マップに表示することができる。(詳しくはGithub参照。)

JSONをSwiftで簡単に扱う方法  
ライブラリ「SwiftyJSON」(https://github.com/SwiftyJSON/SwiftyJSON)を用いると、JSONを配列や辞書のような感覚で扱うことができる。  

http通信を簡単に使う方法  
ライブラリ「Alamofire」(https://github.com/Alamofire)を用いる。Alamofire5.0以降のバージョンの情報はネット上に少ない…  

SwiftyJSON×Alamofire5.0を組み合わせた実装  
https://en.proft.me/2019/11/5/getting-started-alamofire-and-swiftyjson/  

hiroki3290@gmail.comのMy projectのAPI key  
AIzaSyDiyMJF8nyHzfuSTbuZIjJiOEFNDAloKbY  

https://maps.googleapis.com/maps/api/directions/json?
origin=Toronto&destination=Montreal
&key=AIzaSyDiyMJF8nyHzfuSTbuZIjJiOEFNDAloKbY  

https://maps.googleapis.com/maps/api/directions/json?
origin=place_id:ChIJ685WIFYViEgRHlHvBbiD5nE
&destination=place_id:ChIJA01I-8YVhkgRGJb0fW4UX7Y
&key=AIzaSyDiyMJF8nyHzfuSTbuZIjJiOEFNDAloKbY  

https://maps.googleapis.com/maps/api/directions/json?
origin=35.706031,139.706818
&destination=35.669798,139.7639302
&key=AIzaSyDiyMJF8nyHzfuSTbuZIjJiOEFNDAloKbY  


Urlの命名の仕組み  
階層ごとになっている  
例:  
理工展2019本サイト  
https://github.com/Rikoten/site2019  
のREADME参照。  

