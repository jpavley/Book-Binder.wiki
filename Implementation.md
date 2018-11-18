Book Binder is a unremarkable iOS that uses Apple provided services and APIs for all its tooling implementation needs. This means Book Binder is 110% dependent upon iOS 11, Xcode 10, and Swift 4. When those things change Book Binder has to change.

# Tooling

The features of Xcode 10 are used to create, edit, build, and test Book Binder's code and resources. As this is all standard stuff I won't spend any time here except to say which specific Xcode features Book Binder uses and which features is does not use.

## Xcode 10 Features Used

- Storyboards. If I can do it with a control dragging in storyboard, then that's what I do. This include view construction, constraint based layout, view configuration, segues, and dynamic type.
- Unit Tests: I tried to achieve 100% test coverage of the model. Even if Xcode's code coverage report doesn't seem to be able to represent that. I'm not unit testing the view or the controller. The model unit tests are a great place to see how I use various iOS SDKs and APIs.

## Xcode 10 Features Unused

- UI Tests
- Performance Tests

# Coding