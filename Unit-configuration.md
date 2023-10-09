# Unit configuration
We need some per-unit persistent configuration.  In order to keep-it-simple we will start by using text-based per-unit configuration files.  At a further stage we may consider using a central database.

We will have a separate configuration file for each unit and maybe a global one for the whole facility.  The file contents will be version controlled (most likely via git).

## Hierarchy
We propose the following hierarchy:
```
config
 |- global.yml
 |- unit01.yml
 |- unit02.yml
 |- ...
 |- unit20.yml
```

## Software package
A common problem with various Python config-file packages is that they don't preserve key ordering and/or comments when writing the files.  We found a potential [YAML parser/writer](https://yaml.readthedocs.io/en/latest/) that claims to remedy this issue.

## Per-unit contents
```yaml
Unit:
  Power: ordered list of the power socket names
  - empty
  - mount
  - focuser
  - stage
  - camera
  - cover
  Camera:
    SciencePixel - int,int Pixel coordinates on the camera associated with the science fiber (pixel coordinates)
    SetPoint: - float required temperature set point (centigrades)
    Exposure: float - exposure time (milliseconds)
  Stage:
    SkyPosition: encoder value of the `Sky` position (int)
    SciencePosition: encoder value of the `Science` position (int)
  Focuser:
    Optimal: encoder value for the `Optimal` focus position  
```

