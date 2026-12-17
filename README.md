# gugeh-polygon-stats

gugeh-polygon-stats is a Python utility that inspects geographic coordinates for polygon stats issues and returns a precise exit code.

gugeh-polygon-stats - polygon stats for geographic coordinates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about polygon stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/gugeh-polygon-stats/releases) and [wiki](https://github.com/gomyx/gugeh-polygon-stats/wiki)

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m gugeh-polygon-stats sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/gugeh-polygon-stats
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
gugeh-polygon-stats [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
gugeh-polygon-stats [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
gugeh-polygon-stats [pass] point #3: polygons that cross the antimeridian need special handling
gugeh-polygon-stats [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
gugeh-polygon-stats [repair] point #5: ring winding order matters in GeoJSON RFC 7946
gugeh-polygon-stats [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
gugeh-polygon-stats [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
gugeh-polygon-stats [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
gugeh-polygon-stats [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
