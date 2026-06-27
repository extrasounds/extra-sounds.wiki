Welcome to the ExtraSounds wiki!
Here are some pages of interest:
* [[Custom sounds for resource pack creators]]  
* [[Custom sounds for mod developers]]

---

## Debugging options
The debugging options implemented in ExtraSounds are listed below.
You can obtain detailed information by specifying these options at runtime.

* `-Dextrasounds.debug=true` — Similar to the `--verbose` command-line option.<br>
  It provides detailed output on what ExtraSounds was trying to do.
  The amount of log output will increase significantly.

* `-Dextrasounds.debug.path=[path]`<br>
  Specify the debug output directory. The default is `debug/`.

* `-Dextrasounds.nocache=true`<br>
  It invalidates the [`SoundGenerator`](https://github.com/extrasounds/extra-sounds/blob/main/logics/src/main/java/dev/stashy/extrasounds/mapping/SoundGenerator.java)’s cache.
  ExtraSounds will regenerate the runtime sound pack.

* `-Dextrasounds.searchundef=true`<br>
  Compare the item registry with the runtime sound pack, and if any undefined items are found, log a message.
  Here, “undefined” refers to cases where a match is found for the fallback sound event `extrasounds:item.pickup`.<br>
  This was implemented to search for unknown blocks introduced in the new version.

* `-Dextrasounds.checkplayable=true`<br>
  Verify whether each sound event can actually be played.<br>
  This was implemented to verify whether sound events currently defined can be played back even in older versions.