## General
The [framework afterburner](http://afterburner.adam-bien.com/) is used to create the FXML Views and their corresponding Controllers/Presenters.
In this project views can be of two types:
* FXMLView - Standard Afterburner View
* ContentView - Extension for FXMLView, with additional lifecycle callbacks for its presenter.

## Content View
A content view offers callbacks on the state changes of the UI.
To receive Callbacks the ContentView must be inside of a `MenuContentfulViewWrapper` instance.
The Presenter of the ContentView specialisation must implement `ContentfulViewLifeCycle` to work.   

## Extends ContentView<T extends ViewModel>
To access the LC callbacks inside the view you may overwrite `ContentView`'s implementation.
> :warning: **If `super(args...)` is not called manually**: the LC method will not be invoked inside the presenter.

## Use LC Callbacks inside the Presenter
The presenter has to implement `ContentfulViewLifeCycle<? extends ViewModel>` (Example:`class Presenter implements ContentfulViewLifeCycle<ViewModelImpl>`) 
