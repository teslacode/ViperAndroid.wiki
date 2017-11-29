### ViperFragment

##### Inherit attributes
* open `menuResId: Int`. The menu id will inflate.
* open `attachToRoot: Boolean`
* open `layoutResId: Int`. For decide which layout fragment will inflate.
* `presenter: ViperFragmentContract.Presenter`

##### Inherit functions
* `hasOptionsMenu`. True if menuResId not null.
* open `onCreatePresenter: ? extends ViperActivityContract.Presenter?`. Override this function if only have custom presenter.
* open `onPresenterCreated(presenter: ? extends ViperActivityContract.Presenter?)`. This function called after onCreatePresenter.

### ViperDialogFragment

##### Inherit attributes
* open `layoutResId: Int`. For decide which layout fragment will inflate.
* `presenter: ViperFragmentContract.Presenter`

##### Inherit functions
* open `onCreatePresenter: ? extends ViperActivityContract.Presenter?`. Override this function if only have custom presenter.
* open `onPresenterCreated(presenter: ? extends ViperActivityContract.Presenter?)`. This function called after onCreatePresenter.