# Canvases

Use Obsidian Canvas to arrange investigation, source, report, and STIX object
notes visually.

A Canvas arrow is contextual unless both endpoints are typed STIX file nodes,
the edge is directed, and its label uses `stix:<relationship-type>`. The plugin
can validate, visualize, and export an active Canvas with those exact rules.

Open [[Examples/OASIS APT1/APT1 Investigation.canvas|APT1 Investigation]] for a
generated example containing 46 visible object notes and 30 labeled STIX
relationship edges. It is a readable starting layout for the complete official
Bundle, not a replacement for the 76-note import snapshot.

To create one for your own work, open a typed note and run **Generate canvas
from active STIX graph**, or open an import overview and run **Generate canvas
from current folder**. The result is an ordinary editable `.canvas` file.

Return to [[00 Home/CTI Workbench|CTI Workbench]].
