# VoxelBox draw & turn

Draw a shape in the browser and watch it turn around its vertical axis on the
[VoxelBox](https://codeberg.org/VoxelBox/voxelbox) LED cube. One static page, no dependencies.

Open it with the address of the box:

```
https://frauzufall.github.io/voxelbox-draw/?host=wss://<host>:<port>
```

- `host`: `wss://…` or `ws://…`. An https page can only use `wss://`.
- `format` (optional): `raw` (default) sends each frame as one binary message of 24000 bytes (R, G, B per voxel).

Both can also be set under **Connection** on the page.

To host it, push the repo and enable GitHub Pages (branch `main`, root folder).
