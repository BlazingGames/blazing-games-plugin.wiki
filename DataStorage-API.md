# DataStorage API

Have you ever wanted to store data on the server persistently, but don't want to write a `.json` file/folder wrapper for the fifteen millionth time? DataStorage lets you store data for your class inside a directory using almost anything for data, along with supporting file compression by default.

To make a DataStorage object, you'll need to choose a storage provider, naming provider, and a compression provider.

## Storage providers

This defines what data is stored and retrieved. The following `StorageProvider`s are available in the plugin:

* `GsonStorageProvider<T>`: stores any java object that can be serialized/deserialized using the `Gson` API. If you want to register a type adapter for your class, the `Gson` object used is defined in `BlazingGames.java`
* `BinaryStorageProvider`: stores any `byte[]`
* `RawTextStorageProvider`: stores any `String`
* `PropertiesStorageProvider`: stores a `.properties` file, with any content

## Naming providers

This defines how files are named. It's important for storing these based on what you will be searching the data by. For example, if you're storing player configurations, you may want to use a `UUIDNameProvider` for faster lookups using player UUIDs.

* `ULIDNameProvider`: names files using ULIDs, which are small strings containing a timestamp and randomness, and are guaranteed to always be unique. recommended for most cases
* `UUIDNameProvider`: names files using UUIDs. recommended for player specific data
* `ArbitraryNameProvider`: names files using any custom string. does not support name generation by default, recommended for things like locations

## Compression providers

This defines if files should be compressed. Right now, the only supported options are:

* `GZipCompressionProvider`: compress files using GZip
* `AntiCompressionProvider`: do not compress files

## Constructor

```java
public final DataStorage<..., ...> dataStorage = DataStorage.forClass(
    class, table, storageProvider, nameProvider, compressionProvider
);
```

* Class: the class using the DataStorage API.
* Table: string to append to the folder name after a `+`, if you want to store different data per class. set to null if you don't plan on doing so
* Storage/name/compression providers: see above

Full example (from the code):
```java
public static final DataStorage<ComputerMetadata, String> metadataStorage = DataStorage.forClass(
    ComputerRegistry.class, "metadata",
    new GsonStorageProvider<ComputerMetadata>(ComputerMetadata.class),
    new ULIDNameProvider(), new GZipCompressionProvider()
);
```

In all the examples below, `dataStorage` is your DataStorage object, `T` is the type of data you're storing, and `I` is the type of identifier you're using. Since the API uses type parameters, no casting to the correct class is needed.

## Storing data

* Generate a random name, and store data there: `I id = dataStorage.storeNext(data);
* Same as above, but if the data's constructor needs the identifier: `I id = dataStorage.storeNext(id -> new DataClass(id));`
* Store data for a specific identifier: `dataStorage.storeData(id, data);`

## Retrieving data

* Get data from an identifier: `T data = dataStorage.getData(id);`

If you need to query using a predicate, see the "Querying data" section near the bottom.

## Deleting data

* Delete data using an identifier: `dataStorage.deleteData(id);`

## Checking if data exists

* Check if a file for data exists: `dataStorage.hasData(id);`

This is useful when the data stored may be null. If so, this method checks if the file for the data actually exists.

## Iterating over data

You should be using `getData` to get data with a known identifier, but if you don't know the identifier, you can use `query` or `forEach` instead. This is not recommended, as it's more computationally expensive because it iterates through, decompresses, and parses each file on disk. If you want to use it anyway, pick a method from below that is needed for your use case:

* Query for identifiers using a data predicate: `List<I> ids = dataStorage.query(t -> { ... });`
* Query for data using a data predicate: `List<T> data = dataStorage.queryForData(t -> { ... });`
* Query for identifiers using an identifier predicate: `List<I> ids = dataStorage.queryIdentifiers(i -> { ... });`
* Query for data using an identifier predicate: `List<T> data = dataStorage.queryIdentifiers(i -> { ... });`
* Loop over all existing data: `dataStorage.forEach(t -> { ... });`
* Loop over all existing identifiers: `dataStorage.forEachIdentifier(i -> { ... });`
* Loop over all existing data with their identifiers: `dataStorage.forEachBoth((t, i) -> { ... });`

Note: `forEach` and variations currently only exist on the `more-computing-stuff` branch.