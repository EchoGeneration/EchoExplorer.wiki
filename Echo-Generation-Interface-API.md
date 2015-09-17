Objectives of Online Echo Generation:
- Single, unified API for both Training and Game
- Specifically for Training, enable arbitrary staircase experiments to be run.
- Allow for dynamic generation of echos from base sound file(s)

Basic API:
- `generateEcho(float distance, float angle, float gain=1.0) -> (float[] left_channel, float[] right_channel)`
- - Generates an echo that reflects at the given `distance` and `angle`, amplifying the returning sound by `gain`
- `generateEcho(float time, float angle, float gain=1.0) -> (float[] left_channel, float[] right_channel)`
- - Generates an echo with a delay of `time`, that reflects at the given `angle`, amplifying the returning sound by `gain`.
