[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-demo?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-demo/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-demo?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-demo/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-demo?style=for-the-badge&logo=opensourceinitiative)](https://opensource.org/license/mit/)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-demo/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-demo/actions/workflows/build.yml)
[![Documentation](https://img.shields.io/badge/Documentation-blue?style=for-the-badge&link=docs)](https://reqstool.github.io/reqstool-demo/)

# reqstool demo

Requirements traceability for developers and AI agents, from requirement to code to passing test, shown on a small Java service.

The demo has six requirements, and each one ends in a different verification outcome: verified, manual verification failed, not implemented, test failing, test skipped and test missing. It builds with Maven or Gradle and uses the [reqstool Maven plugin](https://github.com/reqstool/reqstool-java-maven-plugin) or the [reqstool Gradle plugin](https://github.com/reqstool/reqstool-java-gradle-plugin).

## Prerequisites

- JDK 25
- Maven 3.9 or later, or Gradle 9 or later
- Python 3.13 or later, for the reqstool client

## Run it

```bash
git clone https://github.com/reqstool/reqstool-demo.git
cd reqstool-demo
./mvnw clean verify
pipx install reqstool
reqstool status local -p docs/reqstool
```

The status shows one requirement complete and five incomplete:

```text
1/6 complete · 5 incomplete · FAIL
```

For Gradle, run `gradle build` and read the zip: `reqstool status local --maven build/reqstool/*.zip`.

## Documentation

The scenarios, the full output and the build setup are on the [demo page](https://reqstool.github.io/reqstool-demo/).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
