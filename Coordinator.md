## Coordinator

Usage: AppCoordinator Protocol 

    protocol AppCoordinator {
        associatedtype T: UIViewCoordinator
        var view: T? { get set }
        var navigation: UINavigationController! { get set }
        init(nav: UINavigationController)
        func start(_ transition: TransitionType) -> T?
        func instantiateView() -> T?
    }
* Has a associated type to conform that his main view is kind of `UIViewCoordinator`
* A default navigation is passed on initialization
* a `start` function, has responsibility to build or push the main view. 
* a `instantiateView` that should be private in most cases. 

* Important is the extension protocol for `start` function, that `TransitionType` to define wich type is most aproprieated. The case `none` just bind the view to the navigation.

* like the most iOS design pattern, a navigation is the base for view transitions. 
