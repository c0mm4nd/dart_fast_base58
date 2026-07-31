## 0.2.2

- Fix an O(n^2) leading-zero scan in `FastBase58DecodingAlphabet` (use
  `codeUnitAt` instead of rebuilding the rune list each iteration).
- Allow Dart 3.

## 0.2.1

- fix bug: [Incorrect Decoding when running Dart in Browser Environment](https://github.com/C0MM4ND/dart_fast_base58/issues/2)
- provide web example

## 0.2.0

- Null safety

## 0.1.9

- fix bug: The method '_bitAndFromSmi' was called on null
- get rig of Uint8List, use List<int>
- boost and simplify decoding and encoding
- better handling of custom alphabets

## 0.1.8

- Add more test vec, and use uft8 in example.

## 0.1.7

- Fix wrong package name in README

## 0.1.6

- Update readme, removing template words from stagehand.

## 0.1.5

- WTF? TOO LONG??? ok, shorten it.

## 0.1.5

- WTF? TOO LONG??? ok, shorten it.

## 0.1.4

- WTF? TOO LONG??? ok, shorten it.

## 0.1.3

- Update pubspec.yaml

## 0.1.2

- Enrich doc

## 0.1.1

- Format project

## 0.1.0

- Initial version, created by Stagehand
- Migrate the main functions from github.com/mr-tron/base58
