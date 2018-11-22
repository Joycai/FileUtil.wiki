# Zip写入

```java
byte[] zipBytes = ZipUtil.getNewZip("test.zip")
                     .addZipFile("file1",fileBytes1)
                     .addZipFile("file2",fileBytes2)
                     .getZip();
```

方法原型`addZipFile(String filename, byte[] bytes)`

