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
+ 