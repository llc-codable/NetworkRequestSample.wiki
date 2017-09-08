### URL
  URLを扱う構造体  次のようにstring引数を指定することでURLインスタンスを作成できる。  
```
let url = URL(string: "URL名")
```
### URLRequest
通信のリクエスト情報をカプセル化したクラス。HTTPリクエストのURLやヘッダー情報を管理する。  
次のようにurl引数にURLインスタンスを指定することでインスタンスを生成できる。  
```
    let request = URLRequest(url: url)
```
### HttpURLResponse
HTTPレスポンスをカプセル化したクラス。  
通信の成功可否（ステータスコード）などを管理する。通常、通信の戻り値として利用されるため、自分でインスタンスを生成することはない。  
HTTPリクエストを実行して帰ってくるレスポンスはURLResponse型のため、HTTPレスポンスの情報を利用したい場合はas演算子でキャストして利用する。
```
	let urlResponse = urlResponse as? HTTPURLResponse
```

### URLSession
通信タスクを管理するクラス。  
サーバーと通信を行いたい場合、URLSessionクラスへ要求することで実現可能。特別な設定をしないのであれば次のようにsharedプロパティを介してインスタンスを取得すればよい。    
```
    let session = URLSession.shared
```
通信タスクの生成はdataTaskメソッドを呼び出すことで行う。with:引数にURLRequestインスタンスを設定。第2引数に通信完了後の処理をクロージャーで記述する。クロージャーの第1引数はサーバーから返されたデータ、第2引数はHttpレスポンスの情報、第3引数は通信が失敗した場合のエラー情報を表す。    
```
    let task = session.dataTask(with: request) { (data, response, error) in
        //ここに通信完了後の処理を記述
    }
```
作成した通信タスクを実行するメソッドがresumeメソッドである。resumeを次のように呼び出すことで通信が開始される。  
```
    task.resume()
```