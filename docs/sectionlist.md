---
id: sectionlist
title: SectionList
officialDoc: https://reactnative.dev/docs/sectionlist
---

```rescript
type item = {id: string, title: string}
type sectionData = {title: string}

let sections: array<VirtualizedSectionList.section<item, sectionData>> = [
  {sectionData: {title: "A"}, data: [{id: "1", title: "Apple"}]},
  {sectionData: {title: "B"}, data: [{id: "2", title: "Banana"}]},
]

<SectionList
  sections
  keyExtractor={(item, _index) => item.id}
  renderItem={({item}) => <Text> {item.title->React.string} </Text>}
  renderSectionHeader={({section}) =>
    switch section.sectionData {
    | Some({title}) => <Text> {title->React.string} </Text>
    | None => React.null
    }}
/>
```

The custom data of a section goes in its `sectionData` field.
