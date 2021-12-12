### Compose
- 네이티브 UI를 빌드하기 위한 Android의 최신 도구 키트
- 기존에 사용했던 레이아웃 xml을 따로 사용하지 않고 kotlin 코드만으로 구현 가능
- 기존의 RecyclerView의 경우 Adapter, ViewHolder 클래스 등 작성할 코드에 비해 간단한 코드로 구현 가능(by LazyColumn)
- **Flutter**에서 화면 구성하는 방식과 유사한 듯?
``` kotlin
// 가상화폐 리스트 화면
@Composable
fun CoinListScreen(
    navController: NavController,
    viewModel: CoinListViewModel = hiltViewModel()
) {
    val state = viewModel.state.value
    Box(modifier = Modifier.fillMaxSize()) {
        LazyColumn(modifier = Modifier.fillMaxSize()) {
            items(state.coins) { coin ->
                CoinListItem(
                    coin = coin,
                    onItemClick = {
                        navController.navigate(Screen.CoinDetailScreen.route + "/${coin.id}")
                    }
                )
            }
        }
        // ...
    }
}
```

``` kotlin
// 가상화폐 리스트 아이템
@Composable
fun CoinListItem(
    coin: Coin,
    onItemClick: (Coin) -> Unit
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onItemClick(coin) }
            .padding(16.dp),
        horizontalArrangement = Arrangement.SpaceBetween
    ) {
        Text(
            text = "${coin.rank}. ${coin.name} (${coin.symbol})",
            style = MaterialTheme.typography.body1,
            overflow = TextOverflow.Ellipsis
        )
        Text(
            text = if (coin.isActive) "active" else "inactive",
            color = if (coin.isActive) Color.Green else Color.Red,
            fontStyle = FontStyle.Italic,
            textAlign = TextAlign.End,
            style = MaterialTheme.typography.body2,
            modifier = Modifier.align(CenterVertically)
        )
    }
}
```
#### Compose에서의 Navigation
- nav_graph.xml을 사용하지 않고 화면 라우팅 가능
- 사용자 지정 string으로 만든 route와 그 route에 보여줄 화면에 대한 Compose method로 composable method로 경로 설정
- url을 사용하는 것과 유사하게 '/'로 parameter 설정 가능
  - 전달받은 parameter 값은 다음 화면 ViewModel 객체의 SavedStateHandle 객체를 통하여 가져올 수 있음
``` kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CryptocurrencyAppYTTheme {
                Surface(color = MaterialTheme.colors.background) {
                    val navController = rememberNavController()
                    NavHost(
                        navController = navController,
                        startDestination = Screen.CoinListScreen.route
                    ) {
                        composable(
                            route = Screen.CoinListScreen.route // custom string route
                        ) {
                            CoinListScreen(navController)
                        }
                        composable(
                            route = Screen.CoinDetailScreen.route + "/{"+ PARAM_COIN_ID +"}" // custom string route with parameter
                        ) {
                            CoinDetailScreen()
                        }
                    }
                }
            }
        }
    }
}
```