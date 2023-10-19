# Unit configuration
We need some per-unit persistent configuration.  In order to keep-it-simple we will start by using text-based per-unit configuration files.  At a further stage we may consider using a central database.

We will have a separate configuration file for each unit (named by hostname) and maybe a global one (named mast) for the whole facility.  The file contents will be version controlled (most likely via git).

## Hierarchy
We propose the following hierarchy:
```
config
 |- mast.yml
 |- mast01.yml
 |- mast02.yml
 |- ...
 \- mast20.yml
```

## Software package
A common problem with various Python config-file packages is that they don't preserve key ordering and/or comments when writing the files.  We found a potential [YAML parser/writer](https://yaml.readthedocs.io/en/latest/) that claims to remedy this issue.

## Per-unit contents
```yaml
Unit:
  Power:              # ordered list of the power socket names (must have exactly one entry per power socket, use keyword 'empty')
  - empty
  - mount
  - focuser
  - stage
  - camera
  - cover
  - empty
  - empty

  Camera:
    SciencePixel     - x,y # coordinates on the camera sensor associated with the science fiber (int, pixel coordinates)
    SetPoint:        - c   # required temperature set point (float, centigrades)
    Exposure:        - ms  # exposure time (milliseconds)

  Stage:
    ImagePosition:   - p   # encoder value of taking positioning images (int)
    SpectraPosition: - p   # encoder value for taking spectra (int)

  Focuser:
    Optimal:         - p   # encoder value for the `Optimal` focus position (int)
```
<i>**Sagi:** Stage: ImagePosition,SpectraPosition; Focuser: InitialPosition</i><br>
**Arie**: Fixed
