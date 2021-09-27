# Hephaestus-Engine (c99e61c)
Loading a Blockbench model from a 'model.bbmodel' file
```java
ModelReader reader = new BBModelReader();
Model model;

try (Reader fileReader = new FileReader("model.bbmodel")) {
  model = reader.read(fileReader);
}
```
Creating resource pack:
```java
Collection<Model> models = ...;
ResourcePackWriter modelWriter = new ModelResourcePackWriter(
    models.stream().map(Model::getAsset).collect(Collectors.toList()),
    "namespace" // commonly, your server name
);

// if you want to write resource pack info...
modelWriter = ResourcePackWriter.compose(
    ResourcePackInfo.builder()
        .setFormat(7) // 7 for 1.17
        .setDescription("resource pack description")
        .setIcon(Streamable.ofBytes(iconBytes)) // check the Streamable API
        .build()
        .toWriter(),
    modelWriter
);

// writing resource pack to a zip file
try (TreeOutputStream output = TreeOutputStream.forZip(
    new ZipOutputStream(new FileOutputStream("resource-pack.zip"))
)) {
  modelWriter.write(output);
}

// writing resource pack inside a folder
try (TreeOutputStream output = TreeOutputStream.forFolder(new File("folder"))) {
  modelWriter.write(output);
}
```

Creating views (Bukkit):
```java
ModelViewAnimator animator = new DefaultModelViewAnimator(plugin);
ModelViewRenderer renderer = new AdaptionModule_v1_17_R1().createRenderer(animator);

BukkitModelView view = renderer.render(model, location);

// then add players to the view
view.addViewer(player);

// or remove
view.removeViewer(player);

// play animations for current viewers
view.playAnimation("walk");

// colorize the model (rgb support)
view.colorize(Color.fromRGB(0xFFFFFF));
```