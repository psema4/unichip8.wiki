### How UniCHIP8 communicates with GameObjects in Unity 3D scenes

UniCHIP8 leverages the command and messaging patterns to enable communications between a UniCHIP8 component and your scene.

* The [UniCHIP8Router](https://github.com/psema4/unichip8/blob/master/Assets/UniCHIP8/Scripts/UniCHIP8Router.cs) component operates as a simple text-based message broker; it maintains a registry of connected nodes
* The [UniCHIP8Node](https://github.com/psema4/unichip8/blob/master/Assets/UniCHIP8/Scripts/UniCHIP8Node.cs) component connects it's attached GameObject to a UniCHIP8Router and processes messages
* The [UniCHIP8 component](https://github.com/psema4/unichip8/blob/master/Assets/UniCHIP8/Scripts/UniCHIP8.cs) is the CHIP-8 virtual machine itself; it inherits from UniCHIP8Node and attaches to a router

### Conventions

#### Calling the UniCHIP8 Extensions

[UniCHIP8 extended opcodes](https://github.com/psema4/unichip8/wiki/UniCHIP8-Opcodes) require that the I register be set to the starting address of a string, the name of a Unity GameObject, prior to being called.

Several UniCHIP8 extended opcodes require values be set in registers V0-V3 prior to be being called.

#### Strings

UniCHIP8 strings are null-terminated and must not be greater than 32 characters.

#### Memory Layout

| hex    (dec)  | description |
|---------------|-------------|
| 0x0000 (0000) | CHIP-8 reserved space starts |
| 0x01FF (0511) | CHIP-8 reserved space ends |
| 0x0200 (0512) | Boot address |
|   | ... |
| 0x0D50 (3408) | Data port starts |
| 0x0D6F (3440) | Data port ends |
|   | ... |
| 0x0D7F (3455) | CHIP-8 font data starts |
| 0x0DCE (3534) | CHIP-8 font data ends|
|   | ... |
| 0x0FFF (4095) | End of RAM |

#### File Naming

| extension | file type |
|-----------|-------------|
| filename.ch8 | CHIP-8 rom |
| filename.uc8 | UniCHIP8 rom |
| filename.8o | Octo CHIP-8 rom source |
| filename.u8o | Octo UniCHIP8 rom source|

### Tools

* Modified [Octo compiler for UniCHIP8](https://github.com/psema4/Octo/tree/feature/UniCHIP8)
* [UniCHIP8 Tools](https://github.com/psema4/unichip8-tools)
