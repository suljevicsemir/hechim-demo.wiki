## Short document describing how to handle different UI states in the app

In theory apps how to handle a predefined list of different states:
* loading
* error (with *retry stategy*)
* success
* idle - cases such as change password, where initially we don't load data, but we will later on

Approach in this app is to have predefined (easily configurable) UI for each of these states. Each screen that's used should be wrapped with `HechimScreen`. This Composable has all the predefined states, so we don't have to handle them every time.

Every piece of data (if possible) should be wrapped inside `HechimResource`. Before using any instance of this type, we will know in what state it is:

```
sealed interface HechimResource <out T : Any>{
    data class Success<T: Any>(val data: T) : HechimResource<T>
    data class Error<T: Any>(val error: HechimError) : HechimResource<T>
    data class Loading<T: Any>(val message: String? = null): HechimResource<T>
    data class Nothing<T:Any>(val message: String = ""): HechimResource<T>
}
```

* `Success` - pretty self explanatory, only contains data field which is generic. 
* `Error` - contains `HechimError` object which describes error in greater detail. It's debatable if this is an overkill but we only have to set `message` object anyway.

```
data class HechimError(
    val message: String,
    val buttonTitle: String = "",
    val raw: String = "",
    val code: Int = 400,
)
```
* `Loading` - state we use when we want to describe data loading. We can optionally supply a loading message such as 'Please wait while we load data'. If necessary we can use class to further describe loading - similar to `HechimError`.
* `Nothing` - idle state, UI should not react at all

Before we show an example, let's take a look at UI approach.

```
@Composable
fun HechimScreen(
    config: HechimScreenConfig = HechimScreenConfig(),
    bottomBar: (@Composable () -> Unit)? = null,
    resource: HechimResource<Any>? = null,
    actions: @Composable (RowScope.() -> Unit)? = null,
    navigationViewModel: NavigationViewModel = hiltViewModel(),
    content: @Composable (PaddingValues) -> Unit,
) {
    Scaffold (
        containerColor = config.containerColor,
        bottomBar = {
            if(bottomBar != null) {
                bottomBar()
            }
        },
        topBar = {
            if(!config.canNavigateBack) {
                return@Scaffold
            }
            HechimTopBar(
                config = config,
                actions = actions,
                navigateUp = { navigationViewModel.pop() }
            )
        }
    ){
        content(it)
        LoaderUI(resource)
        ErrorUI(resource)
    }
}
```

Main two parts are `LoaderUI` and `ErrorUI`. These can be *any* UI's you want in your app. In this case, they are wrapped with `AnimatedVisiblity` for a simple animation.

Now, each time our dedicated resource objects change, it will immediately reflect in our UI.

Example, Change Password page.
Initially set to `Nothing` state.

```
viewModelScope.launch {
  _resource.value = HechimResource.Loading("")
  delay(1000)
  _resource.value = `hechimAuthentication`.changePassword(
      _oldPassword.value.text.trim(),
      _newPassword.value.text.trim()
  )
   if(_resource.value is HechimResource.Success) {
         onTextChanged(_oldPassword, "")
         onTextChanged(_newPassword, "")
         onTextChanged(_confirmedPassword, "")
      }
   }
```
On the second line of the previous code snippet we set the value to `HechimResource.Loading`. This will be immediately reflected from UI and display loading UI.
On the following line, `hechimAuthentication` will return a response, either success or error. In both cases, UI will react to it and either display success message or error message.

This goes to all different states in the app - which are applied per screen. If we want to have loaders per different elements we just have to integrate this logic inside some kind of Component wrapper.


