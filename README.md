# Hi, I'm Mitul Nasit 👋

**Java Software Developer | Backend & ERP Systems | Static Analysis & Developer Tooling**

I build enterprise software with Java, Angular, SQL and REST APIs. Since joining the software industry in 2023, I have progressed from a student developer to a full-time software developer, working on complex business workflows, warehouse systems, reporting and database-backed features.

My Master's thesis explores partial Java compilation for static analysis, combining practical software engineering with research into source-code models, compiler diagnostics and bytecode analysis.

[LinkedIn](https://www.linkedin.com/in/mitul-nasit-3ba2b418b) · [Stack Overflow](https://stackoverflow.com/users/20793923/mitul-nasit) · [GitHub](https://github.com/mknasit) · [Email](mailto:imitulnasit@gmail.com)

## What I work on

- **Backend engineering:** Java business logic, REST APIs, transactional workflows and service integration.
- **Enterprise applications:** Angular interfaces, SQL, database migrations, sales, production and warehouse processes.
- **Reporting:** JasperReports, iText, PDF generation, dynamic aggregation and precision-sensitive calculations.
- **Engineering practices:** production debugging, refactoring, build troubleshooting, technical reviews and colleague support.

## Master's thesis

### Enhancing and Evaluating Partial Java Compilation for Static Analysis

I developed and evaluated **JESSpro**, an extension of the existing JESS partial-compilation pipeline. JESSpro retains JavaParser-based slicing and introduces Spoon-informed stub synthesis to produce analyzable bytecode from incomplete Java source contexts.

```text
Java source → Method-level slice → Spoon-based stub synthesis
            → Java compiler → Partial bytecode → SootUp / Jimple
```

| Research area | Evaluation and findings |
| --- | --- |
| Source-level resolution | 917,584 occurrences; Spoon resolved 94.0% versus 61.4% for JavaParser under the evaluated incomplete-classpath configuration. |
| Partial compilation | 26,775 target methods from 283 repositories; baseline JESS and JESSpro achieved comparable global compilation success (60.31% and 60.35%). |
| Downstream analysis | 17,625 Jimple-comparable method pairs; 74.40% were identical at the evaluated Jimple level. Constant propagation revealed differences among comparable non-identical cases. |

### Selected research repositories

| Repository | Focus |
| --- | --- |
| [jess](https://github.com/mknasit/jess/tree/spoon-minimal-stubber) | JESSpro implementation: Spoon-informed stub synthesis extending the existing JESS pipeline. |
| [jess-testing](https://github.com/mknasit/jess-testing) | Experimental harness comparing Spoon and JavaParser under incomplete dependency context. |
| [SootUp integration](https://github.com/mknasit/SootUp/tree/develop/sootup.jess.integration) | Research-specific integration in the SootUp codebase for comparing partial and reference bytecode. |
| [jesspro-artifacts](https://github.com/mknasit/jesspro-artifacts) | Reproducibility material, experimental configurations, logs and evaluation results. |

## Selected professional experience

- Designed and implemented priority-based warehouse stock-allocation logic, including stateful consumption and BigDecimal-based precision improvements.
- Implemented a transactional mobile stock-loading workflow with REST integration and lifecycle validation.
- Developed configurable sales-statistics reports, production-order workflows and cost-center business processes.
- Contributed to database migrations, integration improvements, release-candidate merges and production troubleshooting.

## Technical stack

| Area | Technologies and concepts |
| --- | --- |
| Languages | Java, SQL, TypeScript, JavaScript, Python |
| Application development | Angular, REST APIs, ERP workflows, relational databases, Flyway |
| Reporting | JasperReports, iText |
| Program analysis | Spoon, JavaParser, JavaSymbolSolver, SootUp, Jimple, ASM |
| Build and quality | Maven, Jenkins, Git, JUnit, Java compiler API, Tomcat |

## Current interests

Java backend engineering · Developer tooling · AI-assisted software engineering · Static analysis · Program analysis · Research engineering

