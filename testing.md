# 🧪 Testing

At **Biddyapeeth**, we emphasize quality and reliability through rigorous testing. We use **pytest** along with **Django** to test our codebase and ensure high coverage. To maintain transparency and track our testing progress, we integrate **SonarQube** for detailed code analysis and coverage reporting.

## Testing Framework: Pytest

We use **pytest** as our primary testing framework. It allows us to write simple and scalable test cases, ensuring that our code functions as expected at every stage of development. Pytest's flexible fixture system and extensive plugin support help us maintain high-quality standards throughout our development process.

- **Unit Testing**: We write unit tests to verify the correctness of individual components and functions.
- **Integration Testing**: We test how different parts of the system interact to ensure everything works together seamlessly.
- **End-to-End Testing**: Full application flows are tested to verify that users have a smooth experience.

## Coverage and Reporting

To maintain high-quality code, we track test coverage using **pytest coverage**. We generate reports to ensure that all areas of the application are tested and properly covered.

- **Pytest Coverage Report**: Provides a detailed overview of test coverage for our codebase, highlighting any gaps.
- **SonarQube Coverage**: We also integrate **SonarQube** to generate coverage reports that help us track quality metrics and spot issues early.

## SonarQube Configuration

checkout our SonarQube Property setup file - [click for the link](https://github.com/Learnathon-By-Geeky-Solutions/mindjunkies/blob/main/sonar-project.properties)

### Key Configuration Details:
- **Sources**: The source code for the project is located in `./mindjunkies`, excluding files like migrations, tests, and static assets.
- **Test Coverage**: We specify the coverage report location as `coverage.xml`, ensuring that the test coverage is tracked and analyzed.
- **Test Files**: Our test files are located under `./mindjunkies/tests/`, and SonarQube includes them for analysis.
- **Exclusions**: We exclude non-essential files, such as those in `migrations`, `config`, and `static` directories, from the coverage report to focus on core business logic.

## Continuous Integration and Testing

We integrate automated testing into our **CI/CD pipeline** using GitHub Actions. Every pull request triggers a suite of tests to ensure that no new issues are introduced. Once tests pass, we generate the coverage report and run the **SonarQube** analysis to ensure code quality before merging.

---

## Summary

At **Biddyapeeth**, we ensure high-quality code by integrating **pytest** for testing and **SonarQube** for detailed analysis and coverage reporting. This approach guarantees that our code is thoroughly tested, maintainable, and free from defects, enabling us to deliver a robust learning platform for our users.

