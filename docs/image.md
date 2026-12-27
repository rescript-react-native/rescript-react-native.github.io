---
id: image
title: Image
officialDoc: https://reactnative.dev/docs/image
---

## `Image.Source`

```rescript
type imageURISource = {
  uri: string,
  bundle?: string,
  method?: string,
  headers?: dict<string>,
  body?: string,
  cache?: cache,
  scale?: float,
  width?: float,
  height?: float,
}

module Source: {
  @unboxed
  type t =
    | Require(Packager.required)
    | URISource(imageURISource)
    | URISources(array<imageURISource>)
}
```

```rescript
<Image
  source={Image.Source.Require(Packager.require("./logo.png"))}
  style={Style.s({width: 100.->Style.dp, height: 100.->Style.dp})}
/>

<Image
  source={Image.Source.URISource({uri: "https://example.com/a.png"})}
  alt="example"
/>
```

For a remote image, you can also use `src`:

```rescript
<Image src="https://example.com/a.png" alt="example" />
```

## Static methods

```rescript
Image.getSize(~uri="https://example.com/a.png") // promise<Layout.size>

let uri = "https://example.com/a.png"

Image.getSizeWithHeaders(~uri, ~header=dict{"Authorization": "…"})

Image.prefetch(~uri)->ignore

Image.queryCache(~uris=[uri]) // promise<dict<Image.cacheStatus>>

Image.resolveAssetSource(Image.Source.Require(asset))
// => {width, height, uri}
```
