# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [8.3.2] - 2026-12-02

### Changed
- Updated error message for ChooseCallOffMechanism page ([PR 2684](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2684))

### Fixed
- Changes to the sector now logs on admin side ([PR 2683](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2683))
- Corrected phone number format on spreedsheet download ([PR 2681](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2681))
- Fixed bug where Lot 2 path with 1 service and single supplier result in error ([PR 2680](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2680))


## [8.3.1] - 2026-11-20
### Changed
- Upgrade ALPINE version to v3.24

## [8.3.0] - 2026-11-20
### Added
- Added tag line/description for RM6374 supplier ([PR 2662](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2662))
- Long-Term Solution Lot 2
    - Upload 
    - Inital result page update
    - View and edit rate on admin side (individual rate per service)
    - Frontend -without checkout 
    - Frontend -with checkbox

### Removed
- removed Legal Services RM6374 interim solution for lot 2 ([PR 2656](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2656))


## [8.2.1] - 2026-10-01
### Added
- Added customer sector down selection for RM6374 ([PR 2629](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2629))

## [8.2.0] - 2026-09-15
### Added
- Added trading name to supply teacher search results and enabled searching via trading name ([PR 2627](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2627))

### Fixed
- Fixed rate rounding issue on supply teachers caused by floating-point truncation ([PR 2625](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2625))

## [8.1.2] - 2026-09-10
### Changed
- Added checkboxes to enable direct comparison of supplier results ([PR 2621](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2621))
- Updated the quote process logic to require a minimum of 3 suppliers ([PR 2621](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2621))
- Updated copy and content layout on the initial results page (NDF-391) ([PR 2623](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2623))

### Removed

- Pop up tab to view supplier rate before the comparision ([PR 2621](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2621))

## [8.1.1] - 2026-09-01
### Added
- Added unit tests for the RM6374 upload checker to verify functionality ([PR 2615](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2615))

### Changed
- Enhanced the Admin User Report data output ([PR 2616](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2616))
- Updated user registration confirmation message with explicit instructions to check spam folders ([PR 2618](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2618))
- Updated guidance on RM6360 Legal Panel for Government to direct users to RM6374 (replacing RM6240) ([PR 2617](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2617))

## [8.1.0] - 2026-08-20

### Added
- Added admin capability to generate user reports ([PR 2613](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2613))

### Fixed
- Fixed download functionality for RM6374 administrators ([PR 2610](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2610))

### Changed
- Updated RM6374 Lot 5 title from **Transport and Planning** to **Transport and Rail** ([PR 2612](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2612))

## [8.0.0] - 2026-08-12

### Added

- Add the inital pages for the new Legal Services framework RM6374 ([PR 2519](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2519))
- Added the full Legal Services framework RM6374 with interim solution for lot 2 

## [7.0.0] - 2026-06-15

### Added

- Added the ability to add jurisdictions for legal panel for government ([PR 2475](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2475))
- Add change log records for admin updates to supplier data ([PR 2484](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2484))
- Add change logs download in the admin section ([PR 2502](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2502))

### Changed

- Update how we do releases to preview and production to target a specific tag ([PR 2472](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2472))
- Allow framework status to be updated at the framework level rather than the service level ([PR 2476](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2476))
- Update the sign in page heading for supply teachers ([PR 2486](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2486))
- Refactored the admin name spacing for Legal Services and Supply Teachers ([PR 2501](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2501))
- Change how jurisdictions work so that they have a framework relationship ([PR 2518](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2518))

## [6.7.3] - 2026-05-13

### Fixed

- Fix issue where nominated work was imported as a percentage instead of money ([PR 2456](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2456))
- Fix templates for ST RM6376 ([PR 2456](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2456))

## [6.7.2] - 2026-05-13

### Fixed

- Fix issue where nominated work was shown as a percentage instead of money ([PR 2453](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2453))

### Changed

- Update ST admin upload to mark suppliers as accredited or not ([PR 2444](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2444))

### Added

- Allow rates to be blank for Supply Teachers ([PR 2453](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2453))

## [6.7.1] - 2026-05-12

### Fixed

- Fix issue with the admin upload where clashes were not accounted for ([PR 2441](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2441))

### Changed

- Update CCS Frontend to v3.2.0 ([PR 2429](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2429))
- Remove the "use gca" flags ([PR 2429](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2429))

## [6.7.0] - 2026-04-30

### Added

- Added links to more easily access and edit the framework status ([PR 2350](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2350))
- Add the inital code for the new Supply Teachers framework RM6376 ([PR 2343](https://github.com/Crown-Commercial-Service/crown-marketplace/pull/2343))
- Add service dashboard page for new Supply Teachers framework RM6376 ([PR 2361](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2361))
- Added fully managed worker question pages to new Supply Teachers framework RM6376 ([PR 2362](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2362))
- Add test data for new Supply Teachers framework RM6376 ([PR 2363](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2363))
- Add initial admin pages for new Supply Teachers framework RM6376 ([PR 2365](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2365))
- Migrate admin uploads to use the same model ([PR 2376](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2376))
- Add admin section for Supply Teachers ([PR 2401](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2401))
- Add additional information for Supply Teachers ([PR 2402](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2402))
- Add admin upload section for Supply Teachers ([PR 2404](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2404))
- Add the supplier search for buyers ([PR 2405](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2405))
- Update the title Supply Teachers RM6376 framework ([PR 2420](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2420))
- Add ability for admin to update branches ([PR 2440](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2440))

### Changed

- Upgrade Rails to v8.1.2.1 ([PR 2348](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2348))
- Upgrade Ruby to v4.0.2 ([PR 2349](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2349))

### Fixed

- Make email validation consistent across authentication ([PR 2403](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2403))

## [6.6.0] - 2026-03-18

### Added

- Add flag to show GCA branding ([PR 2273](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2273))
- Added a new question for LPfG ([PR 2266](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2266))
- Added another new question for LPfG ([PR 2316](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2316))
- Added service dashboard page for new supply teachers framework ([PR 2361](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2361))
- Added fully managed worker question pages to new supply teachers framework ([PR 2362] (https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2362))

### Changed

- Update GOV.UK Frontend and CCS Frontend ([PR 2251](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2251))
- Add description attribute to services ([PR 2257](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2257))
- Updated content that references CCS to now reference GCA ([PR 2288](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2288))
- Replace virtus with native Rails models ([PR 2295](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2295))
- Update GOV.UK Frontend to v6 and CCS Frontend v3 ([PR 2328](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2328))

## [6.5.0] - 2025-12-09

### Changed

- Update CCS Frontend with the new linear CCS logo ([PR 2198](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2198))
- Update CCS Frontend with the crown on the footer ([PR 2199](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2199))
- Upgrade Bun to v1.3.3 ([PR 2205](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2205))
- Update the LPfG reports to show all the details ([PR 2200](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2200))
- Upgrade Rails to v8.1.1 ([PR 2201](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2201))

## [6.4.0] - 2025-11-19

### Changed

- Update how the show pages are displayed to help with editing ([PR 2159](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2159))
- Add `rate_type` and `mandatory` flag to the positions to improve data model ([PR 2170](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2170))
- Updated LPfG spreadsheets for import ([PR 2171](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2171))
- Updated LPfG live date ([PR 2179](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2179))
- Allow some LPfG attributes to be blank ([PR 2186](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2186))

### Added

- Add the ability for admins to update a supplier's status on a lot ([PR 2160](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2160))
- Add the ability for admins to update a supplier's services on a lot ([PR 2161](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2161))
- Added Legal Project Managers position ([PR 2171](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2171))
- Add the ability for admins to update a supplier's rates on a lot ([PR 2180](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2180))

## [6.3.0] - 2025-10-28

### Added

- Moved some rake tasks into `DataLoader` module to allow them to be run using SideKiq ([PR 2114](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2114))
- Add the buyer details section for Legal Panel for Government ([PR 2121](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2121))
- Add new Information about requirement step for LPfG journey ([PR 2125](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2125))
- Add the ability to update the supplier details ([PR 2144](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2144))
- Add ability to download the rates for comparison ([PR 2145](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2145))
- Added additional logs on user's searches for LPfG ([PR 2153](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2153))

### Changed

- Added the `category` attribute to the jurisdictions ([PR 2104](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2104))
- Updated the copy on the landing page for LPfG ([PR 2123](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2123))
- Upgrade ruby version to v3.4.7 ([PR 2124](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2124))
- Updated copy for LPfG pages ([PR 2125](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2125))
- Update GOV.UK Frontend and CCS Frontend ([PR 2133](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2133))
- Updated the LPfG search report to add new questions from journey ([PR 2136](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2136))
- Freeze the left hand column when viewing the supplier rates for comparison ([PR 2136](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2136))
- Changed 'position' to 'grade' ([PR 2145](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2145))

### Fixed

- Fix issue where organisation sector name was not being shown correctly ([PR 2126](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2126))
- Fix issue where the date validation for checking a real date was not triggering ([PR 2134](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2134))

### Security

- Fix issue where send was taking an unsafe parameter as an argument to find framework ([PR 2154](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2154))

## [6.2.0] - 2025-09-22

### Added

- Add admin sections to view the supplier data ([PR 2077](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2077))

### Changed

- Update CCS Frontend with the new CCS branding ([PR 2071](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2071))
- Update positions to belong to the lot to make them easier to work with ([PR 2090](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2090))

## [6.1.0] - 2025-08-21

### Changed

- Update how UK bank holiday dates are managed ([PR 2045](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2045))

### Added

- Updated the admin sections for the legacy services to include the ability to generate reports of user activity ([PR 2034](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2034))

### Fixed

- Fix issue of the date items not being copied and so making the HTML very large ([PR 2035](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2035))
- Fixed an issue where supplier duns numbers were saved looking as a float (with a .0) and not as an int ([PR 2060](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2060))

### Removed

- Now that the update has happened to the the supplier data to make it generic, we can remove the old tables ([PR 2061](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2061))

## [6.0.0] - 2025-08-07

### Added

- Add the first set of code for Legal Panel for Government ([PR 2000](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2000))
- Add the next set of code for Legal Panel for Government with supplier results ([PR 2003](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2003))
- Add the admin upload Legal Panel for Government ([PR 2016](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2016))
- Add supplier comparison for Legal Panel for Government ([PR 2023](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2023))

### Changed

- Small change...
  In all seriousness this is something I’ve wanted to do for a while.
  I have made generic framework and supplier models that can be used by all the frameworks in this service.
  This should make managing and adding new services and frameworks easier going forward ([PR 1996](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1996))
- Make jurisdiction more like a lot service to help with Legal Panel for Government ([PR 2001](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2001))
- Upgrade Bun to v1.2.18 ([PR 2000](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2000))
- Use javascript for file uploads ([PR 2002](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/2002))

## [5.1.0] - 2025-06-30

### Added

- Add the MCF4 lot document ([PR 1976](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1976))

### Changed

- Set the correct dates for MCF3 and MCF4 ([PR 1976](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1976))
- Upgrade CCS Frontend Helpers version to v2.5.0 ([PR 1985](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1985))
- Update the MCF4 lot document ([PR 1981](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1981))

## [5.0.1] - 2025-06-13

### Fixed

 - Make sure DfE Sign In button uses a form ([PR 1967](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1967))

## [5.0.0] - 2025-06-09

### Changed

- Upgrade Rails to v7.2.2.1 ([PR 1898](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1898))
- Use Bun to manage our assets ([PR 1898](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1898))
- Use the `DistributedLocks` to prevent concurrent uploads of data ([PR 1898](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1898))
- Upgrade Bun to v1.2.13 ([PR 1922](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1922))
- Upgrade CCS Frontend Helpers version to v2.4.0 ([PR 1923](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1923))
- Upgrade CCS Frontend version to v1.4.1 ([PR 1923](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1923))
- Upgrade ruby version to v3.4.3 ([PR 1931](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1931))
- Replace our `omniauth_openid_connect` fork with the actual gem as it now being supported ([PR 1932](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1932))
- Upgrade Rails to v8.0.2.0 ([PR 1960](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1960))

## [4.2.0] - 2025-01-23

### Changed

- Upgrade ruby version to v3.4.1 ([PR 1783](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1783))
- Upgrade alpine version to v3.21 ([PR 1783](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1783))
- Upgrade CCS Frontend Helpers version to v2.1.0 ([PR 1782](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1782))
- Upgrade CCS Frontend version to v1.3.2 ([PR 1780](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1780))
- Upgrade ruby version to v3.3.6 ([PR 1725](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1725))
- Update Node version to LTS version Jod (v22.11.0) ([PR 1713](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1713))
- Upgrade CCS Frontend Helpers version to v2.0.0 ([PR 1713](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1713))
- Upgrade CCS Frontend version to v1.2.0 ([PR 1713](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1713))
- Update alpine to v3.20 ([PR 1621](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1621))
- Upgrade ruby version to v3.3.5 ([PR 1620](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1620))
- Upgrade ruby version to v3.3.4 ([PR 1598](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1598))

### Removed

- Remove Turbolinks as it is no longer supported ([PR 1594](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1594))

## [4.1.1] - 2024-08-22

### Security

- Various dependency updates

## [4.1.0] - 2024-07-11

### Added

- Upgrade ruby version to v3.3.3 ([PR 1526](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1526))
- FMFR-1400 - Update the healthcheck route to check for the apps status ([PR 1524](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1524))
- Replace existing code with new components from ccs-frontend ([PR 1523](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1523))
- FMFR-1399 - Use ccs frontend for the shared assets ([PR 1487](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1487))
- FMFR-1398 - Use propshaft to build assets ([PR 1469](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1469))

### Security

- Various dependency updates

## [4.0.1] - 2024-05-30

### Fixed

- FMFR-1397 - Update email from support@ to the correct info@ ([PR 1456](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1456))

### Security

- Various dependency updates

## [4.0.0] - 2024-05-02

### Added

- Update ruby to v3.3.1 ([PR 1422](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1422))
- Update ruby to v3.3.1 ([PR 1422](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1422))
- Update ruby to v3.3.0 ([PR 1359](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1359))
- Update the browserslist DB ([PR 1333](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1333))
- Upgrade Rails to v7.1 ([PR 1150](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1150))
- Ensure shakapacker GEM and NODE versions match ([PR 1305](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1305))
- Rename cookie_preferences cookie to cookie_preferences_cmp so that it does not conflict with corporate website ([PR 1222](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1222))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Simple helpers ([PR 1172](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1172))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Table ([PR 1173](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1173))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Header and footer ([PR 1174](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1174))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Button ([PR 1175](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1175))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Cookie Banner ([PR 1176](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1176))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Pagination ([PR 1177](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1177))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Form helpers ([PR 1193](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1193))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Authentication ([PR 1194](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1194))
- FMFR-1392 - Migrate to CCS Frontend Helpers - Clean up ([PR 1180](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1180))
- Update rails sass to v6 ([PR 1025](https://github.com/Crown-Commercial-Service/crown-marketplace-legacy/pull/1025))

### Security

- Various dependency updates
