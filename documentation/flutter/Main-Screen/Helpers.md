# Adapt app bar (Issue #139)
![Bildschirmfoto_von_2022-06-06_14-03-25](uploads/646832cfadfd0cdad9c1df8916e7a7db/Bildschirmfoto_von_2022-06-06_14-03-25.png)   
According to our UI draft the app bar was removed from all scaffold screens and replaced by a menu button in the top left. Therefore, the *appBar* parameter in the Scaffolds was replaced by a *drawer* and *key* parameter. The *drawer* parameter is given our NavDrawer() menu and for the key a *GlobalKey* is added. With this configuration, by pressing the menu button, the given drawer is opened.

# Adapt Side Menu (Issue #160)
