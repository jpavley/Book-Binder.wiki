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

## Model

- `JsonModel` implements `Codable` and provides initializers as well.
- `JsonVolume` and `JsonWork`, both codable, are nested inside `JsonModel` such that their types are `JsonModel.JsonVolume` and `JsonModel.JsonVolume.JsonWork`
- `JsonModel` stories `JsonVolume`s in arrays and `JsonVolume` stories `JsonWork`s in arrays. To get the a work of the a volume you just need to know the index of each.
- In an extension to `JsonModel` I provide several helper computed vars and methods. They are well documented in the code. My favorite is `selectedVolumeSelectedCollectedWork` which returns the current work for the current volume, if that work is collected (being tracked by the user). It probably needs to be an optional!

## View

I'm using `UICollectionView` as my presentation manager for summary view and I subclass `UICollectionViewCell` and `UICollectionReusableView` to access custom controls and do some custom drawing in each.

- `CollectionViewCell` is used for each item in a section and displays a workID in a `UILabel` or an icon in a `UIImageView`. There is some editing and selection management code that is currently unlaced and commented out.

- `CollectionReusableView` is used for collection view section headers so that I can display the publisher, era, and series data in two labels. I also draw dotted lines between each section by overriding `draw(_ rect:)`

## Controller

I am using two main `UIViewControllers`: one for the summery view and one for the detail view. Most of the interesting work in summary view is managing the `UICollectionView`, `UserDefaults`, and decoding JSON. Most of the interesting work in the detail view is managing all the controllers and user actions. None of this work is so interesting that it needs much explanation.

I've put all the code that deals with data management into `DataHelper.swift`. It's a library of function that is useful for any app that reads and writes to `UserDefaults` by encoding and decoding JSON. The functions are nicely documented in the code.