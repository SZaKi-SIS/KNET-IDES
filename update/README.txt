UPDATE FOLDER / AKTUALIZACJE
===========================

version.json
------------
The app reads this file in SETTINGS -> SZUKAJ AKTUALIZACJI.
Fields:
  version : newest version, dotted numbers (e.g. "1.0.1")
  url     : direct link to the setup .exe of that version
  sha256  : SHA-256 of the setup file (the app refuses any other file)
  notes   : what changed (shown in the update window)

After uploading a new setup:
  1. replace url with the new download link
  2. put the new SHA-256 in sha256   (PowerShell: Get-FileHash FILE -Algorithm SHA256)
  3. bump version and notes
  4. commit version.json

archive/
--------
Old setups live in GitHub Releases: every release keeps its own
KNET-IDES3.0-Setup.exe asset, so anyone can go back to a version that
worked for them. Keep one tag per version (v1.0.0, v1.0.1, ...).

Local archive on the build PC:
  C:\Users\kacpe\OneDrive - ROC van Twente\instalator\archiwum\
