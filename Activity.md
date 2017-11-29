### ViperActivity
Basically, ViperActivity will inherit AppCompatActivity. Custom inherit in ViperActivity see below.

##### Inherit attributes
* open `contentResId: Int` default `R.id.container`. Require ViewGroup id.
* open `layoutResId: Int` default `R.layout.activity_base`. For `setContentView(layoutResId)`
* `fragment: ? extends Fragment` default `null`.
* `presenter: ? extends ViperActivityContract.Presenter` default `null`.
* `container: ViewGroup bindView(contentResId)`

##### Inherit functions
* `hasFragment: Boolean`. Check if already has fragment (because saved instance state) or not.
* open `onRestoreFragment: ? extends Fragment`. This function called if only `hasFragment == true`.
* open `onFragmentRestored(fragment: ? extends Fragment?)`. This function called if only `hasFragment == true` and after onRestoreFragment.
* open `onCreateFragment: ? extends Fragment?`. This function called if only `hasFragment == false`.
* open `onFragmentCreated(fragment: ? extends Fragment?)`. This function called if only `hasFragment == false` and after onCreateFragment.
* open `onCreatePresenter: ? extends ViperActivityContract.Presenter?`. Override this function if only have custom presenter.
* open `onPresenterCreated(presenter: ? extends ViperActivityContract.Presenter?)`. This function called after onCreatePresenter.

### ViperDrawerActivity extends ViperActivity

##### Inherit attributes
* `drawerToggle: ActionBarDrawerToggle`
* `drawerLayout: DrawerLayout by bindView(R.id.drawerLayout)`
* `navigationView: NavigationView by bindView(R.id.navigationView)`

##### Inherit functions
* `isDrawerOpen`. Check is drawer open or not.
* open `onCreateDrawerMenu(inflater: LayoutInflater?, navigationView: NavigationView)`. Override this function for custom the navigation view. Either inflate or set menu id.