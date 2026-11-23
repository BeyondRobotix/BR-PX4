# BR-PX4

Beyond Robotix fork of [PX4-Autopilot](https://github.com/PX4/PX4-Autopilot).

This default branch contains only this README. The firmware source lives on the
branches listed below. Pick the branch for your board and clone it directly:

```sh
git clone --recurse-submodules -b <branch> https://github.com/BeyondRobotix/BR-PX4.git
```

Build instructions are the same as upstream PX4, see
[docs.px4.io](https://docs.px4.io/main/en/). Each branch's board README (for
example `boards/beyondrobotix/brcore/README.md` on the `BR-Core` branch) has
the board-specific build and flash steps.

## Branches

### Upstream

| Branch | Description |
|---|---|
| `upstream` | Mirror of PX4 `main`. Contains no Beyond Robotix changes; base for upstream contributions. |

### Flight controllers

| Branch | Board | Description |
|---|---|---|
| `BR-Core` | `beyondrobotix_brcore` | BR Core hardware (STM32H743, V1.6) on PX4 v1.17.0, based on upstream `main`. Builds against [BeyondRobotix/NuttX](https://github.com/BeyondRobotix/NuttX) (see the branch's board README for build details, including switching back to the upstream NuttX commit). |

Use the branch that matches the hardware revision. The uploader checks the board
ID, so firmware must be built for the revision you have.

## Contributing upstream

Changes that are useful to the wider PX4 community should be submitted to
[PX4/PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) from a branch based
on `upstream`, following the
[PX4 contributing guidelines](https://docs.px4.io/main/en/contribute/).

## License

PX4 is licensed under the
[BSD 3-Clause License](https://github.com/PX4/PX4-Autopilot/blob/main/LICENSE).
All branches in this repository are distributed under the same license.
