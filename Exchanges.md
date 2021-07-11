# Exchanges

それぞれの取引所での固有の用法を記載します。

## Bybit

### Initialize

BybitのWebSocketはオーダー・ポジション等の初期値が送信されないのでRESTでの初期化が必要です。

初期化するにはデータストアの`initialize`メソッドを実行します。
引数にはリクエストのコルーチンを可変長で渡します。

```python
async def main():
    async with pybotters.Client(apis=apis, base_url='https://api.bybit.com') as client:
        store = pybotters.BybitDataStore()
        await store.initialize(
            # Inverse
            client.get('/v2/private/order', params={'symbol': 'BTCUSD'}),
            client.get('/v2/private/position/list', params={'symbol': 'BTCUSD'}),
            # USDT
            client.get('/private/linear/order/search', params={'symbol': 'BTCUSDT'}),
            client.get('/private/linear/position/list', params={'symbol': 'BTCUSDT'}),
            client.get('/v2/private/wallet/balance', params={'coin': 'USDT'}),
        )
        # Inverse
        wstask = await client.ws_connect(
            'wss://stream.bybit.com/realtime',
            send_json={'op': 'subscribe', 'args': ['position', 'order']},
            hdlr_json=store.onmessage,
        )
        # USDT
        wstask = await client.ws_connect(
            'wss://stream.bybit.com/realtime_private',
            send_json={'op': 'subscribe', 'args': ['position', 'order', 'wallet']},
            hdlr_json=store.onmessage,
        )
```

- 対応エンドポイント
  - オーダー
    - `/v2/private/order`
    - `/private/linear/order/search`
    - `/futures/private/order`
  - 条件付きオーダー
    - `/v2/private/stop-order`
    - `/private/linear/stop-order/search`
    - `/futures/private/stop-order`
  - ポジション
    - `/v2/private/position/list`
    - `/private/linear/position/list`
    - `/futures/private/position/list`
  - 残高
    - `/v2/private/wallet/balance`

## FTX

### Subaccount

サブアカウントで取引を行う場合はヘッダーにサブアカウントの情報を指定します。([FTX APIドキュメント](https://docs.ftx.com/#authentication))

`pybotters.Client`またはリクエストメソッドの引数`headers`に`FTX-SUBACCOUNT`を指定してください。

```python
async def main():
    async with pybotters.Client(apis=apis, base_url='https://ftx.com/api', headers={'FTX-SUBACCOUNT': 'my_subaccount_1'}) as client:
        # REST
        r = await client.get('/positions') # equal my_subaccount_1
        r = await client.get('/positions', headers={'FTX-SUBACCOUNT': 'my_subaccount_2'})
        # WebSocket
        wstask = await client.ws_connect('wss://ftx.com/ws/', send_json=...) # equal my_subaccount_1
        wstask = await client.ws_connect('wss://ftx.com/ws/', send_json=..., headers={'FTX-SUBACCOUNT': 'my_subaccount_2'})
```

> NOTE:  
本来のFTXの仕様ではWebSocketはヘッダーを指定するものではありませんが、pybottersがそれを判定して自動的にWebSocketの認証メッセージにサブアカウントを付与して送信しています。

### Initialize

FTXのWebSocketはオーダーの初期値が送信されないのでRESTでの初期化が必要です。

初期化するにはデータストアの`initialize`メソッドを実行します。
引数にはリクエストのコルーチンを可変長で渡します。

また、データストアにポジションを用意していますが、FTXのWebSocketにはポジション情報ありません。
その代わりに`initialize`メソッドにポジションのエンドポイントを渡すことで、WebSocketの`fills`チャンネル受信時にREST APIを自動フェッチしてデータストアを更新する機能が有効化されます。(※`fills`チャンネルを購読してください。)
FTXのREST API制限は`30回/1秒`と非常に緩いですが、制限が気になる場合はこの機能は利用しないでください。

```python
async def main():
    async with pybotters.Client(apis=apis, base_url='https://ftx.com/api') as client:
        store = pybotters.FTXDataStore()
        await store.initialize(
            client.get('/orders', params={'market': 'BTC-PERP'}),
            client.get('/positions', params={'showAvgPrice': 'true'}),
        )
        wstask = await client.ws_connect(
            'wss://ftx.com/ws/',
            send_json=[
                {'op': 'subscribe', 'channel': 'orders'},
                {'op': 'subscribe', 'channel': 'fills'},
            ],
            hdlr_json=store.onmessage,
        )
```

- 対応エンドポイント
  - オーダー
    - `/orders`
    - `/conditional_orders`
  - ポジション
    - `/positions` ※ `fills`受信時の自動フェッチを有効化する

### DataStore

FTXのデータストアはWebSocketから受信したデータ形式からデータストアとして扱いやすい形式に加工して格納しています。
特に板情報のデータストアは以下の様に加工しています。
※それ以外のデータストアは`market`名を付与している程度です。

Example:

```python
# input data format
{
    'asks': [[4114.25, 6.263]],
    'bids': [[4112.25, 49.29]]
}
# store.orderbook.find()
[
    {'market': 'BTC-PERP', 'side': 'sell', 'price': 4114.25, 'size': 6.263},
    {'market': 'BTC-PERP', 'side': 'buy', 'price': 4112.25, 'size': 49.29}
]
```

## BitMEX

### Initialize

BitMEXのWebSocketは全ての必要な初期値が送信されます。
その都合上、データストアの生成もWebSocketで初期データを受信したタイミングに行われます。(受信されるまではNoneになります。)

```python
async def main():
    async with pybotters.Client() as client:
        store = pybotters.BTCMEXDataStore()
        wstask = await client.ws_connect(
            'wss://www.btcmex.com/realtime',
            send_json={'op': 'subscribe', 'args': ['orderBookL2_25:XBTUSD']},
            hdlr_json=store.onmessage,
        )
        print(type(store.orderbook))
        # None
        while store.orderbook is None:
            await store.wait()
        print(type(store.orderbook))
        # <class 'pybotters.store.DataStore'>
```

## GMO Coin

### WebSocket

GMOコインのWebSocketのチャンネル購読は [1秒間1回が上限という制限](https://api.coin.z.com/docs/#restrictions) があります。

pybottersの通常の仕様は _send_json_ または _send_str_ の送信メッセージは非同期でリクエストされます。
しかしGMOコインにおいては上記のような制限があり正常にチャンネルを購読できなくなる為、pybottersはGMOコインのWebSocketを自動的に判別して制限を回避します。
メッセージを送信する時に非同期処理のロックし1秒間の待機が行われます。
またこの際正確な1秒間を判別する為にGMOコインのPublic API `GET /public/v1/status` でサーバータイムをメッセージ送信毎にリクエストします。

この仕組みについてユーザー側で操作は不要ですが、購読するチャンネル数ごとに1秒間待機が発生することと、Public APIのリクエストが発生することに注意してください。
