# API Reference

`pybotters` のAPIリファレンスページです

## Top Level Functions

パッケージトップレベルで利用できるHTTPリクエスト関数です。
これらの関数は同期的に実行されます。
内部的には`pybotters.Client`をラップしています。

`pybotters.request`: _(method: str, url: str, *, params: Mapping[str, str] | None = None, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

`pybotters.get`: _(url: str, *, params: Mapping[str, str] | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

`pybotters.post`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

`pybotters.put`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

`pybotters.delete`: _(url: str, *, data: Any | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> SyncClientResponse_

`pybotters.ws_connect`: _(url: str, *, send_str: str | List[str] | None = None, send_json: Any | None = None, hdlr_str: WsStrHandler | None = None, hdlr_json: WsJsonHandler | None = None, apis: Dict[str, List[str]] | str = {  }, **kwargs: Any) -> None_

`pybotters.print_handler`: _(msg: Any, ws: ClientWebSocketResponse) -> None_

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

> NOTE:  
引数`apis`は[省略できます](https://github.com/MtkN1/pybotters/wiki/Advanced-Usage#apis%E3%81%AE%E6%9A%97%E9%BB%99%E7%9A%84%E3%81%AA%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)。

## Client

非同期I/OのHTTPリクエストクラスです。
これらのメソッドは非同期で実行されます。

### class `pybotters.Client`: _(apis: Dict[str, List[str]] | str = {  }, base_url: str = '', **kwargs: Any)_

- `request`: _(method: str, url: str, *, params: Mapping[str, str] | None = None, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- `get`: _(self: Client, url: str, *, params: Mapping[str, str] | None = None, **kwargs: Any) -> _RequestContextManager_
- `post`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- `put`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- `delete`: _(self: Client, url: str, *, data: Any | None = None, **kwargs: Any) -> _RequestContextManager_
- `ws_connect`: _(self: Client, url: str, *, send_str: str | List[str] | None = None, send_json: Any | None = None, hdlr_str: WsStrHandler | None = None, hdlr_json: WsJsonHandler | None = None, **kwargs: Any) -> asyncio.Task_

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
引数`apis`は[省略できます](https://github.com/MtkN1/pybotters/wiki/Advanced-Usage#apis%E3%81%AE%E6%9A%97%E9%BB%99%E7%9A%84%E3%81%AA%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)。

## DataStore

### class `pybotters.store.DataStoreInterface`

データストアインターフェースの抽象クラスです。
それぞれの取引所のクラスが継承します。

- `onmessage`: _(msg: Any, ws: ClientWebSocketResponse) -> None_
  - クライアントクラス`ws_connect`の引数`send_json`に渡すハンドラです。
- `wait`: _() -> None_
  - 非同期メソッド。`onmessage`のイベントがあるまで待機します。

### class `pybotters.store.DataStore`

データストアの抽象クラスです。
WebSocketの1トピックレベルのデータモデルとして継承します。

- `get`: _(item: Item) -> Dict[str, Any] | None_
  - 一意のキーを指定してアイテムを取得します。該当がない場合はNoneが返却されます。
- `find`: _(query: Item = {  }) -> List[Item]_
  - キーを指定して一致するアイテムのリストを取得します。指定しない場合は全件を取得します。
- `wait`: _() -> None_
  - 非同期メソッド。データストアの更新(insert/update/delete)イベントがあるまで待機します。

### class `pybotters.BybitDataStore`

Bybitのデータストアインターフェースです。
以下のデータストアを持っています。

- `orderbook`
  - 専用メソッド
    - `sorted`
- `trade`
- `insurance`
- `instrument`
- `kline`
- `position_inverse`
  - インバース契約(無期限/先物)用のポジション
- `position_usdt`
  - USDT契約用のポジション
- `execution`
- `order`
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `stoporder`
  - アクティブオーダーのみ(トリガー済みは削除される)
- `wallet`

専用メソッド

- `initialize`

### class `pybotters.BTCMEXDataStore`

BTCMEXのデータストアインターフェース。
以下のデータストアを持っています。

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

### class `pybotters.FTXDataStore`

FTXのデータストアインターフェース。
以下のデータストアを持っています。

- `ticker`
- `markets`
- `trades`
- `orderbook`
  - 専用メソッド
    - `sorted`
- `fills`
- `orders`
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)
- `positions`

専用メソッド

- `initialize`

### class `pybotters.BinanceDataStore`

** **試験的** ** Binanceのデータストアインターフェース。
以下のデータストアを持っています。

- `trade`
- `bookticker`
- `balance`
- `position`
- `order`
  - アクティブオーダーのみ(約定・キャンセル済みは削除される)