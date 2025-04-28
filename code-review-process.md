# 📝 Code Review Process

At **Biddyapeeth**, maintaining high code quality is essential. Our code review process ensures that all code merges are thoroughly reviewed, tested, and scanned for issues before being integrated into the main codebase.

## Process Overview

1. **Feature Branch Merging to Develop**  
   - All new features are developed in separate **feature branches**.
   - Once a feature is completed, it is merged into the **develop branch**.
   - During this phase, code is reviewed by the team, and initial tests are run.

2. **Cleanup in Develop**  
   - After merging feature branches into **develop**, the team performs a detailed review to clean up any issues or errors.
   - We ensure that all code adheres to our coding standards and resolves any potential conflicts.

3. **Quality Checks and Automated Scans**
   - Before merging into the **main branch**, we ensure that the code passes several quality checks:
     - **SonarQube**: Static analysis to detect bugs, vulnerabilities, and code smells.
     - **CoderRabbitAI**: AI-driven code review to ensure best practices are followed.
     - **CodeQL**: Automated queries to identify security vulnerabilities.
     - **GitHub Actions**: Ensure all tests pass, including unit, integration, and end-to-end tests.

4. **Final Review and Merge to Main**
   - Once the **develop branch** is clean, and all tests pass, we perform a final review.
   - If everything is in order, the **develop branch** is merged into the **main branch**.
   - Only after all checks are successfully passed and the code is stable do we merge into **main**.

5. **Post-Merge Checks**
   - After merging to **main**, the code undergoes another round of testing to ensure stability.
   - We monitor the deployment for any unforeseen issues.

## Summary

At **Biddyapeeth**, we follow a structured and thorough code review process to ensure that our platform is built on a solid, high-quality foundation. By merging feature branches into **develop**, performing automated scans, passing all tests, and maintaining clean, error-free code, we ensure that every change deployed to **main** is reliable and secure.

