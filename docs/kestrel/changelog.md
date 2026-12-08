# Kestrel Changelog

## 1.3.13.0
- New option to import only default or active configurations
- Improvements to the SW Macro
- Added support for virtual parts
- Added option to share settings among a company
- UX Fixes for folder dialog
- Improved UX messaging for runfile saving and running migrations
- Fixed issue with missing Onshape folder selection with mapped folders

## 1.3.12.0
- Fixed issue with drawings and associated files being re-uploaded on subsequent runs

## 1.3.11.0
- Fixed issue with regionality and assembly transforms
- Fixed issue with drawing metadata mapping

## 1.3.10.0
- Fixed issue with project destinations in Onshape
- New changes to non-cad associated files to make the process clearer
- New changes to how folder recreation in Onshape is mapped and displayed
- Fixes for configured complex mappings

## 1.3.9.0
- Fixed issue with single configuration part metadata
- Added support for material mapping
- Added material support for quick parse - note that density is not supported
- Solidworks Macro Update -> The macro will now export material. Material mapping will require updating the macro.

## 1.3.8.0
- Fixed issue with document names exceeding Onshape length limit (capped at 256 char)
- Fixed issue where parts or assemblies with a failed configuration causing the entire file to fail
- Fixed issue where configured assemblies would have the first configuration incorrectly name the assembly tab

## Portal Updates 2026-10-07
- Added "File" type objects to manually added migration items
- Remove case sensitivity from search bars
- Fixed timezones for log times

## 1.3.7.0
- Improvements to logging for skipped assembly items
- Improvements to authentication for some users having issues

## 1.3.6.0
- Improvement to Onshape API interaction that should result in ~30% faster migrations
- Changes to authentication process to fix issues with slower logins and re-logins.

## 1.3.5.0
- Various UI improvements to make the migration process clearer
- Added Quick Parse function for faster file metadata extraction

## 1.3.4.0
- Fixed issue with special characters in file paths
- Added an _MMD scan summary window
- Update auth process to be more clear on status and a retry method
- Added more migration logs for metadata extraction step

## 1.3.3.0
- Fixed issue with certain character sequences breaking _MMD files
- Fixed issue where users setting the same property multiple times would cause upload failures
- UI Improvements

## 1.3.2.0
- Fixed issue where custom properties were filtered out of the settings drop down
- Fixed issue with malformed complex mappings
- Added support for multibody part files coming in as a composite part

## 1.3.1.0
- Fixed issue with multiline custom properties
- Fixed issue with blank version names not having a default

## 1.3.0.0
- Application is now digitally signed for added trust
- Support for selecting projects as upload destination in Onshape
- Added option to only update on major versions
- Fixed issue with assembly grouping
- Fixed issue with user deleting settings

## 1.2.3
- Fixed issue with associated document upload causing assemblies to fail
- Fixed issue with preview load delays
- Fixed issue with running migration on older or malformed metadata files

## 1.2.2
- Fixed issue with subassembly upload order

## 1.2.1
- Fixed authentication related issue

## 1.2
- Added a new option to search Onshape for latest released items during migration
- Added additional checks for auth issues
- Added a version check to the macro and runfile
- Added the ability to switch companies for users (visible in the web portal user profile page)
- Added ability to import CSV databases from other migration tools

## 1.1
- Added Y-Axis up option
- Fixed issue with assembly components not being extracted
- Fixed issue with Start Migration button
- Fixed issue with Macro that prevented it from being run
- Added more verbose files status names
- Added a quick start popup
- Fixed issue with configurations containing special characters

## 1.0 - Initial Release
