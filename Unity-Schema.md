# Unity Schema

## V1.1a

# GameObject and MonoBehaviours

## GameObject - 100
From Unity.GameObject

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Name | String | NAMED | FIXEDSTRING | 1 | 1 | Unspecified | None |
| Layer | Int | LAYER | INT32 | 1 | 1 | Unspecified | None |
| transform | Unity.Transform | SPATIAL | UINT32 (Handle) | 1 | 1 | Unspecified | None |
| &lt;StandardMeshRenderer&gt; | N/A | GEOMETRY | UINT32 | 1 | N | Unspecified | None |
| IsVisible | Bool | INTENSITY | UINT8 | 1 | 1 | Unspecified | Unspecified |

## Transform - 101
From Unity.Transform

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| localPosition | Vector3 | POSITION | FLOAT32 | 3 | 1 | Unspecified | Local |
| localRotation  | Vector3 | ROTATION | FLOAT32 | 3 | 1 | Degrees (Euler Angles) | Local |
| localScale | Vector3 | SCALE | FLOAT32 | 3 | 1 | Unspecified | Local |
| Parent | Unity.Transform | PARENT | UINT32 (Handle) | 1 | 1 | Unspecified | None |

## StandardMeshRenderer - 102
From Unity.MeshRenderer and Unity.MeshFilter (_Combined into a single class_)

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _Unity.MeshRenderer.materials_ Materials | Unity.Material | SURFACE | UINT32 (Handle) | 1 | N | Unspecified | None |
| _Unity.MeshFilter.sharedMesh_ Mesh | Unity.Mesh | GEOMETRY | UINT32(Handle) | 1 | 1 | Unspecified | None |
| Parent | Unity.Transform | PARENT | UINT32 (Handle) | 1 | 1 | Unspecified | None |

\*Materials correspond to the submesh in the sharedMesh.

## SKINNEDMESHRENDERER - 103
Unity.SkinnedMeshRenderer and Unity.Animation (_This is an instance of an animation(s) playing, not the instance of possible animations being played_),

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _Unity.MeshRenderer.materials_ Materials | Unity.Material | SURFACE | UINT32 (Handle) | 1 | N | Unspecified | None |
| _Unity.MeshFilter.sharedMesh_ Mesh | Unity.Mesh | GEOMETRY | UINT32(Handle) | 1 | 1 | Unspecified | None |
| Bones | Unity.Transform[]/Unity.GameObject[] Represented as Bone | BONE | UINT32 [1] | 1 | N | Unspecified | None |
| Parent | Unity.Transform | PARENT | UINT32 (Handle) | 1 | 1 | Unspecified | None |
| Bone Transform [2]  | Unity.Transform | BONE\_BEGIN | UINT32 | 1 | 1 | Unspecified | None |

\* Materials correspond to the submesh in the sharedMesh.

[1] Handle to Bone, 1:1 relationship to BindPoses in Mesh

[2] This is the transform that the bones should be placed in. This isn&#39;t the root bone, but the container transforms for all the bones. Sometimes this can be the same as the SkinnedMeshRenderer, sometimes it can be in a nested hierarchy.

## BONE - 104
Simplification of Unity.GameObject and Unity.Transform

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _Unity.Transform.parent_ Parent | Unity.Transform | PARENT | UINT32 (Handle) Parent Bone, or 0 if none. | 1 | 1 | Unspecified | None |
| _Unity.Transform.localPosition_ LocalPosition | Unity.Vector3 | POSITION | FLOAT32 | 3 | 1 | Unspecified | Local |
| _Unity.transform.localRotation_ LocalRotation | Unity.Vector3 | ROTATION | FLOAT32 | 3 | 1 | Degrees | Local |
| _Unity.Transform.localScale_ LocalScale | Unity.Vector3 | SCALE | FLOAT32 | 3 | 1 | Unspecified | Local |

[1] Bone is not a MonoBehaviour, so does not need a GameObject counterpart. It is tracked and accounted for by SkinnedMeshRenderer&#39;s Bones Component.

[2] Bones cannot be shared between SkinnedMeshRenderer

# Assets
## Mesh - 201
From Unity.Mesh

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| name | String | NAMED | FIXEDSTRING | 1 | 1 | Unspecified | None |
| Vertices | Vector3[] | VERTEX | FLOAT32 | 3 | 3…65536 | Unspecified | Local |
| Normals | Vector3[] | NORMAL | FLOAT32 | 3 | 3..65536 | Unspecified | None |
| Tangents | Vector3[] | TANGENT | FLOAT32 | 4 | 3..65536 | Unspecified | None |
| Colors | Color[] | COLOR | FLOAT32 | 4 | 3..65536 | Unspecified | None |
| Uv | Vector2[] | UV\_0 | FLOAT32 | 2 | 3..65536 | Unspecified | None |
| uv2 | Vector2[] | UV\_1 | FLOAT32 | 2 | 3..65536 | Unspecified | None |
| uv3 | Vector2[] | UV\_2 | FLOAT32 | 2 | 3..65536 | Unspecified | None |
| uv4 | Vector2[] | UV\_3 | FLOAT32 | 2 | 3..65536 | Unspecified | None |
| boneWeights | BoneWeight[] | BONE\_WEIGHT | FLOAT | 4 | 3..65536 | Unspecified | None |
| … | … | BONE\_INDEX | UINT8 | 4 | 3..65536 | Unspecified | None |
| BindPoses | Unity.Matrix4x4[] | POSE | FLOAT32 | 16 | N(Per Bone, Not per Vertex) | Unspecified | Unspecified |
| Bounds | Bounds | SIZE | FLOAT | 3 | 2 [Min, Max] | Unspecified | Local |
| &lt;SubMesh&gt; | Int[] | GEOMETRY | UINT32 (Handle) | 1 | 1..N |   |   |

## SubMesh - 202
From Unity.Mesh

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Indexes | Int[] | INDEX | UINT32 | 1 | 3..65536 | Unspecified | None |

## MATERIAL - 203
From Unity.Material

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Name | String | NAMED | FIXEDSTRING | 1 | 1 | Unspecified | None |
| Shader | String | SURFACE | FIXEDSTRING | 1 | 1 | Unspecified | ExternalAsset |
| MainTexture | String | IMAGE | FIXEDSTRING | 1 | 1 | Unspecified | ExternalAsset |
| Ambient(Color) | Color | AMBIENT | FLOAT | 3 | 1 | Unspecified | None |
| Specular | Color | SPECULAR | FLOAT | 3 | 1 | Unspecified | None |
| Emissive | Color | EMISSIVE | FLOAT | 3 | 1 | Unspecified | None |
| Transparency | &lt;Depends on Shader&gt; | TRANSPARENCY | FLOAT[0..1] Inclusive | 1 | 1 | Unspecified | None |
| Reflection | &lt;Depends on Shader&gt; | REFLECTION | FLOAT[0..1] Inclusive | 1 | 1 | Unspecified | None |



## PHYSICS EVENT - 301

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Event(Start, Stop, Continue) | Unity Message | EVENT | UINT8 | 1 | 1 | Unspecified | None |
| Contact point | Vector3 | POSITION | FLOAT32 | 3 | 1 | Unspecified | World |
| Strength | n/a | INTENSITY | FLOAT | 1[0..1] (Inclusive) | 1 | Unspecified | None |
| Reference | GameObject | RELATIONSHIP | UINT32 | 2 [This Object, Other Object] | 1 | Unspecified | None |
| UserData | n/a | TYPE | STRING | 1 | 1 | Unspecified | None |



## VIDEO FRAME - 401

| Name | Unity Type | Kind | ST Type | Nb Elements | Array Size | Units | Reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Size | n/a | SIZE | UINT32 | 2 | 1 | Unspecified | None |
| Image | n/a | IMAGE | FLOAT32 | 3 [R, G, B] | N | Unspecified | None |
