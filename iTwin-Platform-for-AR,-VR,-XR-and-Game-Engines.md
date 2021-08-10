## Intro
This wiki is intended to answer common questions about AR/VR and game engine interoperability for the iTwin Platform.

### Target Audience
  * iTwin customers interested in AR/VR (XR, MR, etc.)
  * iTwin Platform developers planning to use Unity, Unreal and other game engines
  * Anyone with a "meshes, materials and metadata" workflow

## AR, VR and Game Engine Options with iTwin Platform

### Shrinkwrapped Products
If you are interested in an off-the-shelf solution that does not require custom development, there are several options.

#### [LumenRT](https://www.bentley.com/en/products/product-line/modeling-and-visualization-software/lumenrt)
LumenRT has robust support for iTwins. It works with desktop VR hardware (Oculus Rift, HTC Vive and SteamVR compatible headsets).

#### [vGIS](https://www.vgis.io/)
vGIS supports iModels from iTwins. It is designed for mobile AR and Microsoft HoloLens.

#### [iTwinXR](https://www.microsoft.com/en-us/p/itwinxr/9pj6x5ngjtx1)
iTwinXR supports reality data from iTwins. It is designed for Microsoft HoloLens.

#### [NVIDIA Omniverse](https://developer.nvidia.com/nvidia-omniverse-platform)
[Bentley is also developing applications with NVIDIA Omniverse](https://www.bentley.com/en/about-us/news/2021/april/12/bentley-systems-brings-infrastructure-digital-twins-to-nvidia-omniverse)
but we do not yet have any concrete products announced.

### File Exports

#### GLTF
The [iTwin.js monorepo](https://github.com/imodeljs/imodeljs) contains an open source [GLTF 2.0 exporter](https://github.com/imodeljs/imodeljs/tree/master/test-apps/export-gltf)
actively used for iTwin.js development. You can either use it as-is for exporting iModels to GLTF or adopt it into your own application.

We also plan to provide GLTF export as a REST service on [developer.bentley.com](https://developer.bentley.com/) in the future.

#### IFC
The [Export IFC service](https://developer.bentley.com/api-groups/synchronization/overview/) can be used to create IFC files from iModels.

You can also use iModelHub to export IFC files from your web browser. Select "Export to IFC" on the Named Versions page for your iModel on iModelHub.

#### OBJ
The iTwin.js monorepo also contained an open source [OBJ exporter](https://github.com/imodeljs/imodeljs/tree/release/2.17.2/test-apps/export-obj)
but it was removed in favor of GLTF for internal testing. Still, the old source should work and may be helpful in your application.

### Game Engine Integrations 

#### Unity
We have an open source [example on GitHub](https://github.com/imodeljs/imodel-unity-example) that streams iModel data into a Unity
application at runtime. Please see its README for more information.

We also recorded a [webinar on YouTube](https://www.youtube.com/watch?v=Zb5GecN-2Lg) that walks through the example.

Hatch and Infosys spoke at the [2020 iTwin Developer Conference](https://www.youtube.com/watch?v=r3X1u0xAeE8) about developing their
AssetXR application starting from this example.

#### Unreal Engine
We have a [Datasmith](https://www.unrealengine.com/en-US/datasmith) exporter for iTwin iModels that is currently in private preview.
If you're interested, please reach out to matt.gooding@bentley.com for access and more information.

Our Datasmith integration was funded by an [Epic MegaGrant](https://www.unrealengine.com/en-US/megagrants) and developed with Epic's
close collaboration. We plan to continue to work with them to develop examples and support our shared users.

### Building Your Own Integration With iTwin.js 
It may make the most sense to develop your own integration with iTwin.js, especially if you have an existing mesh pipeline for data
from other AEC applications.

All of the integrations, exports and examples described above were developed with our open source iTwin.js library. There are no
private APIs needed to extract meshes and other information from your iTwin. If you've done any graphics or geometry programming
in the past, you should find this API straightforward.

[ExportGraphics](https://www.itwinjs.org/reference/imodeljs-backend/imodels/imodeldb/exportgraphics/) is the primary building block.
Please refer to its documentation for more details.

If you're looking to build your own iTwin exporter, the [iTwin.js GLTF exporter](#gltf) is a good example.

If you're looking to build a streaming application based on a live connection to an iModel, refer to [imodel-unity-example](#unity).

Please post any questions or feedback to the [iModel.js GitHub Discussions](https://github.com/imodeljs/imodeljs/discussions) page.
We look forward to hearing from you!
