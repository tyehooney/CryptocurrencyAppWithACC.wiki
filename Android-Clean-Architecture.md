### Android Clean Architecture
- 안드로이드에서 권장하는 아키텍쳐 구조
- 본 프로젝트에서는 단일 모듈 내 **Data**(di, local, remote), **Domain**(model, repository, usecase), **Presentation**(ui, viewmodel)으로 패키지 구성
<details>
<summary>프로젝트 상세 구조</summary>
<div markdown="1">       

  ``` bash
├─java
│  └─com
│      └─tyehooney
│          └─cryptocurrencies
│              │  CryptocurrenciesApp.kt
│              │
│              ├─common
│              │      Constants.kt
│              │      Resource.kt
│              │
│              ├─data
│              │  ├─di
│              │  │      AppModule.kt
│              │  │
│              │  ├─local
│              │  │      CoinEntityToCoin.kt
│              │  │      LocalCoinRepositoryImpl.kt
│              │  │
│              │  └─remote
│              │      │  CoinPaprikaApi.kt
│              │      │  RemoteCoinRepositoryImpl.kt
│              │      │
│              │      └─dto
│              │              CoinDetailDto.kt
│              │              CoinDto.kt
│              │              Contract.kt
│              │              Links.kt
│              │              LinksExtended.kt
│              │              Parent.kt
│              │              Stats.kt
│              │              Tag.kt
│              │              TeamMember.kt
│              │              Whitepaper.kt
│              │
│              ├─domain
│              │  ├─model
│              │  │      Coin.kt
│              │  │      CoinDetail.kt
│              │  │
│              │  ├─repository
│              │  │      LocalCoinRepository.kt
│              │  │      RemoteCoinRepository.kt
│              │  │
│              │  └─use_case
│              │      ├─get_coin
│              │      │      GetCoinUseCase.kt
│              │      │
│              │      └─get_coins
│              │              GetCoinsUseCase.kt
│              │
│              └─presentation
│                  │  MainActivity.kt
│                  │  Screen.kt
│                  │
│                  ├─coin_detail
│                  │  │  CoinDetailScreen.kt
│                  │  │  CoinDetailState.kt
│                  │  │  CoinDetailViewModel.kt
│                  │  │
│                  │  └─components
│                  │          CoinTag.kt
│                  │          TeamListItem.kt
│                  │
│                  ├─coin_list
│                  │  │  CoinListScreen.kt
│                  │  │  CoinListState.kt
│                  │  │  CoinListViewModel.kt
│                  │  │
│                  │  └─components
│                  │          CoinListItem.kt
│                  │
│                  └─ui
│                      └─theme
│                              Color.kt
│                              Shape.kt
│                              Theme.kt
│                              Type.kt
│
└─sqldelight
    └─coindb
            coinEntity.sq
```
  
</div>
</details>  

#### Data
- `di`, `remote`, `local`로 구성
- `di`에 프로젝트에서 사용될 interface의 의존성을 부여하는 **Hilt** Module 적용
- `remote`, `local`에 각각 다른 repository 인터페이스의 구현체 구성
  - `remote`와 `local`에서 데이터가 사용되는 방식이 다르기 때문에 각각 다른 인터페이스를 구현함
- `remote` 패키지는 REST api를 쓰는 **Retrofit interface**와 api 응답 형식에 따른 DTO로 구성
- `local` 패키지는 **SQLDelight**에 의해 만들어진 Entity 클래스와 쿼리를 활용한 repository 인터페이스 구현체로 구성  

#### Domain
- `model`, `repository`, `usecase`로 구성
- `model`는 화면에 보여질 데이터의 구조를 나타내는 data class로 구성
- `repository`는 local, remote 환경에서 사용될 repository 인터페이스로 구성
- `usecase`는 프로젝트에서 사용될 각각의 기능을 구현한 **Usecase** 클래스로 구성
  - 각 Usecase 클래스에 remote, local repository와 `invoke()` 메소드를 통해 데이터를 불러와서 그 결과를 보여주는 비즈니스 로직을 구현

#### Presentation
- 각 화면별로 하위 디렉토리 구성
- 각 화면 디렉토리에 `components`, `screen`, `state`, `viewModel`로 구성
  - `components`는 **Compose**로 화면에 그려질 View를 나타내는 method로 구성
  - `screen`는 `components`에 있는 Compose method들을 사용한 하나의 화면을 나타내는 method로 구성
  - `state`는 data class로, 각 화면에서 요청한 정보 결과의 상태를 나타냄
  - `viewModel`에서 화면에서 사용될 기능을 Usecase 객체로 주입받아서 사용함
    - 기능의 결과를 state 객체로 담아서 Compose의 State를 활용하여 Screen으로 상태 전달
    - 이전 화면에서부터 전달받는 정보는 **SavedStateHandle** 객체로 주입받음
