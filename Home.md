# build

``` bash
cd build/
./build-product.sh

```

# deploy

``` bash
cd dist/
tar xzf ./swagger-spec-mgr_*.tar.gz

```


# 動作確認: server control

``` bash
url="localhost:8081"

# 起動
cd swagger-spec-mgr_*/bin/
./server start
echo $?

curl -s -X GET "${url}/v1/users" -w '\nresponse code: %{http_code}\n'


# 重複起動
./server start
echo $?

curl -s -X GET "${url}/v1/users" -w '\nresponse code: %{http_code}\n'

# restart
./server restart
echo $?

curl -s -X GET "${url}/v1/users" -w '\nresponse code: %{http_code}\n'

# stop
./server stop
echo $?

curl -s -X GET "${url}/v1/users" -w '\nresponse code: %{http_code}\n'

# 停止済み
./server stop
echo $?


# 停止状態からのrestart
./server restart
echo $?

curl -s -X GET "${url}/v1/users" -w '\nresponse code: %{http_code}\n'

```


# 動作確認: webapi ※swagger-uiで確認

http://localhost:8081/v1/swagger-ui.html


# 動作確認: 終了

```bash
./server stop

```
