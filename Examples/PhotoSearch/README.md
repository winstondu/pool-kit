# PhotoSearch

A one-screen iOS app built on PoolKit's public API, searching the person's own photo library on the device. It shows:

- asking for Photos access, full or limited
- the model download and indexing progress
- a search field and a grid of matches, each with the reasons it matched
- people, once the app gives PoolKit a face model
- a watch for receipts, checked after every pass

The project takes PoolKit from this repository (`../..`) as a local package, as an app that adds PoolKit takes it by URL.

## Run it

1. Open `PhotoSearch.xcodeproj` in Xcode.
2. For a device, pick your team under Signing & Capabilities and change the bundle id, `com.example.PhotoSearch`, to one of yours. The project has no team. The Simulator needs neither change.
3. Run on iOS 18 or later. The first launch downloads the search model, then indexes the library.

The first build asks you to trust three Swift macros from a dependency, SQLiteData: `PerceptionMacros`, `StructuredQueriesMacros` and `StructuredQueriesSQLiteMacros`. Choose "Trust & Enable" for each.

No publishable key is needed: PoolKit never runs the License Check in Debug builds, the Simulator or unit tests.

## Fill the Simulator with photos

The Simulator's library holds Apple's six sample photos, enough to see a search work but not to judge one. This repository ships no photo set: the 50,409 photos in PoolKit's README are one person's iPhone library. Download a public set instead and copy it into the booted Simulator's library with `xcrun simctl addmedia`. Keep the downloads out of this repository.

| Set | Photos | Good for | Terms |
| --- | --- | --- | --- |
| [COCO 2017 validation](https://cocodataset.org/#download) | 5,000 | Everyday scenes with labelled objects (80 kinds): search "giraffe", "pizza" or "surfboard" and count the misses | Annotations CC BY 4.0; each image keeps its Flickr licence |
| [Unsplash Lite](https://unsplash.com/data) | 25,000 | A library the size of a real one, with a description of each photo to search by | [Unsplash's terms](https://github.com/unsplash/datasets/blob/master/TERMS.md): never redistribute the images |

COCO, 778 MB, from any folder outside the repository:

```sh
curl -LO https://s3.amazonaws.com/images.cocodataset.org/zips/val2017.zip
unzip -q val2017.zip
find val2017 -name '*.jpg' | head -500 | xargs xcrun simctl addmedia booted
```

Drop `head -500` for all 5,000. Which objects each photo holds is in `instances_val2017.json`, in [`annotations_trainval2017.zip`](https://s3.amazonaws.com/images.cocodataset.org/annotations/annotations_trainval2017.zip).

Unsplash Lite, about 700 MB of tables with links to the photos; this fetches the first 2,000 at 1,024 px:

```sh
curl -L -o unsplash-lite.zip https://unsplash.com/data/lite/latest
unzip -q unsplash-lite.zip photos.tsv000
mkdir unsplash
tail -n +2 photos.tsv000 | cut -f1,3 | head -2000 |
  xargs -P 8 -n 2 sh -c 'curl -sSfL -o "unsplash/$0.jpg" "$1?w=1024&fm=jpg&q=80"'
find unsplash -name '*.jpg' | xargs xcrun simctl addmedia booted
```

Each photo's description is in `photos.tsv000`, in the `photo_description` and `ai_description` columns.

- `addmedia` adds about 25 photos a second. The app indexes them on its next launch or when it comes back to the foreground.
- These files carry no capture date or location, so they test what a search's words find, not its dates or places.
- The Simulator has no Neural Engine: it shows whether search finds the right photos, not how fast a phone indexes them. Time indexing on a device.
- To start again from Apple's six, choose Device > Erase All Content and Settings.

## Faces

PoolKit ships no face model, so `FaceModel.setup(in:)` returns nil and the screen shows no people. Return a `FaceSetup` there to read faces: `.openModel("sface", in: directory)` for an open model already installed in `directory`, or the setup a face model's adapter package gives.

## Build it without Xcode's prompts

CI builds the sample on every pull request with this command, from this folder:

```sh
xcodebuild -project PhotoSearch.xcodeproj -scheme PhotoSearch -destination generic/platform=iOS \
  -skipMacroValidation CODE_SIGNING_ALLOWED=NO build
```

`-skipMacroValidation` stands in for the "Trust & Enable" prompts, which nobody can answer on a build machine. `CODE_SIGNING_ALLOWED=NO` builds without a team.
