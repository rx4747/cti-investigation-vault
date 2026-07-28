# Investigations

Use one note per active investigation. Link its intelligence requirement,
sources, relevant STIX object notes, working hypotheses, timeline, gaps, and
eventual report.

Investigation notes organize analysis but are not automatically STIX objects.
When the investigation itself must be exported, represent it deliberately as a
supported type such as Grouping and populate `object_refs` with the included
typed notes.

For a realistic graph, import `Examples/OASIS APT1/apt1.json`. The official
OASIS Bundle includes the APT1 Report and every object it references, making it
a better starting point for learning the workflow than a hand-built toy case.

Return to [[00 Home/CTI Workbench|CTI Workbench]].
