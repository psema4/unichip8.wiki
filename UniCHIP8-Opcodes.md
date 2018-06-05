| opcode | mnemonic | description |
|--------|----------|-------------|
| 0E1N | moveX | targetGameObject.transform.position.x = V[N] |
| 0E2N | moveY | targetGameObject.transform.position.y = V[N] |
| 0E3N | moveZ | targetGameObject.transform.position.z = V[N] |
| 0E4N | rotateX | targetGameObject.transform.localRotation.x = V[N] |
| 0E5N | rotateY | targetGameObject.transform.localRotation.y = V[N] |
| 0E6N | rotateZ | targetGameObject.transform.localRotation.z = V[N] |
| 0E7N | scaleX | targetGameObject.transform.localScale.x = V[N] |
| 0E8N | scaleY | targetGameObject.transform.localScale.y = V[N] |
| 0E9N | scaleZ | targetGameObject.transform.localScale.z = V[N] |
| 0EAN | create | create targetGameObject from prefabs[V[N]] |
| 0EB0 | createCube | create targetGameObject from a cube primitive |
| 0EB1 | createSphere | create targetGameObject from a sphere primitive |
| 0EB2 | createCylinder | create targetGameObject from a cylinder primitive |
| 0EB3 | createCapsule | create targetGameObject from a capsule primitive |
| 0EB4 | createPlane | create targetGameObject from a plane primitive |
| 0EB5 | createQuad | create targetGameObject from a quad primitive |
| 0EB6 | move | targetGameObject.position = new Vector3(V0, V1, V2) |
| 0EB7 | rotate | targetGameObject.transform.localRotation = new Vector3(V0, V1, V2) |
| 0EB8 | scale | targetGameObject.transform.localScale = new Vector3(V0, V1, V2) |
| 0EB9 | reparent | targetGameObject to parentGameObject, whose name is stored in the string at the address pointed to by V0 and V1 |
| 0EBA | addMaterial | adds a material to targetGameObject |
| 0EBB | setMaterialColor | sets the targetGameObject main material color |
| ... | | |
| 0EF0 | send | send the bytes in the dataport to the targetGameObject |
| ... | | |
| 0EF9 | logging | enable or disable logging using V0 as flag |
| 0EFA | compatibilityMode | enable CHIP-8 compatibility |
| 0EFB | clockMultiplier | set the clock multiplier specified in V0 |
| 0EFC | pause | set manual breakpoints in code |
| 0EFD | halt | an alias for pause |
| 0EFE | reset | resets registers to their initial power on states. Any GameObjects previously created via an associated UniCHIP8Router, and having their .destroyOnReset properties set to true will be destroyed. By default UniCHIP8, which inherits from UniCHIP8Node, sets it's destroyOnReset to false so the virtual machine does not get destroyed. |
| 0EFF | powerDown | simulates a power down and resets the system |
