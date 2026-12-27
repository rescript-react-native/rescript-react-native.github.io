---
id: drawerlayoutandroid
title: DrawerLayoutAndroid
officialDoc: https://reactnative.dev/docs/drawerlayoutandroid
---

> **Deprecated.** Use
> [`react-native-drawer-layout`](https://reactnavigation.org/docs/drawer-layout/)
> instead.

Android-only drawer layout.

```rescript
<DrawerLayoutAndroid
  drawerWidth=300.
  drawerPosition=#left
  renderNavigationView={() =>
    <View>
      <Text> {"Menu"->React.string} </Text>
    </View>}
  onDrawerClose={() => Console.log("closed")}>
  <Text> {"Content"->React.string} </Text>
</DrawerLayoutAndroid>
```
