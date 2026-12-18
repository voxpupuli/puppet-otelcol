# Changelog

All notable changes to this project will be documented in this file.
Each new release typically also includes the latest modulesync defaults.
These should not affect the functionality of the module.

## [v4.0.0](https://github.com/voxpupuli/puppet-otelcol/tree/v4.0.0) (2026-12-18)

[Full Changelog](https://github.com/voxpupuli/puppet-otelcol/compare/v3.1.0...v4.0.0)

**Breaking changes:**

- drop suport for Debian 11, Scientific 7, Scientific 8, CentOS 8 [\#61](https://github.com/voxpupuli/puppet-otelcol/pull/61) ([TheMeier](https://github.com/TheMeier))

**Implemented enhancements:**

- feat: use Stdlib::Ensure::Package for package\_ensure [\#60](https://github.com/voxpupuli/puppet-otelcol/pull/60) ([TheMeier](https://github.com/TheMeier))
- puppetlabs/concat: Allow 10.x [\#58](https://github.com/voxpupuli/puppet-otelcol/pull/58) ([bastelfreak](https://github.com/bastelfreak))
- puppetlabs/stdlib: Allow 10.x [\#57](https://github.com/voxpupuli/puppet-otelcol/pull/57) ([bastelfreak](https://github.com/bastelfreak))
- Update requirements to allow OpenVox 9 [\#56](https://github.com/voxpupuli/puppet-otelcol/pull/56) ([sebastianrakel](https://github.com/sebastianrakel))

## [v3.1.0](https://github.com/voxpupuli/puppet-otelcol/tree/v3.1.0) (2026-07-07)

[Full Changelog](https://github.com/voxpupuli/puppet-otelcol/compare/v3.0.0...v3.1.0)

**Implemented enhancements:**

- Add connector support to OpenTelemetry Collector [\#51](https://github.com/voxpupuli/puppet-otelcol/pull/51) ([cyberkov](https://github.com/cyberkov))

## [v3.0.0](https://github.com/voxpupuli/puppet-otelcol/tree/v3.0.0) (2026-03-24)

[Full Changelog](https://github.com/voxpupuli/puppet-otelcol/compare/v2.0.0...v3.0.0)

**Breaking changes:**

- Add Support for Debian 13, RHEL 10, drop support for Debian 10, Ubunt… [\#45](https://github.com/voxpupuli/puppet-otelcol/pull/45) ([voxel01](https://github.com/voxel01))

**Implemented enhancements:**

- Implement Windows support [\#44](https://github.com/voxpupuli/puppet-otelcol/pull/44) ([cyberkov](https://github.com/cyberkov))

## [v2.0.0](https://github.com/voxpupuli/puppet-otelcol/tree/v2.0.0) (2025-09-12)

[Full Changelog](https://github.com/voxpupuli/puppet-otelcol/compare/v1.0.0...v2.0.0)

**Breaking changes:**

- telemetry: switch to using data structure list for telemetry [\#34](https://github.com/voxpupuli/puppet-otelcol/pull/34) ([b4ldr](https://github.com/b4ldr))
- Drop puppet, update openvox minimum version to 8.19 [\#32](https://github.com/voxpupuli/puppet-otelcol/pull/32) ([TheMeier](https://github.com/TheMeier))
- Change the default value for `$otelcol::processors::order` to 10 [\#22](https://github.com/voxpupuli/puppet-otelcol/pull/22) ([cyberkov](https://github.com/cyberkov))

**Implemented enhancements:**

- the used Internal Telemetry format is deprecated since otelcol 0.128.0 [\#31](https://github.com/voxpupuli/puppet-otelcol/issues/31)
- update to most uptodate version for default [\#40](https://github.com/voxpupuli/puppet-otelcol/pull/40) ([voxel01](https://github.com/voxel01))
- metadata.json: Add OpenVox [\#28](https://github.com/voxpupuli/puppet-otelcol/pull/28) ([jstraw](https://github.com/jstraw))
- Feature: support multiple configs [\#26](https://github.com/voxpupuli/puppet-otelcol/pull/26) ([cyberkov](https://github.com/cyberkov))
- Set Default file mode to 0600 and User to default in package [\#21](https://github.com/voxpupuli/puppet-otelcol/pull/21) ([voxel01](https://github.com/voxel01))
- Add support for Puppet 8 [\#20](https://github.com/voxpupuli/puppet-otelcol/pull/20) ([voxel01](https://github.com/voxel01))
- implement configfile validation [\#18](https://github.com/voxpupuli/puppet-otelcol/pull/18) ([cyberkov](https://github.com/cyberkov))

**Fixed bugs:**

- Fix: add service enable flag [\#27](https://github.com/voxpupuli/puppet-otelcol/pull/27) ([cyberkov](https://github.com/cyberkov))

**Merged pull requests:**

- types/component/name.pp: allow sub names to have - and \_\_ [\#39](https://github.com/voxpupuli/puppet-otelcol/pull/39) ([b4ldr](https://github.com/b4ldr))
- otelcol::config: Add proxy support [\#35](https://github.com/voxpupuli/puppet-otelcol/pull/35) ([b4ldr](https://github.com/b4ldr))

## [v1.0.0](https://github.com/voxpupuli/puppet-otelcol/tree/v1.0.0) (2023-11-24)

[Full Changelog](https://github.com/voxpupuli/puppet-otelcol/compare/d13c240d1433ac4a0d925dddb33b0bd9250f87ef...v1.0.0)

**Breaking changes:**

- Drop Support for Ubuntu 18.04 [\#14](https://github.com/voxpupuli/puppet-otelcol/pull/14) ([voxel01](https://github.com/voxel01))
- Refactor Module to allow definition of types [\#11](https://github.com/voxpupuli/puppet-otelcol/pull/11) ([voxel01](https://github.com/voxel01))

**Implemented enhancements:**

- Add support for Debian 12 [\#9](https://github.com/voxpupuli/puppet-otelcol/pull/9) ([voxel01](https://github.com/voxel01))
- Add acceptance tests [\#6](https://github.com/voxpupuli/puppet-otelcol/pull/6) ([voxel01](https://github.com/voxel01))
- Add includefile [\#5](https://github.com/voxpupuli/puppet-otelcol/pull/5) ([voxel01](https://github.com/voxel01))
- Add service config [\#4](https://github.com/voxpupuli/puppet-otelcol/pull/4) ([voxel01](https://github.com/voxel01))

**Fixed bugs:**

- Fix installation with archive [\#7](https://github.com/voxpupuli/puppet-otelcol/pull/7) ([voxel01](https://github.com/voxel01))

**Closed issues:**

- default configuration file/owner/group [\#8](https://github.com/voxpupuli/puppet-otelcol/issues/8)

**Merged pull requests:**

- Drop broken OL 7 testing [\#13](https://github.com/voxpupuli/puppet-otelcol/pull/13) ([bastelfreak](https://github.com/bastelfreak))
- fixtures.yml: Pull dependencies from git [\#12](https://github.com/voxpupuli/puppet-otelcol/pull/12) ([bastelfreak](https://github.com/bastelfreak))
- Initial implementation [\#1](https://github.com/voxpupuli/puppet-otelcol/pull/1) ([cyberkov](https://github.com/cyberkov))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
