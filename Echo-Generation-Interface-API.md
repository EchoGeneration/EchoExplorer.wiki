Objectives of Online Echo Generation:
- Single, unified API for both Training and Game
- Specifically for Training, enable arbitrary staircase experiments to be run.
- Allow for dynamic generation of echos from base sound file(s)

Basic API:
- `generateEcho(float distance, float angle, float gain=1.0) -> (float[] left_channel, float[] right_channel)`
  - Generates an echo that reflects at the given `distance` and `angle`, amplifying the returning sound by `gain`

Optimizations:
1. Caching
  - Cache recent values of generated echos to get better performance
  - E.g. Cache last n values.
2. Optimal Changes
  - Scan over the recent echos, and see if you can modify one of them in a minimal way, without needing to generate whole new echo.
  - E.g. If you generated a 3m echo, generating a 4m echo would simple involve adding in zeros corresponding to a 1m delay in the echo.