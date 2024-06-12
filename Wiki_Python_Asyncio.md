# PythonのAsyncioによる非同期制御の基礎

## 参考
+ https://docs.python.org/ja/3/library/asyncio.html

## イベントループ
+ 非同期タスクやコールバックを実行する基盤
+ ネットワークI/Oを処理する機能を提供する
+ スレッドまたはサブプロセス上で起動させる.

### イベントループの取得
+ asyncio.get_running_loop() 利用推奨
+ asyncio.get_event_loop() 3.12より非推奨
+ asyncio.new_event_loop() 新規でイベントループオブジェクトを生成

## Awaitableオブジェクト
+ Future
+ Coroutine
+ Task

## 低水準の非同期API
1. ループの開始と停止
2. コールバックのスケジューリング
3. 遅延コールバックのスケジューリング
4. FutureとTaskの生成
5. ネットワーク接続の確率
6. ネットワークサーバの生成
7. ファイルの転送
8. TLSへのアップグレード
9. ファイル記述子の監視
10. ソケットオブジェクトとの直接やり取り
11. DNS
12. パイプとやり取りする
13. Unixシグナル
14. スレッドまたはプロセスプールでコードを実行する
15. エラーハンドリングAPI
16. デバッグモードの有効化
17. サブプロセスの有効化

## 1. ループの開始と停止
+ loop.run_until_complete(future)
+ loop.run_forever()
+ loop.stop() ※ 現在処理されている全てのコールバックを処理して終了する
+ loop.is_running()
+ loop.is_stop()
+ loop.close() ※ この時イベントループが実行中であってはいけない. 保留中のすべてのコールバックを破棄する. 

### coroutine loop.shutdown_asyncgens() 
```
現在オープンになっている全てのasynchronous generator(非同期ジェネレータ=stream)オブジェクトを
スケジュールして, loop.close()メソッドを呼び出して, 全てクローズする.
※ スケジュールされた全ての非同期ジェネレータ(stream)の終了のために使用する.
※ asyncio.run()メソッドを用いた場合, この関数を呼び出す必要はない.
```
+ loop.shutdown_asyncgens()の利用シーン
```
e.g.

try:
    loop.run_forever()
finally:
    loop.run_until_complete(loop.shutdown.asyncgens())
    loop.close()
```

### coroutine loop.shutdown_default_executor(timeout=None)
+ デフォルトエクセキューターのクロージャをスケジュールして, ThreadPoolExecutor上の全てのスレッドの終了を待機する.
+ 一度このメソッドを用いると, loop.run_in_executor()メソットを実行した場合, RuntimeErrorを吐く.
+ タイムアウトするとRuntimeWarningが発行され, デフォルトエクセキュータは, スレッドの待機終了を待たずに終了する.
+ asyncio.run()メソッドを使った場合, この関数を使う必要はない.

## コールバックのスケジューリング

### asyncio.Handle loop.call_soon(callback, *args, context=None)
+ コールバックは登録順に1回だけ呼ばれる(スレッドセーフではない)
+ asyncio.Handleは, コールバックをキャンセルするために使用する.

### asyncio.Handle loop.call_soon_threadsafe(callback, *args, context=None)
+ スレッドセーフ版.
+ 他のスレッド上からコールバックをスケジューリングするときに使用する.

```
e.g.
loop.call_soon(functools.partial(print, "Hello", flush=True))
loop.call_soon_threadsafe(functools.partial(print, "Hello", flush=True))
```

## 3. 遅延コールバックのスケジューリング
+ イベントループは, コールバック関数を未来のあるときに呼び出すようにスケジューリングする仕組み.

### asyncio.TimerHandle loop.call_later(delay, callback, *args, context=None)
+ asyncio.TimerHandleインスタンスでスケジュールしたコールバックをキャンセルできる.

### asyncio.TimerHandler loop.call_at(when, callback, *args, context=None)
+ 絶対時刻(loop.time()と同じ参照時刻)をwhenに設定する
+ TimerHandleインスタンスでコールバックをキャンセルできる

### float loop.time()
+ 現在時刻をfloatで返す.
+ イベントループ内の単調増加時刻.

## 4. FutureとTaskの生成
### asyncio.Future loop.create_future()
+ イベントループに接続したasyncio.Futureオブジェクトを生成する.
+ asyncioでFutureオブジェクトを生成するために推奨される方法.
+ そもそも, Futureを返すメソッドは使うべきでない. 
+ Futureオブジェクトは, asyncioモジュール内に閉じ込めておくべき.

### asyncio.Task loop.create_task(coro, * , name=None, context=None)
+ コルーチンをスケジューリングしてTaskを返す.(Taskとしてコルーチンがスケジュールされるのでは???)

### asyncio.Task loop.set_task_factory(factory: Callable[[loop, coro, context=None], asyncio.Future])
+ loop.create_task()メソッドでTaskインスタンスを生成するときのFactory関数を設定するバージョン

### ??? loop.get_task_factory()
+ タスクファクトリを返す.
+ デフォルトタスクファクトリの場合, Noneを返す.

## 5. ネットワーク接続の確立(クライアント)

### loop.create_connection
+ TCP/IPによるソケットを作成
+ family=AF_INET, AF_INET6, 
+ sock=SOCK_STREAM
+ このネットワーク接続は, バックグラウンドで接続の確立を試みる.
+ 成功した場合, (transport, protocol)のペアを返す.
+ 作成されたトランスポートは, 実装依存の双方向ストリーム
```
coroutine loop.create_connection(
    protocol_factory,
    host=None,
    port=None,
    *,
    ssl=None,
    family=0,
    proto=0,
    flags=0,
    sock=None,
    local_addr=None,
    server_hostname=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
    happy_eyeballs_delay=None,
    iterleave=None,
    all_errors=False,
)
```

#### 時系列での下層処理の概要は, 以下の通り
1. 接続を確立し, その接続に対するトランスポートが生成される
2. protocol_factoryが引数なしで呼び出され, ファクトリがプロトコルインスタンスを返すように要求
3. プロトコルインスタンスがconnection_mode()メソッドを呼び出すことにより, トランスポートと紐づけれられる.
4. 成功すると(transport, protocol)のペアが返る.

### loop.create_datagram_endpoint
+ データグラム接続(UDP)を生成する
+ family=AF_INET, AF_INET6, AF_UNIX,
+ socket=SOCKET_DGRAM
```
coroutine loop.create_datagram_endpoint(
    protocol_factory,
    local_addr=None,
    remote_addr=None,
    *,
    family=0,
    proto=0,
    flags=0,
    reuse_port=None,
    allow_broadcast=None,
    sock=None,
)
```

### loop.create_unix_connection
+ Unix接続を生成する
+ family=AF_UNIX
+ socket=SOCK_STREAM
+ Unixのみ使用可能
```
coroutine loop.create_unix_connection(
    protocol_family,
    path=None,
    *,
    ssl=None,
    sock=None,
    server_hostname=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
)
```

## 6. ネットワークサーバの生成
### loop.create_server
+ 
+ 
```
coroutine loop.create_server(
    protocol_factory,
    host=None,
    port=None,
    *,
    family=socket.AF_UNSPEC,
    flags=socket.AI_PASSIVE,
    sock=None,
    backlog=100,
    ssl=None,
    reuse_address=None,
    reuse_port=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
    start_servering=True,
)
```