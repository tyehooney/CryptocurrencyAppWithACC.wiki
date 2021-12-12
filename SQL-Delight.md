### SQL Delight
- Java/Kotlin 환경에서 SQLite로 DB를 관리하는 코드를 생성하는 크로스 플랫폼 DB 라이브러리
- 안드로이드에 국한되지 않고 다양한 플랫폼에서 활용 가능
    - Room을 사용하는 것보다 쿼리 작성의 자유도가 높지만 Create, Insert, Delete, Update와 같은 메소드 제공 x -> **sql문을 더 많이 써야 함**
- SQL Delight github : https://github.com/cashapp/sqldelight

#### 프로젝트 적용
- 프로젝트 수준 gradle에 sql delight dependency 적용
``` groovy
buildscript {
    // ...
    dependencies {
        // ...
        classpath 'com.squareup.sqldelight:gradle-plugin:1.5.3'
    }
}
```
- app 모듈 수준 gradle에 sql delight plugin, dependency, DB 패키지 적용
``` groovy
plugins {
    // ...
    id 'com.squareup.sqldelight'
}

// ...

dependencies {

    // ...

    // SQL Delight
    implementation "com.squareup.sqldelight:android-driver:1.5.3"
    implementation "com.squareup.sqldelight:coroutines-extensions-jvm:1.5.3"
}

sqldelight {
    CoinDatabase {
        packageName = "com.tyehooney.cryptocurrencies"
    }
}
```
- `app/src/main` 디렉토리에 `sqldelight` 디렉토리 생성  
  
![eeeee](https://user-images.githubusercontent.com/48874574/145710570-bb8f6893-616b-462e-9043-e864bb101035.png)  

- 테이블 및 사용할 쿼리 생성
```sql
CREATE TABLE coinEntity (
    id TEXT NOT NULL PRIMARY KEY,
    isActive INTEGER NOT NULL,
    isNew INTEGER NOT NULL,
    name TEXT,
    rank INTEGER,
    symbol TEXT,
    type TEXT
);

getCoins:
SELECT *
FROM coinEntity;

saveCoin:
INSERT OR REPLACE
INTO coinEntity
VALUES(?, ?, ?, ?, ?, ?, ?);
```
- DB 테이블을 설정하면 `Transacter`를 상속받은 DB 인터페이스가 생성됨
    - 해당 테이블을 다루는 쿼리 객체(`CoinEntityQueries`)로 이전에 설정한 쿼리들(`getCoins`, `saveCoin`) 메소드로 사용할 수 있음
``` kotlin
public interface CoinDatabase : Transacter {
  public val coinEntityQueries: CoinEntityQueries

  public companion object {
    public val Schema: SqlDriver.Schema
      get() = CoinDatabase::class.schema

    public operator fun invoke(driver: SqlDriver): CoinDatabase =
        CoinDatabase::class.newInstance(driver)
  }
}
```
- local repository 구현체에서 Database 인터페이스를 주입하여 사용
``` kotlin
class LocalCoinRepositoryImpl(
    db: CoinDatabase
) : LocalCoinRepository {

    private val queries = db.coinEntityQueries
    override suspend fun getCoins(): List<CoinEntity> =
        withContext(Dispatchers.IO) {
            queries.getCoins().executeAsList()
        }

    override suspend fun saveCoin(coinDto: CoinDto) {
        withContext(Dispatchers.IO) {
            coinDto.apply {
                queries.saveCoin(
                    id = id,
                    isActive = if (isActive) 1 else 0,
                    isNew = if (isNew) 1 else 0,
                    name = name,
                    rank = rank.toLong(),
                    symbol = symbol,
                    type = type
                )
            }
        }
    }
}
```

