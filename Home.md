# swagger-spec-mgr

## build & deploy
  ```bash
  DIR_SPEC_MGR=${cloneしたgit作業ディレクトリ}
  VERSION=${リリースバージョン}

  cd ${DIR_SPEC_MGR}/build
  ./build-product.sh
  cd ${DIR_SPEC_MGR}/dist/
  tar xzf ./swagger-spec-mgr_${VERSION}_product.tar.gz
  ```

## start server
  ``` bash
  ${DIR_SPEC_MGR}/dist/swagger-spec-mgr_${VERSION}/bin/server start
  tail -f ${DIR_SPEC_MGR}/dist/swagger-spec-mgr_${VERSION}/log/swagger-spec-mgr.log
  ```

## swagger-ui
  http://localhost:18080/v1/swagger-ui.html

## swagger.json
  http://localhost:18080/v1/api-docs

## stop server
  ``` bash
  ${DIR_SPEC_MGR}/dist/swagger-spec-mgr_${VERSION}/bin/server stop
  ```
