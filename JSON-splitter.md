# Rationale

Large scans pose a problem for Blackduck in general, may ail due to insufficient resources and take uncertain amount of time to process. This utility allows to break it into manageable chunks while maintaining project.
Uploaded One file at the time greatley reduces chances of failure.

# Usage

python3 split_scan_grap_json.py "<Original JSON File>"

Program will generate a set of files named
<Original JSON File>-xxxxxxxx.json

# Note

Do not upload original file! JSON splitter processes JSON files generated with ScanGraph enabled.
