# Common things that break Android
### `JSONArray#iterator` or for-each loops on `JSONArray` objects - Use for loops instead
#### Incorrect
```java
for (Object musicFileName : musicNode.getJSONArray("menuMusic")) {
    logger.info(musicFileName.toString());
}
```
#### Correct
```java
JSONArray musicArray = musicNode.getJSONArray("menuMusic")
for (int fileNameNo = 0; fileNameNo < musicArray.length(); fileNameNo++) {
    Object musicFileName = musicArray.get(fileNameNo);
    logger.info(musicFileName.toString()));
}
```

<hr />

### `JSONArray#toList` - Create the list manually instead
#### Incorrect
```java
List<Object> arrayList = new ArrayList<>(mazeNode.toList());
```
#### Correct
```java
List<Object> arrayList = new ArrayList<>();
for (int i = 0; i < mazeNode.length(); i++) {
    arrayList.add(mazeNode.get(i));
}
```

<hr />

### `JSONObject.getFloat` - Use `(float) JSONObject.getDouble` instead
#### Incorrect
```java
float minGrav = rootNode.getFloat("minGrav");
```
#### Correct
```java
float minGrav = (float) rootNode.getDouble("minGrav");
```

<hr />

## Using methods that are only supported in newer versions of Android than the minimum (API 24):
   - `Class#getTypeName`
   - `ThreadLocal#withInitial`
   - Any of the `java.nio` classes (`Path`, `FileSystem` etc.) - Use `File` instead
