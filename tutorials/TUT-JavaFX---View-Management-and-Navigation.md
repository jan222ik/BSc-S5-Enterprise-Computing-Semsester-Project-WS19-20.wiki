## General
The [framework afterburner](http://afterburner.adam-bien.com/) is used to create the FXML Views and their corresponding Controllers/Presenters.
In this project views can be of two types:
* FXMLView - Standard Afterburner View
* ContentView - Extension for FXMLView, with additional lifecycle callbacks for its presenter.

## Content View
A content view offers callbacks on the state changes of the UI.
To receive Callbacks the ContentView must be inside of a `MenuContentfulViewWrapper` instance.
The Presenter of the ContentView specialization must implement `ContentfulViewLifeCycle` to work.

## Extends ContentView<T extends ViewModel>
To access the LC callbacks inside the view you may overwrite `ContentView`'s implementation.
> :warning: **If `super(args...)` is not called manually**: the LC method will not be invoked inside the presenter.

## Use LC Callbacks inside the Presenter
The presenter has to implement `ContentfulViewLifeCycle<? extends ViewModel>` (Example:`class Presenter implements ContentfulViewLifeCycle<ViewModelImpl>`) 

***
# Example:
Creation of a shopping cart view:
1. Create a new ViewModel Class
   1. Implement the marker interface `ViewModel`
    ```java
    public class ShoppingCartViewModel implements ViewModel {
        /*
            Your Data and Methods for UseCase.
        */
    }
    ```
2. Create a new View Class
   1. Extend your class from `ContentView<? extends ViewModel>`
   2. Suppress Sonar Lint MaximumInheritanceDepth Check with @SuppressWarnings (can't do anything about it)
    ```java
    @SuppressWarnings("squid:MaximumInheritanceDepth")
    public class ShoppingCartView extends ContentView<ShoppingCartViewModel> {
    }
    ```
3. Create a new Presenter Class
   1. Implement the interface `ContentfulViewLifeCycle<? extends ViewModel>`
   2. Add Logger to class.
   2. Optional: Implement the Interface `Initializable`
   3. If needed inject Style instance to access current style of application.
   ```java
       public class ShoppingCartPresenter implements ContentfulViewLifeCycle<ShoppingCartViewModel>, Initializable {
   
           private static final Logger logger = LogManager.getLogger(ShoppingCartPresenter.class);
   
           @FXML
           private Button performPaymentBTN;    //Declare Elements of View
   
           @Inject
           private Style style;
   
           @Override
           public void initialize(URL location, ResourceBundle resources) {
               //Only to initialize the view itself and child views.
               //!!! STYLE will always be null in this view. !!!
           }
              
           @Override
           public void onCreate(ShoppingCartViewModel viewModel, NavigationStackActions<ShoppingCartViewModel> navActions) {
               // Called after initialize(., .) do view setup in this step. E.g. Create Table Columns.
           }
       
           @Override
           public void onReturned(ShoppingCartViewModel viewModel) {
               // Called whenever the view will be displayed. Assign Data in this step.
           }
       
           @Override
           public void preDestroy(ShoppingCartViewModel viewModel) {
               // Called when View is imminent to destruction. !!! The ViewModel may life longer.
               // Use this step to save input data for later use or ask the user if sure to leave the view.
               // Destroy view owned dependencies gracefully.
           }
       
           @Override
           public void beforeMenuSwitch(ShoppingCartViewModel viewModel) {
               // Called before the menu is switched
               // Usage similar to preDestroy but your view will still be alive afterwards.
           }
      
       }
    ```
