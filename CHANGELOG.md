## 1.1.6 - 2026-12-05

- First release on the LMS Labs store. Supported on Moodle 4.5 to 5.3.
- Fixed: adding the activity created its gradebook item without a link to the activity (PHP warning "Undefined property \$id"). The grade item is now linked correctly.
- Fixed: the activity settings form asked for a language string that Moodle does not have, which showed a developer warning. The language menu now says "Site default".
- Fixed: the "View reports" button asked for a language string that did not exist.
- Fixed the AI Central Config (local_aiconfig) dependency: it named a 13-digit version that no release can reach, so Moodle refused to install the plugin. It now asks for any local_aiconfig from 2025-01-01.
- Moodle's code checker and PHPDoc checker now pass with no errors or warnings: comments, docblocks and variable names tidied, long lines wrapped. No change to what teachers or students see.
- Added Moodle Plugin CI on GitHub, run on Moodle 4.5, 5.2 and 5.3 with PostgreSQL and MariaDB.
- Tested on Moodle 4.5, 5.2 and 5.3. Nothing to do after upgrading.

## 1.1.5 - 2026-08-29

### Changed
- RELEASE RECOVERY: Republished the reviewed authoritative source under a new immutable tag because the historical tag contained a different source tree. No functional changes.

# Changelog - mod_aitrainingsim

