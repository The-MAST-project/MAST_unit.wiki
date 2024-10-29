# Unit configuration
We need some per-unit persistent configuration that is both readable and updateable.

We will have one configuration database per site, maintained on the site's control-pc, i.e. **`mast-wis-control`** and **`mast-ns-control`**.  This ensures locality and separation of the access to the site's configuration.  If one of the sites is down or inaccessible, the other can continue functioning.

We use the [MongoDB](https://www.mongodb.com/) database, chosen for being object-based thus mapping nicely to configuration maintenance.

Below is a screen shot of the Compass management tool for MongoDB, connected to the **`mast-wis-control`** machine.
<br>
<br>
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/mast-compass-screen.png" width="1118" height="893">

<br>

As seen in this screen-shot, on the MongoDB server at **`mast-wis-control`**:

* There is one database named **`mast`**
* There are a few collections in **`mast`**, one of them named **`units`**
* The **`units`** collection has
  * One document with the `name` field being **`common`**
  * A separate document for each **MAST-Unit** in the site.  In the example above, there is a document with the `name` field being **`mastw`**.  In the future, as we deploy more **MAST-Units**, each will have its own document.

# Logics

We aim at maintaining a common configuration base for all the units, with only the unit-specific values maintained separately.  This ensures that:
* Values common to all the units are all in one single place, without being duplicated per unit.  Global changes are thus easier to perform.
* Only the unit-specific values are kept per each unit.  These could be:
  * The focuser's `known_as_good_position`
  * The stage's `sky` and `spec` positions
  * Parameters of the `acquisition` and `guiding` ROIs.

## Getting a unit's configuration
The _configuration-management-code_ (python):
*  Fetches the document for the unit named **`common`** then the document for the unit in case (e.g. **`mastw`**).  Each of the documents will be received as a python dictionary.
* Superimposes the unit-specific dictionary onto the **`common`** dictionary (using `dict.deep_update()`).  Values that are unit-specific will override the generic values.

The resulting dictionary is the unit's configuration.

## Updating a unit's configuration
The _configuration-management-code_:
* Gets a full unit configuration dictionary updated with the unit's specific values.
* Performs a `dict.deep_diff()` against the **`common`** dictionary
* Saves the resulting dictionary as the MongoDB document in **`mast.units`** with `name` containing the unit's name.  This either updates or creates the document.

