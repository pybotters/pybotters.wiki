
# Example

このページでは `pybotters` を利用したbotの実装例を紹介します。

## bitFlyer

[ペ（@peihsun3）さん ](https://twitter.com/peihsun3)による実践的なサンプル bot です。
高度なロジックが組まれた、実稼働レベルの素晴らしいコードです。

**pybotters-magito-mm**

mmbot のサンプル  
https://github.com/ko0hi/pybotters-magito-mm

**pybotters-inago-flyer**

イナゴ bot のサンプル  
https://github.com/ko0hi/pybotters-inago-flyer

これらを参考にすることで pybotters や非同期処理の応用を学ぶことができると思います。
逆にそれらについて初心者の場合は参考にするのは難易度が高いかもしれません。

## Bybit インバース無期限契約

### 低頻度botのサンプル

ローソク足(1分足)を元にトレードを行うbot

```python
import asyncio
import time

import pybotters


# apis
apis = {
    'bybit': ['BYBIT_API_KEY', 'BYBIT_API_SECRET']
}

async def main():
    async with pybotters.Client(apis=apis, base_url='https://api.bybit.com') as client:
        # 必要な初期処理
        ...

        # メインループ
        while True:
            # REST APIデータ並列リクエスト
            resps = await asyncio.gather(
                client.get('/v2/public/kline/list', params={
                    'symbol': 'BTCUSD', 'interval': 1, 'from': int(time.time()) - 3600
                }),
                client.get('/v2/private/order', params={'symbol': 'BTCUSD'}),
                client.get('/v2/private/position/list', params={'symbol': 'BTCUSD'}),
            )
            kline, order, position = await asyncio.gather(*[r.json() for r in resps])

            # シグナル計算
            """
            something awesome logic...
            """
            cond = 'Whether to execute...'
            side = 'Buy or Sell...'
            qty = 'Calculated value...'

            # オーダー執行
            if cond:
                await client.post('/v2/private/order/create', data={
                    'symbol': 'BTCUSD',
                    'side': side,
                    'order_type': 'Market',
                    'qty': qty,
                    # 'price': price,
                    'time_in_force': 'GoodTillCancel',
                })

            # 待機(60秒)
            await asyncio.sleep(60.0)


# 非同期メイン関数を実行(Ctrl+Cで終了)
if __name__ == '__main__':
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        pass
```

### 高頻度botの場合

板情報を元にトレードを行うbot

```python
import asyncio

import pybotters


# apis
apis = {
    'bybit': ['...', '...'],
}

async def main():
    async with pybotters.Client(apis=apis, base_url='https://api.bybit.com') as client:
        # データストアのインスタンスを生成する
        store = pybotters.BybitDataStore()

        # REST API由来のデータ(オーダー・ポジション・残高)を初期データとしてデータストアに挿入する
        await store.initialize(
            client.get('/v2/private/order', params={'symbol': 'BTCUSD'}),
            client.get('/v2/private/position/list', params={'symbol': 'BTCUSD'}),
            client.get('/v2/private/wallet/balance', params={'symbol': 'BTCUSD'}),
        )

        # WebSocket接続
        wstask = await client.ws_connect(
            'wss://stream.bybit.com/realtime',
            send_json={'op': 'subscribe', 'args': [
                'orderBookL2_25.BTCUSD',
                'trade.BTCUSD',
                'instrument_info.100ms.BTCUSD',
                'position',
                'execution',
                'order',
            ]},
            hdlr_json=store.onmessage,
        )

        # WebSocketでデータを受信するまで待機
        while not all([
            len(store.orderbook),
            len(store.instrument),
        ]):
            await store.wait()

        # その他必要な初期処理
        ...

        # メインループ
        while True:
            # データ参照
            orderbook = store.orderbook.find()
            order = store.order.find()
            position = store.position_inverse.find()

            # シグナル計算
            """
            something awesome logic...
            """
            cond = 'Whether to execute...'
            side = 'Buy or Sell...'
            qty = 'Calculated value...'
            price = 'Amazing price...'

            # オーダー執行
            if cond:
                # 高頻度では重複オーダーしないようにオーダー後WebSocketでデータ受信するまで待機させる
                # RESTの応答よりWebSocketのイベントの方が速い可能性があるので先にイベント待機タスクをスケジュールする
                event = asyncio.create_task(store.order.wait())
                await client.post('/v2/private/order/create', data={
                    'symbol': 'BTCUSD',
                    'side': side,
                    'order_type': 'Limit',
                    'qty': qty,
                    'price': price,
                    'time_in_force': 'GoodTillCancel',
                })
                await event

            # 板情報のイベントまで待機
            await store.orderbook.wait()


# 非同期メイン関数を実行(Ctrl+Cで終了)
if __name__ == '__main__':
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        pass
```

## FTX

### MOVE市場のWebSocketを自動購読・解除するカスタムハンドラのサンプル

特にデイリーMOVE市場は毎日上場・満期が発生するが、`markets`チャンネルで配信される情報に合わせて他のWebSocketチャンネル(`ticker`,`trades`,`orderbook`)を自動的に購読・解除する。
main関数においては、`orderbook`ストアに存在する市場をチェックしている。

```py
import asyncio
import pybotters
from collections import defaultdict
from rich.console import Console

console = Console()

class FTXMoveHandler:
    def __init__(self, store: pybotters.FTXDataStore):
        self.store = store
        self.subscribed = defaultdict(set)

    async def onmessage(self, msg, ws: pybotters.aiohttp.ClientWebSocketResponse):
        # store onmessage
        self.store.onmessage(msg, ws)

        # custom onmessage
        if "data" not in msg:
            # subscribed or unsubscribed message
            if msg["type"] != "pong":
                console.log("receive message:")
                console.log(f"< {msg}")
            if msg["type"] == "subscribed":
                if market := msg.get("market"):
                    self.subscribed[market].add(msg["channel"])
            elif msg["type"] == "unsubscribed":
                if market := msg.get("market"):
                    if msg["channel"] in self.subscribed[market]:
                        self.subscribed[market].remove(msg["channel"])
                        if not len(self.subscribed[market]):
                            del self.subscribed[market]
                    # delete unsubscribed market records
                    result = self.store[msg["channel"]].find({"market": market})
                    self.store[msg["channel"]]._delete(result)
        else:
            # markets channel message
            if msg.get("channel") == "markets":
                # prepare
                move_markets = {}
                markets = msg["data"]["data"]
                for market in markets.values():
                    if future := market.get("future"):
                        # if future["type"] == "move" and future["group"] == "daily": # for daily
                        if future["type"] == "move":
                            move_markets[future["name"]] = future
                # request subscribe
                for market in move_markets.values():
                    if market["name"] not in self.subscribed:
                        requests = [
                            {"op": "subscribe", "channel": "ticker", "market": market["name"]},
                            {"op": "subscribe", "channel": "trades", "market": market["name"]},
                            {"op": "subscribe", "channel": "orderbook", "market": market["name"]},
                        ]
                        for req in requests:
                            console.log("send message:")
                            console.log(f'> {req}')
                            await ws.send_json(req)
                # request unsubscribe
                for market in self.subscribed:
                    if market not in move_markets:
                        requests = [
                            {"op": "unsubscribe", "channel": "ticker", "market": market},
                            {"op": "unsubscribe", "channel": "trades", "market": market},
                            {"op": "unsubscribe", "channel": "orderbook", "market": market},
                        ]
                        for req in requests:
                            console.log("send message:")
                            console.log(f'> {req}')
                            await ws.send_json(req)

async def main():
    async with pybotters.Client() as client:
        store = pybotters.FTXDataStore()
        handler = FTXMoveHandler(store)
        wstask = await client.ws_connect(
            "wss://ftx.com/ws",
            send_json={"op": "subscribe", "channel": "markets"},
            hdlr_json=handler.onmessage,
        )

        # check markets in orderbook store
        orderbook_markets = set()
        while True: # Ctrl+C to break
            current = set(x["market"] for x in store.orderbook.find())
            if current != orderbook_markets:
                orderbook_markets = current
                console.log("current orderbook markets:")
                console.log(orderbook_markets)
            await store.orderbook.wait()
        """
        bot logic or anyting ...
        """

try:
    asyncio.run(main())
except KeyboardInterrupt:
    pass
```