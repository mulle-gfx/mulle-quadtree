### 1.1.2




* document FetchContent-based integration, pulling in stdthreads, pthread, mulle-core and mulle-geometry
* show `mulle-sde add github:mulle-gfx/mulle-quadtree` as the managed alternative
* update manual install instructions to use ``MULLE_SDK_PATH`/`PREFIX_DIR`` and the latest tar/zip archives



* Explain that mulle-quadtree is a component of the mulle-gfx library and is usually not installed individually
* Add mulle-sde and clib instructions for adding the sources as an individual component
* Remove the cmake FetchContent subproject section
* Update the cmake install example to use a simplified prefix configuration

### 1.1.1




* document FetchContent-based integration, pulling in stdthreads, pthread, mulle-core and mulle-geometry
* show `mulle-sde add github:mulle-gfx/mulle-quadtree` as the managed alternative
* update manual install instructions to use ``MULLE_SDK_PATH`/`PREFIX_DIR`` and the latest tar/zip archives



* Explain that mulle-quadtree is a component of the mulle-gfx library and is usually not installed individually
* Add mulle-sde and clib instructions for adding the sources as an individual component
* Remove the cmake FetchContent subproject section
* Update the cmake install example to use a simplified prefix configuration

## 1.1.0



feature: add lifecycle API and payload removal, guarantee z-order

* new `mulle_quadtree_remove_by_payload()` removes all fragments of a payload without needing the original rect
* new `mulle_quadtree_alloc/init/done/free` lifecycle functions for finer control over tree lifetime
* find/walk operations now guarantee z-order: most recently inserted objects are reported first, so the first callback is the frontmost object at a point
* inserted rects are standardized and empty rects are rejected on insert
* node splits are suppressed when all entries would land in every quadrant, avoiding a 4x memory blowup for large overlapping rects
