# mulle-quadtree

#### 🌴 mulle-quadtree for tracking rectangles

This library is used to enable "mouse over" functionality aka
"tracking rectangles". You feed it a set of rectangles. After that you can
do a hit test to find the top most rectangle, that's at the given location.

MulleQuadtree is very loosely based on the MIT Licensed:
Kvad - a C99 quadtree implementation
[//github.com/appscape/kvad](//github.com/appscape/kvad), so this is licensed
MIT as well.





| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-gfx/mulle-quadtree.svg) [![Build Status](https://github.com/mulle-gfx/mulle-quadtree/workflows/CI/badge.svg)](//github.com/mulle-gfx/mulle-quadtree/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-quadtree](https://deepwiki.com/mulle-gfx/mulle-quadtree)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)

## Usage

Feed rectangles with payloads into the tree, then hit test a point. This is
how "mouse over" (tracking rectangles) is implemented:

``` c
#include <mulle-quadtree/mulle-quadtree.h>

static void  hit( CGRect rect, void *payload, void *context)
{
   (void) rect;
   (void) context;
   printf( "mouse over: %s\n", (char *) payload);
}

int  main( void)
{
   struct mulle_quadtree  *tree =
      mulle_quadtree_create( CGRectMake( 0, 0, 800, 600), 3, 100, NULL);

   mulle_quadtree_insert( tree, CGRectMake(  10,  10, 200, 100), "left window");
   mulle_quadtree_insert( tree, CGRectMake( 500, 300, 200, 200), "right window");

   mulle_quadtree_find_point( tree, CGPointMake( 150, 50), hit, NULL);

   mulle_quadtree_destroy( tree);
   return( 0);
}
```


### You are here

![Overview](overview.dot.svg)





## Add





### Add mulle-quadtree as a cmake subproject

In your code include its header:

``` c
#include <mulle-quadtree/mulle-quadtree.h>
```

Add mulle-quadtree and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( STDTHREADS_TAG "master" CACHE STRING "branch or tag to fetch stdthreads from")

FetchContent_Declare( STDTHREADS
   GIT_REPOSITORY 
   GIT_TAG        "${STDTHREADS_TAG}")
FetchContent_MakeAvailable( STDTHREADS)

set( PTHREAD_TAG "master" CACHE STRING "branch or tag to fetch pthread from")

FetchContent_Declare( PTHREAD
   GIT_REPOSITORY 
   GIT_TAG        "${PTHREAD_TAG}")
FetchContent_MakeAvailable( PTHREAD)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

set( MULLE__GEOMETRY_TAG "master" CACHE STRING "branch or tag to fetch mulle-geometry from")

FetchContent_Declare( MULLE__GEOMETRY
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-geometry.git
   GIT_TAG        "${MULLE__GEOMETRY_TAG}")
FetchContent_MakeAvailable( MULLE__GEOMETRY)

set( MULLE__QUADTREE_TAG "master" CACHE STRING "branch or tag to fetch mulle-quadtree from")

FetchContent_Declare( MULLE__QUADTREE
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-quadtree.git
   GIT_TAG        "${MULLE__QUADTREE_TAG}")
FetchContent_MakeAvailable( MULLE__QUADTREE)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-quadtree)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:mulle-gfx/mulle-quadtree
```

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install mulle-quadtree and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-gfx/mulle-quadtree/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-geometry](https://github.com/mulle-gfx/mulle-geometry)             | 🔭 Basic geometric types

Download the latest [tar](https://github.com/mulle-gfx/mulle-quadtree/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-gfx/mulle-quadtree/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-quadtree** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



