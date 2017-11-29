### ViperContract
* ViewBehavior

* Presenter
    * `unregister`. Called when view destroyed.
    
* Interactor
    * `unregister`. Called when view destroyed.
    * `setInteractorOutput`. Called when Interactor created and the output should implemented in presenter.

* InteractorOutput

* Router
    * `startActivity(intent: Intent)`
    * `startActivity(intent: Intent, options: Bundle?)`
    * `startActivity(intent: Intent, requestCode: Int)`
    * `unregister`. Called when view destroyed.
    
### ViperActivityContract
* ViewBehavior extends ViperContract.ViewBehavior
    * `setTitle(title: String)`
    * `setTitle(titleResId: Int)`
    * `showToolbar`. Showing action bar.
    * `hideToolbar`. Hiding action bar.
    * `showBackButton`. Showing back button / home button.
    * `hideBackButton`. Hiding back button / home button.
    * `restoreFragment(savedInstanceState: Bundle?)`. This function called after presenter decide for restore fragment because `hasFragment == true`.
    * `createFragment(savedInstanceState: Bundle?)`. This function called after presenter decide for create fragment because `hasFragment == false`.
    * `showFragment`. Show fragment with set `visible` the container.
    * `hideFragment`. Hide fragment with set `gone` the container.

* Presenter extends ViperContract.Presenter
    * `onCreate(extras: Bundle?, savedInstanceState: Bundle?)`. Called when presenter created.
    * `onCreateFragment(hasFragment: Boolean, savedInstanceState: Bundle?)`. Called when activity start to create fragment. And the default presenter will check the activity has fragment or not. If has fragment presenter decide to `view?.restoreFragment(savedInstanceState)` and if not presenter decide to `view?.createFragment(savedInstanceState)`.
    * `onPostCreate`. Called when the activity called `onPostCreate`.
    * `onStart`. Called when the activity called `onStart`.
    * `onResume`. Called when the activity called `onResume`.
    * `onStop`. Called when the activity called `onStop`.
    * `onActivityResult`. Called when the activity called `onActivityResult`.
    * `onSavedInstanceState`. Called when the activity called `onSavedInstanceState`.

* Interactor extends ViperContract.Interactor
    * `onCreate(extras: Bundle?, savedInstanceState: Bundle?)`. Called when interactor created.
    * `onPostCreate`. Called when the activity called `onPostCreate`.
    * `onStart`. Called when the activity called `onStart`.
    * `onResume`. Called when the activity called `onResume`.
    * `onStop`. Called when the activity called `onStop`.
    * `onActivityResult`. Called when the activity called `onActivityResult`.
    * `onSavedInstanceState`. Called when the activity called `onSavedInstanceState`.

* InteractorOutput extends ViperContract.InteractorOutput

### ViperDrawerActivityContract
* ViewBehavior extends ViperActivityContract.ViewBehavior
    * `closeDrawers`

* Presenter extends ViperActivityContract.Presenter

* Interactor extends ViperActivityContract.Interactor

* InteractorOutput extends ViperActivityContract.InteractorOutput

### ViperFragmentContract
* ViewBehavior extends ViperContract.ViewBehavior
    * `setTitle(title: String)`
    * `setTitle(titleResId: Int)`
    * `finishActivity`

* Presenter extends ViperContract.Presenter
    * `onCreate(extras: Bundle?, savedInstanceState: Bundle?)`. Called when presenter created.
    * `onViewCreated`. Called when fragment called `onViewCreated`.
    * `onStart`. Called when the fragment called `onStart`.
    * `onResume`. Called when the fragment called `onResume`.
    * `onStop`. Called when the fragment called `onStop`.
    * `onActivityResult`. Called when the fragment called `onActivityResult`.
    * `onSavedInstanceState`. Called when the fragment called `onSavedInstanceState`.

* Interactor extends ViperContract.Interactor
    * `onCreate(extras: Bundle?, savedInstanceState: Bundle?)`. Called when interactor created.
    * `onViewCreated`. Called when fragment called `onViewCreated`.
    * `onStart`. Called when the activity called `onStart`.
    * `onResume`. Called when the activity called `onResume`.
    * `onStop`. Called when the activity called `onStop`.
    * `onActivityResult`. Called when the activity called `onActivityResult`.
    * `onSavedInstanceState`. Called when the activity called `onSavedInstanceState`.

* InteractorOutput extends ViperContract.InteractorOutput
    * `finishActivity`
    
### ViperDialogFragmentContract
* ViewBehavior extends ViperFragmentContract.ViewBehavior
    * `dismiss`

* Presenter extends ViperFragmentContract.Presenter
    * `onCreateDialog`. Called when dialog fragment call `onCreateDialog`.

* Interactor extends ViperFragmentContract.Interactor

* InteractorOutput extends ViperContract.InteractorOutput
    * `dismiss`