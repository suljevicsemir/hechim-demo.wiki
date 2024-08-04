## Document describing navigation between different screens in the project.

Navigating in Compose is implement via **NavHostController** instance which has navigation graph attached to it.
To avoid passing the instance to every screen (or callbacks) we hoist the navigation logic inside view models which is convenient as now we can navigate from view models.

There are two (at least) solutions to this. First one would be to inject flow via interface inside our main app and interact with NavHostController instance directly. Implementation class for that interface should be a singleton.
In this app, we save the reference of NavHostController to implementation class of the Navigator and operate on it. In my opinion makes code cleaner and hides the implementation entirely.

Every screen that can be navigated to should inherit from a class `HechimRoute`:
```
abstract class HechimRoute(val path: String)
class RouteName: HechimRoute("name")
```
Then inside nav graph used like this:
```
 composable(route = RouteName().path) {
        NameRoute()
}
```.
Now we'll explain how to use this. 

interface Navigator {
    fun setNavController(navController: NavHostController)
    fun navigate(route: HechimRoute)
    fun navigate(path: String)
    fun pop()
    fun setHome(path: String)
    fun navigateHome()
    fun navigateAndRemove(route: HechimRoute)
}
```
`setNavController` should be called only once, from your main app. In our case:
```
LaunchedEffect(Unit) {
  mainViewModel.setupNavigation(navController)
}
```
this is saved via our implementation class and will be used later on when we navigate or pop routes.
```
class NavigatorImpl @Inject constructor(): Navigator {
    private lateinit var navigator: NavHostController
    private var homePath: String = ""
    override fun setNavController(navController: NavHostController) {
        navigator = navController
    }
```
Now whenever we want to navigate we invoke one of the following methods:
```
override fun navigate(route: HechimRoute) {
        navigator.navigate(route.path)
    }

override fun navigate(path: String) {
        navigator.navigate(path)
}
```
The rest of the methods just provide interface to our navigator, such as:
```pop``` - removes one route from the stack
```navigateAndRemove(route)``` - removes all routes from the stack and navigates to `route`
```navigateHome``` - navigates to homepage
```setHome(path)``` - sets home path 

Entire implementation is here:

```
@Singleton
class NavigatorImpl @Inject constructor(): Navigator {
    private lateinit var navigator: NavHostController
    private var homePath: String = ""
    override fun setNavController(navController: NavHostController) {
        navigator = navController
    }

    override fun navigate(route: HechimRoute) {
        navigator.navigate(route.path)
    }

    override fun navigate(path: String) {
        navigator.navigate(path)
    }

    override fun pop() {
        navigator.navigateUp()
    }

    override fun setHome(path: String) {
        homePath = path
    }

    override fun navigateHome() {
        if(homePath.isEmpty()) {
            throw NotFoundException("Home path not set, call setHome() before using navigateHome()")
        }
        navigator.navigate(homePath) {
            popUpTo(navigator.graph.findStartDestination().id) {
                inclusive = true
            }
        }
    }

    override fun navigateAndRemove(route: HechimRoute) {
        navigator.navigate(route.path) {
            popUpTo(navigator.graph.findStartDestination().id) {
                inclusive = true
            }
        }
    }
}

```

Only thing left to cover is dependency injection which is pretty straight forward. Inside our *internal* package we make another package *di* and create a class `NavigationModule`.

```
@Module
@InstallIn(SingletonComponent::class)
abstract class NavigationModule {
    @Binds
    abstract fun bindNavigator(navigatorImpl: NavigatorImpl): Navigator
}
```

