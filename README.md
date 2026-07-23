# Ghostline Parkour

A first-person cyberpunk parkour level developed with Unreal Engine 5.6 and Blueprint.

## Gameplay

The player leaves the starting elevator, crosses a series of timing-based obstacles, avoids hostile drones, activates checkpoints, and reaches the destination elevator.

- First-person movement, jumping, and dash
- Opening and closing doors
- Rotating bridges with different speeds
- Drone detection, following, and attacks
- Checkpoint and respawn system
- Interactive elevator and level-completion flow

## Technical Highlights

### Drone Follow

Spring Arm lag is used to smooth the drone's following movement and avoid visually rigid attachment to the player.

### Elevator Sequence

The elevator logic separates door movement from platform movement. A Timeline closes the door first, then moves the elevator after the closing sequence has completed.

### Checkpoints

The latest activated checkpoint is recorded so the player respawns near their current progress rather than restarting the full level.

## Controls

| Input | Action |
| --- | --- |
| `F` | Interact with the elevator / doors |
| `Left Shift` | Dash |

## Development

- Engine: Unreal Engine 5.6
- Scripting: Blueprint
- Responsibilities: level design, Blueprint logic, scene assembly, and implementation

## Project Files

Unreal Engine binary assets are managed through Git LFS. Generated directories such as `Binaries`, `DerivedDataCache`, `Intermediate`, and `Saved` are intentionally excluded.

Large third-party environment asset packs are not redistributed in this repository. A packaged build or complete project download can be provided separately.

## Author

YI JIANG — Level design, Blueprint logic, and implementation
