## General

1. Change coord sys if needed
1. COLLADA convert multi-index primitives to single-index
1. Compute Bounding Box if needed
1. Triangulate polylists and polygons if needed
1. Generate normals if needed

## Change coord sys
Changing coordinate system must be optional but currently it is mandatory, default coord sys defined as **Y_UP** (LH) so mesh will convert to Y_UP as default. 

TODO: make converting coord-sys optional, add option e.g. AK_OPT_COORD_DOC, this will use document coord sys.
## Convert multi-index primitives to single-index

This really seems complex. There are lot of things to consider:
* Positions must have unique attribs e.g. a position cannot have different normals, tex coords... This is a little tricky:  
   * for instance if position used two diffrent normals and used 1st normal many times and used 2nd normal many times then the position must be duplicated only 2 times
     * also maybe we don't need to duplicate them for normals except texture coords or othr inputs. Same positions may used same normals but different tex coords...
   * Also mesh can have multpile primitives so to find how many times the position need to be duplicated we need to check it in all primitives in mesh.
   * Another damn thing is that; to duplicate positions we must consider these cases:
      * Input sources use URL so <source> may be out of mesh element even geometry element
        * even <source> may be in external documents, external computers :)
      * Maybe another meshes, elements in current geometry, document used same sources
        * even external meshes may used same sources
      * We need to create new sources in mesh to make duplications
        * if no meshes usd same sources we can remove old sources
          * else we need to create new ID for sources and assign them to <input> s
        * since etechnique common uses URL to find arrays we need to do same for <arrray> elements
        * We need to check accessor params, after duplicated sources, arrays, we may want to remove unused accessor params or add extra unbound params
       * Maybe multiple sources, arrays exist in same mesh for same semantic e.g. primitives may used different normal sources.
          * we may want to join them into one source

## Compute Bounding Box if needed
This is easy nothing to say.

## Triangulate polylists and polygons if needed
vcount may greater than 4, it doesn't mean that vcount should contain triangle or quad, it can contain 5, 6, 7... 
TODO: after triangulating e don't need vcount array anomore, free it, save space.

## Generate normals if needed
Working on it

***

Remember that mesh indices are optional! We need to do for non-index case whatever we did for indices.

## NOTES: 
- Maybe we can drop some operations by assumptions
- Maybe users should decide some steps by **hints**, **options**