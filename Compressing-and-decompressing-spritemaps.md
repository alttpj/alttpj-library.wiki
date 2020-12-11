## Definitions

* A **tile** is a 8x8 part of a spritemap
* A **spritemap** is a concatenated list (tech: array) of tiles.
* One to x tiles can make up a **sprite** on screen.

So actually, a spritemap is nothing else than a group of tiles to chose from to make a sprite.

## Compressing a spritemap

If you have your tiles  together in a spritemap, you can use the compressor like this:

```java
protected byte[] compressSpritemap(final byte[] decompressedSpritemapFromRom) throws IOException {
    try (final SnesCompressor snesCompressor = new SnesCompressor(new ByteArrayInputStream(decompressedSpritemapFromRom))) {
      return snesCompressor.getCompressed().toByteArray();
    }
  }
```

## Reading a spritemap from ROM

If you know the location of a spritemap and the length, you can read a decompressed byte array like so:

```java
    try (final ByteArrayInputStream romInputStream = new ByteArrayInputStream(romStream, pos, MAX_SPRITEMAP_SIZE)) {
      final SnesDecompressor snesDecompressor = new SnesDecompressor(romInputStream);

      return snesDecompressor.getDecompressed();
    }
```

Hint: The SnesDecompressor will close the input stream upon `.close()` (try-with-resources in this case).
