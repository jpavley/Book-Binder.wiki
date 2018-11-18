The architecture, which is to say, the software design of Book Binder has, um, _evolved_ quite a bit as I've worked on the project. Which is to say I'm made a lot of mistakes, got too abstract, tried to solve too many problems, and had to learn some hard lessons a long the way of writing this app. Which really, is how every project goes.

If you look at the model folder you'll find two files right now: `JsonModel.swift` and `sample1.json`. Eventually sample1 will move the Book Binder Model Tests directory as it represents a dataset for testing JsonModel.

In this app's Model View Controller design pattern, JsonModel is the model for comic book data. JsonModel contains two nested classes: JsonVolume and JsonWork. A volume corresponds to a comic book series and to a section in UICollectionView. A work corresponds to a comic book issue and to an item in UICollectionView. So you see, the model can easily store and supply data to the view for presentation to the user. At the moment the entire JsonModel is meant to be stored on _disk_ and in _memory_ which places limits on how many comic books it can represent. JsonModel contains lists of volumes which in tern contain lists of works. To help the controller work with specific volumes and specific works, JsonModel implements the idea of two indexes: `selectedVolumeIndex` and `selectedWorkIndex`. JsonModel provides a number of helper methods and properties that query and perform operations on the volume/work identified as the current selection.

The core concepts of these helpers classify works as `published`, `collected`,  and `owned`

**Published works** are works that are inferred as existing based on the `firstWorkNumber` and the `currentWorkNumber`. The idea of uncollected works is useful for adding a work to a collection with a single touch. If the first issue of Fantastic Four (first series) is number 1 and the current (or last) issue number published was 416 then we can bet that there are 414 sequential issues between 1 and 416. The real work of comic book publishing is more complicated than this with skipped issues, annuals, and variant but the user can handle these cases. My goal was to give the user a good head start in figuring out what issues she has not yet collected without employing a database of published issues.

**Collected works** are works that are published and that the user is tracking. A user may or may not own a collected work.

**Owned works** are works that are published, that the user is tracking, and that the user owns.

