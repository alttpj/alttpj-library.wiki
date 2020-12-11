## Definitions

* A **tile** is a 8x8 part of a spritemap
* A **spritemap** is a concatenated list (tech: array) of tiles.
* One to x tiles can make up a **sprite** on screen.

## Creating a TiledSprite

A class `Tiledsprite` holds multiple Tiles you would want to replace in an existing spriteman (`byte[] decompressedSpritemap`).
To create one, you can implement the Interface on the fly:

```java
final TiledSprite tiledSprite = new TiledSprite() {
      @Override
      public Tile[] getTiles() {
        return tiles;
      }

      @Override
      public Palette getPalette() {
        return selectedPalette;
      }
    };
```

The tile interface is just a `byte[]` wrapper for uncompressed, but packed tiles. At this point you must know whether you are dealing with 2bpp, 3bpp or 4bpp tiles.
Let’s say it is the most common 3bpp tile format. To wrap your readily-packed tiles into a Tile class, you can just do this:

```java
  final Tile[] tiles = Arrays.stream(tileBytes)
        .map(tileByte -> (Tile) () -> tileByte)
        .toArray(Tile[]::new);
```

To pack the unpacked tiles, you can just do this:

```java
  byte[][] packedTiles = new SnesTilePacker().pack3bppTilesIntoTiles(unpackedTiles);
```

Beware: the unpacked tiles are a byte array of n 8x8 tiles.

## Swapping

Now that you have a `TiledSprite`, you can use it to swap the existing tiles in your spritemap

Imagine, your TiledSprite has 4 tiles which are to set at tile# 44, 45,60, 61 (happens to be the triforce tiles). As they are 24 bytes in length for 3bpp tiles, the byte positions are `{1056, 1080, 1440, 1464}`.

```java
    final Tile[] tiles = tiledSprite.getTiles();
    final int[] tileOffsets = {1056, 1080, 1440, 1464};

    for (int tileIndex = 0; tileIndex < tiles.length; tileIndex++) {
      final byte[] tileToWrite = tiles[tileIndex].getBytes();
      final int tileOffset = tileOffsets[tileIndex];
      System.arraycopy(tileToWrite, 0, decompressedSpritemapFromRom, tileOffset, tileToWrite.length);
    }
```

Now the variable `decompressedSpritemapFromRom` contains 4 new tiles which make up the trifoce sprite (in this example).
