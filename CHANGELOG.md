# Changelog

## [1.8.0] - 2026-06-09

### Added
- Rate Limiting to public APIs
    - Limited /auth to 10 requests per minute
    - Limited other APIs to 40 requests per minute

## [1.7.5] - 2026-01-08

### Added 
- error messages on create and edit page
- documentation
- improved docker volume structure

## [1.7.4] - 2026-01-07

### Fixed

- configured correct favicon for desktop web view

## [1.7.3] - 2026-01-06

### Added

- documentation for EK in README
- Swagger/OPEN-API documentation

## [1.7.2] - 2026-01-06

### Fixed

- timestamps

## [1.7.1] - 2026-01-06

### Fixed

- global filtering

## [1.7.0] - 2026-01-06

### Added

- global filtering

## [1.6.0] - 2026-01-06

### Changed

- separated export menu and filter menus

### Added

- daily report component
- reports page
- api endpoints
- implementation of a global header in frontend
- server pagination to report endpoints

### Removed

- logout button in table

### Fixed 

- timestamps
- darkmode

## [1.5.0] - 2026-01-05

### Added

- added export to csv functionallity in front- & backend

### Fixed 
- date in & out filter

## [1.4.0] - 2026-01-05

### Added

- added backend and frontend pagination and filtering

### Fixed

- PWA configuration


## [1.3.1] - 2026-01-04

### Fixed

- create-box test
- CI-Workflow

## [1.3.0] - 2026-01-04

### Added

- implemented restricted access to analysis and sample for researcher role

### Fixed

- ci errors

## [1.2.2] - 2026-01-04

### Added

- loading bar on login button

## [1.2.1] - 2026-01-04

### Added

-  login functions to e2e tests

### Fixed

- wrong css class names

## [1.2.0] - 2026-01-03

### Added

- login with JWT
- httponly cookies
- role based access

## [1.1.2] - 2026-01-03

### Added 

- users and roles to schema
- users into db
- backup of the users

## [1.1.1] - 2026-01-03

### Changed

- improved workflow
- improved networks
- improved reverse-proxy
- improved docker-compose

## [1.1.0] - 2026-01-02

### Added

- volumes for caddy file in docker-compose.prod

## [1.0.0] - 2026-01-02

### Changed

- improved docker & github workflow

### Added

- docker-compose.prod.yml

## [0.1.1] - 2026-01-02

### Changed

- improved CI/CD

## [0.1.0] - 2026-01-02

### Added

- implemented auth controller for user validation including JWT Logic

## [0.0.0] - 2026-01-28

_Initial Release._

[1.8.0]: https://github.com/mbauerTgm/zuckeristdrueben_insy5-mbauer_mdragne/tree/2e1242608263e5a57ec21d15164eda77aa0315b1
[1.7.5]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/40d5d5d928ac8007b068e0a3008584b9e6f1edab
[1.7.4]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/fa9408150a941e6b0ff3662e486c3b3798819081
[1.7.3]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/69b151e4cb6877aa13c2c5bb6e7be66138311363
[1.7.2]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/e167af1148995b76d608aba08b1cb58c76cb7700
[1.7.1]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/8c88a851b8affb85a1f26c4c4cafa37f067d2939 
[1.7.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/cec62df69860a46d988e7acda8ec64695db14dbb
[1.6.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/4b2837c07af7081559d48ee0a2aa8cd259908092
[1.5.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/44d8c49bfd213de308f0b2409ad0d8c6536ac824
[1.4.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/4bb903323fc84808a81d501eb750b1654715fca1
[1.3.1]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/79144273ac8bceb69aee01977a54cf98716a383f
[1.3.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/aedbc7946c8f5080fea64e33e991d5ff1d4bf742
[1.2.2]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/ed8d9dc0edbe7b92cb9265aab53eae85d675e731
[1.2.1]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/3a2c7d84333e0c25d9ff12d95fe3a25beebcf724
[1.2.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/fd863b362a7b1f4ebea3025fec4f6f7a4c5c39b7
[1.1.2]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/d908c8cf17c2f3e51f9d277b5867f10629c3d9a5
[1.1.1]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/69b585eaf127188915ae14b2bbe46c9906c106a6
[1.1.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/cba2f4cde0fee2743cf00054010a87422896b35e
[1.0.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/3b2679f368924f5a307bdb9533d2b5ad3358f646
[0.1.1]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/a894f83496c9eb460ce3a9c745baacd985fb05e4
[0.1.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/478cdf5090583ca6d7e85f5a9a6b51550aa7c1f5
[0.0.0]: https://github.com/TGM-HIT/insy5-informationssysteme-vue-pwa-pwa_mbauer_mdragne_dgernesch/tree/e7b2a4fcd251c46d46904be7c116df92ee8d66d7
