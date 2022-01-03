# API Reference

`pybotters` のAPIリファレンスページです

## Client

非同期I/OのHTTPリクエストクライアントクラスです。
リクエストメソッドは ** **非同期関数** ** です。

### class `pybotters.Client`: _(apis: Dict[str, List[str]] | str = {  }, base_url: str = '', **kwargs: Any)_

- Parameters
  - apis - APIキー・シークレットのデータ(optional) ex: `{'exchange': ['key', 'secret']}`
  - base_url - リクエストメソッドの `url` の前方に自動付加するURL(optional)
  - **kwargs - aiohttp.ClientSessionに渡されるキーワード引数(optional)
- *coroutine async-with*  `request`: _(method: str, url: str, *, params: Mapping[str, str] | None = None, data: Any | None = None, auth=Auth, **kwargs: Any) -> _RequestContextManager_
  - method - GET, POST, PUT, DELETE などのHTTPメソッド
  - url - リクエストURL
  - params - URLのクエリ文字列(optional)
  - data - リクエストボディ(optional)
  - headers - リクエストヘッダー(optional)
  - auth - API自動認証の機能の有効/無効。デフォルトで有効。`auth=None`を指定することで無効になります(optional)
  - **kwargs - aiohttp.Client.requestに渡されるキーワード引数(optional)
- *coroutine async-with*  `get`: _(self: Client, url: str, *, params: Mapping[str, str] | None = None, **kwargs: Any) -> _RequestContextManager_
- *coroutine async-with*  `post`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- *coroutine async-with*  `put`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- *coroutine async-with*  `delete`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- *coroutine*  `ws_connect`: _(self: Client, url: str, *, send_str: str | list[str] | None = None, send_bytes: bytes | list[bytes] | None = None, send_json: Any | None = None, hdlr_str: WsStrHandler | None = None, hdlr_bytes: WsBytesHandler | None = None, hdlr_json: WsJsonHandler | None = None, **kwargs: Any) -> asyncio.Task_
  - url - WebSocket URL
  - send_str - WebSocketで送信する文字列。文字列、または文字列のリスト形式(optional)
  - send_json - WebSocketで送信する辞書オブジェクト。辞書、または辞書のリスト形式(optional)
  - send_bytes- WebSocketで送信するバイナリ。バイナリ、またはバイナリのリスト形式(optional)
  - hdlr_str - WebSocketの受信データをハンドリングする関数。第1引数 `msg` に _str_型, 第2引数 `ws` に _WebSocketClientResponse_ 型の変数が渡されます(optional)
  - hdlr_json - WebSocketの受信データをハンドリングする関数。第1引数 `msg` に _Any_ 型(JSON-like), 第2引数 `ws` に _WebSocketClientResponse_ 型の変数が渡されます(optional)
  - hdlr_bytes- WebSocketの受信データをハンドリングする関数。第1引数 `msg` に _bytes_ 型, 第2引数 `ws` に _WebSocketClientResponse_ 型の変数が渡されます(optional)
  - headers - リクエストヘッダー(optional)
  - auth - API自動認証の機能の有効/無効。デフォルトで有効。`auth=None`を指定することで無効になります(optional)
  - **kwargs - aiohttp.ClientSession.ws_connectに渡されるキーワード引数(optional)

Usage:
```python
async def main():
    async with pybotters.Client(apis={'example': ['KEY', 'SECRET']}) as client:
        r = await client.get('https://...', params={'foo': 'bar'})
        print(await r.json())
```
```python
async def main():
    async with pybotters.Client(apis={'example': ['KEY', 'SECRET']}) as client:
        wstask = await client.ws_connect('wss://...', send_json={'foo': 'bar'}, hdlr_json=pybotters.print_handler)
        await wstask
        # Ctrl+C to break
```

> NOTE:  
> 引数`apis`は[省略できます](https://github.com/MtkN1/pybotters/wiki/Advanced-Usage#apis%E3%81%AE%E6%9A%97%E9%BB%99%E7%9A%84%E3%81%AA%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)。

## Basic API

パッケージトップレベルで利用できるHTTPリクエスト関数です。
これらは ** **同期関数** **です。
内部的に`pybotters.Client`をラップしています。

- def `pybotters.request`: _(method: str, url: str, *, params: Mapping[str, str] | None = None, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

- *def*  `pybotters.get`: _(url: str, *, params: Mapping[str, str] | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

- *def*  `pybotters.post`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

- *def*  `pybotters.put`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

- *def*  `pybotters.delete`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

- *def*  `pybotters.ws_connect`: _(url: str, *, send_str: str | List[str] | None = None, send_json: Any | None = None, hdlr_str: WsStrHandler | None = None, hdlr_json: WsJsonHandler | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> None_

- *def*  `pybotters.print_handler`: _(msg: Any, ws: ClientWebSocketResponse) -> None_

- *def*  `pybotters.print`: _(*objects: Any, sep: str = ' ', end: str = '\n', file: Optional[IO[str]] = None, flush: bool = False) -> None_

Usage:
```python
r = pybotters.get('https://...', params={'foo': 'bar'}, apis={'example': ['KEY', 'SECRET']})
print(r.text())
print(r.json())
```
```python
pybotters.ws_connect('wss://...', send_json={'foo': 'bar'}, hdlr_json=pybotters.print_handler, apis={'example': ['KEY', 'SECRET']})
# Ctrl+C to break
```

## DataStore

### class `pybotters.store.DataStoreManager`

データストアマネージャーの抽象クラスです。
データストアの作成・参照・ハンドリングなどの役割を持ちます。
それぞれの取引所のクラスが継承します。

引数

- `auto_cast`: _bool = False_
  - 生成するデータストアに渡すデフォルトの `auto_cast` 値。

メソッド

- `onmessage`: _(msg: Any, ws: ClientWebSocketResponse) -> None_
  - `Client`クラス`ws_connect`メソッドの引数`send_json`に渡すハンドラです。
- `wait`: _() -> None_
  - 非同期メソッド。`onmessage`のイベントがあるまで待機します。

### class `pybotters.store.DataStore`

データストアの抽象クラスです。
WebSocketの1トピックレベルのデータモデルとして継承します。

引数

- `auto_cast`: _bool = False_
  - `True`の場合、データストアに格納されるデータが __文字列型の数字__ であれば __数値__ (intまたはfloat)に変換します。全てのデータを変換可能か検証するので、データの挿入や更新のパフォーマンスが `False` の場合より低下します。

メソッド

- `get`: _(item: Item) -> Dict[str, Any] | None_
  - 一意のキーを指定してアイテムを取得します。該当がない場合はNoneが返却されます。
- `find`: _(query: Item = {  }) -> List[Item]_
  - キーを指定して一致するアイテムのリストを取得します。指定しない場合は全件を取得します。
- `wait`: _() -> None_
  - 非同期メソッド。データストアの更新(insert/update/delete)イベントがあるまで待機します。

### class `pybotters.BybitInverseDataStore`

Bybit Inverse契約のデータストアマネージャーです。

データストア

- `orderbook` (Public Topics: `orderBookL2_25`, `orderBookL2_200`)
  - 専用メソッド
    - `sorted`
- `trade` (Public Topics: `trade`)
- `insurance` (Public Topics: `insurance`)
- `instrument` (Public Topics: `instrument_info`)
- `kline` (Public Topics: `klineV2`)
- `position` (Public Topics: `position`)
  - 専用メソッド
    - `one`
    - `both`
- `execution` (Private Topics: `execution`)
- `order` (Private Topics: `order`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `stoporder` (Private Topics: `stop_order`)
  - アクティブオーダーのみ(トリガー済みは削除される)

プロパティ

- `timestamp_e6` (Public Topics: `orderBookL2_25`, `orderBookL2_200`, `instrument_info`, `klineV2`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /v2/private/order` (DataStore: `order`)
    - `GET /futures/private/order` (DataStore: `order`)
    - `GET /v2/private/stop-order` (DataStore: `stoporder`)
    - `GET /futures/private/stop-order` (DataStore: `stoporder`)
    - `GET /v2/private/position/list` (DataStore: `position`)
    - `GET /futures/private/position/list` (DataStore: `position`)

### class `pybotters.BybitUSDTDataStore`

Bybit USDT契約のデータストアマネージャーです。

データストア

- `orderbook` (Public Topics: `orderBookL2_25`, `orderBookL2_200`)
  - 専用メソッド
    - `sorted`
- `trade` (Public Topics: `trade`)
- `instrument` (Public Topics: `instrument_info`)
- `kline` (Public Topics: `candle`)
- `position` (Private Topics: `position`)
  - 専用メソッド
    - `one`
    - `both`
- `execution` (Private Topics: `execution`)
- `order` (Private Topics: `order`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `stoporder` (Private Topics: `stop_order`)
  - アクティブオーダーのみ(トリガー済みは削除される)
- `wallet` (Private Topics: `wallet`)

プロパティ

- `timestamp_e6` (Public Topics: `orderBookL2_25`, `orderBookL2_200`, `instrument_info`, `candle`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /private/linear/order/search` (DataStore: `order`)
    - `GET /private/linear/stop-order/search` (DataStore: `stoporder`)
    - `GET /private/linear/position/list` (DataStore: `position_usdt`)
    - `GET /v2/private/wallet/balance` (DataStore: `wallet`)

### class `pybotters.BybitDataStore`

(廃止予定) Bybit Inverse/USDT共通のデータストアマネージャーです。

データストア

- `orderbook` (Public Topics: `orderBookL2_25`, `orderBookL2_200`)
  - 専用メソッド
    - `sorted`
- `trade` (Public Topics: `trade`)
- `insurance` (Public Topics: `insurance`)
- `instrument` (Public Topics: `instrument_info`)
- `kline` (Public Topics: `klineV2`, `candle`)
- `position_inverse` (Public Topics: `position` in Inverse)
  - インバース契約(無期限/先物)用のポジション
- `position_usdt` (Private Topics: `position` in USDT)
  - USDT契約用のポジション
- `execution` (Private Topics: `execution`)
- `order` (Private Topics: `order`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `stoporder` (Private Topics: `stop_order`)
  - アクティブオーダーのみ(トリガー済みは削除される)
- `wallet` (Private Topics: `wallet`)

プロパティ

- `timestamp_e6` (Public Topics: `orderBookL2_25`, `orderBookL2_200`, `instrument_info`, `klineV2`, `candle`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /v2/private/order` (DataStore: `order`)
    - `GET /private/linear/order/search` (DataStore: `order`)
    - `GET /futures/private/order` (DataStore: `order`)
    - `GET /v2/private/stop-order` (DataStore: `stoporder`)
    - `GET /private/linear/stop-order/search` (DataStore: `stoporder`)
    - `GET /futures/private/stop-order` (DataStore: `stoporder`)
    - `GET /v2/private/position/list` (DataStore: `position_inverse`)
    - `GET /futures/private/position/list` (DataStore: `position_inverse`)
    - `GET /private/linear/position/list` (DataStore: `position_usdt`)
    - `GET /v2/private/wallet/balance` (DataStore: `wallet`)

### class `pybotters.FTXDataStore`

FTXのデータストアマネージャー。

データストア

- `ticker` (Public Channels: `ticker`)
- `markets` (Public Channels: `markets`)
- `trades` (Public Channels: `trades`)
- `orderbook` (Public Channels: `orderbook`, `orderbookGrouped`)
  - 専用メソッド
    - `sorted`
- `fills` (Private Channels: `fills`)
- `orders` (Private Channels: `orders`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `positions` (REST API: `GET /positions`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /orders` (DataStore: `orders`)
    - `GET /conditional_orders` (DataStore: `orders`)
    - `GET /positions` (DataStore: `positions`)
      - `fills` 受信時に `GET /positions` の自動フェッチする機能が有効化される。

### class `pybotters.BinanceDataStore`

Binanceのデータストアマネージャー(※v0.4.0: Binance Futures USDⓈ-Mのみ)

データストア

- `trade` (Market Streams: `aggTrade`, `trade`)
- `markprice` (Market Streams: `markPriceUpdate`)
- `kline` (Market Streams: `kline`)
- `continuouskline` (Market Streams: `continuous_kline`)
- `ticker` (Market Streams: `24hrMiniTicker`, `24hrTicker`)
- `bookticker` (Market Streams: `bookTicker`)
- `liquidation` (Market Streams: `forceOrder`)
- `orderbook` (Market Streams: `depthUpdate`)
  - 専用メソッド
    - `sorted`
  - 専用プロパティ
    - `initialized`
      - REST API(`GET /fapi/v1/depth`)によってinitializeされた場合Trueになる
- `balance` (User Data Streams: `ACCOUNT_UPDATE`)
- `position` (User Data Streams: `ACCOUNT_UPDATE`)
- `order` (User Data Streams: `ORDER_TRADE_UPDATE`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)

プロパティ

- `listenkey` (User Data Streams: `POST /fapi/v1/listenKey`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /fapi/v1/depth` (DataStore: `orderbook`)
      - [Binance APIドキュメント](https://binance-docs.github.io/apidocs/futures/en/#how-to-manage-a-local-order-book-correctly)に従ってWebSocket接続後にinitializeすること。
      - `orderbook` データストアの `initialized` がTrueになる。
    - `GET /fapi/v2/balance` (DataStore: `balance`)
    - `GET /fapi/v2/positionRisk` (DataStore: `position`)
    - `GET /fapi/v1/openOrders` (DataStore: `order`)
    - `POST /fapi/v1/listenKey` (Property: `listenkey`)
      - プロパティ `listenkey` にlistenKeyが格納され30分ごとに `PUT /fapi/v1/listenKey` のリクエストがスケジュールされる。

### class `pybotters.BitMEXDataStore`

BitMEXのデータストアマネージャー。

データストア

- `orderbook`
- `trade`
- `instrument`
- `liquidation`
- `quote`
- `order`
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `execution`
- `position`
- `margin`

### class `pybotters.GMOCoinDataStore`

GMOコインのデータストアマネージャー。

データストア

- `ticker` (Public WebSocket API: `ticker`)
- `orderbooks` (Public WebSocket API: `orderbooks`)
  - 専用メソッド
    - `sorted`
  - 専用プロパティ
    - `timestamp`
- `trades` (Public WebSocket API: `trades`)
- `orders` (Private WebSocket API: `orders`)
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `positions` (Private WebSocket API: `positions`)
- `executions` (Private WebSocket API: `executions`)
- `position_summary` (Private WebSocket API: `position_summary`)

専用メソッド

- `initialize`
  - 対応エンドポイント
    - `GET /private/v1/latestExecutions` (DataStore: `executions`)
    - `GET /private/v1/activeOrders` (DataStore: `orders`)
    - `GET /private/v1/openPositions` (DataStore: `positions`)
    - `GET /private/v1/positionSummary` (DataStore: `position_summary`)