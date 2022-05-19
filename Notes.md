# Notes for further learning

## Declarative Language Patterns

## State Object's

## Lists
[List docs](https://developer.apple.com/documentation/swiftui/list)

## Data Bindings
Read up on this aspect https://developer.apple.com/tutorials/app-dev-training/passing-data-with-bindings

## Observable Classes
Tutorial emphasized observable classes 

https://developer.apple.com/tutorials/app-dev-training/making-classes-observable 

## Data management
https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app

## Responding To Events
https://developer.apple.com/tutorials/app-dev-training/responding-to-events

## Scene Architecture
https://developer.apple.com/tutorials/app-dev-training/responding-to-events

## Scene Phases and Transitions
During app execution, a scene can transition between three phases:

* active — A scene is in the foreground, and the user can interact with it.
* inactive — The scene is visible, but the system disabled interaction with the scene. For example, in multitasking mode, you can see your app’s panel alongside others, but it isn’t the active panel.
* background — The app is running, but the scene isn’t visible in the UI. A scene enters this phase prior to app termination.

## Events and State
SwiftUI includes three modifiers that respond to view life cycle events:

* onAppear(perform:) triggers actions any time the view appears on screen, even if it’s not the first time.
* onDisappear(perform:) triggers actions when a view disappears from screen.
* task(priority:_:) triggers actions that execute asynchronously when the view appears on screen.

Using these modifiers, you perform actions that change the state of your app when a view appears or disappears. Just as in a user-initiated event, SwiftUI manages the view hierarchy for you and responds to the state changes by updating the UI to reflect the updated state.

https://developer.apple.com/videos/play/wwdc2021/10022/

