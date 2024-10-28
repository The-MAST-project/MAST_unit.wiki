# Unit configuration
We need some per-unit persistent configuration that is both readable and updateable.

We will have one configuration database per site, maintained on the site's control-pc, i.e. **`mast-wis-control`** and **`mast-ns-control`**.  This ensures locality and separation of the access to the site's configuration.  If one of the sites is down or inaccessible, the other can continue functioning.

We use the [MongoDB](https://www.mongodb.com/) database, chosen for being object-based thus mapping nicely to configuration maintenance.

Below is a screen shot of the Compass management tool for MongoDB.

![Configuration](https://github.com/The-MAST-project/MAST_unit/blob/master/images/mast-compass-screen.png)

As seen in this screen-shot:
* There is one database named **`mast`**
* There are a few collections in **`mast`**, one of them named **`units`**
* The **`units`** collection has
  * One document with the `name` field being **`common`**
  * A separate document for each **MAST-Unit** in the site.  In the example above, there is a document with the `name` field being **`mastw`**.  In the future, as we deploy more **MAST-Units**, each will have its own document.

# Business logics

We aim at maintaining a common configuration base for all the units, with only the unit-specific values maintained separately.  This ensures that:
* Values common to all the units are all in one single place, without being duplicated per unit.  Global changes are thus easier to perform.
* Only the unit-specific values are kept per each unit.  These could be:
  * The focuser's `known_as_good_position`
  * The stage's `sky` and `spec` positions
  * Parameters of the `acquisition` and 
## Getting a unit's configuration
* The configuration management code (python) will first fetch the data for the unit named **`common`** then the document for the unit in case (e.g. **`mastw`**).  Each of the documents will be received as a python dictionary.
* The configuration management code superimposes the unit-specific dictionary onto the **`common`** dictionary.  Values that are unit-specific will override the generic values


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
    InitialPosition: - p   # encoder value at the end of startup routine (int)
```
<i>**Sagi:** Stage: ImagePosition,SpectraPosition; Focuser: InitialPosition</i><br>
**Arie**: Fixed
