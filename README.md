<div align="center">

# Hi, I'm Mitul Nasit 👋

[![Animated introduction](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1100&color=2DD4BF&center=true&vCenter=true&width=740&lines=Java+Software+Developer;Backend+%26+ERP+Systems;Static+Analysis+%26+Developer+Tooling;AI-assisted+Software+Engineering)](https://github.com/mknasit)

**Java Software Developer | Backend & ERP Systems | Static Analysis & Developer Tooling**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mitul-nasit-3ba2b418b) [![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/20793923/mitul-nasit) [![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mknasit) [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:imitulnasit@gmail.com)

</div>

I build enterprise software with Java, Angular, SQL and REST APIs. Since joining the software industry in 2023, I have progressed from a student developer to a full-time software developer, working on complex business workflows, warehouse systems, reporting and database-backed features.

My Master's thesis explores partial Java compilation for static analysis, combining practical software engineering with research into source-code models, compiler diagnostics and bytecode analysis.

## 💻 What I work on

- **Backend engineering:** Java business logic, REST APIs, transactional workflows and service integration.
- **Enterprise applications:** Angular interfaces, SQL, database migrations, sales, production and warehouse processes.
- **Reporting:** JasperReports, iText, PDF generation, dynamic aggregation and precision-sensitive calculations.
- **Engineering practices:** production debugging, refactoring, build troubleshooting, technical reviews and colleague support.

## 🔬 Master's thesis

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

## 🚀 Selected professional experience

- Designed and implemented priority-based warehouse stock-allocation logic, including stateful consumption and BigDecimal-based precision improvements.
- Implemented a transactional mobile stock-loading workflow with REST integration and lifecycle validation.
- Developed configurable sales-statistics reports, production-order workflows and cost-center business processes.
- Contributed to database migrations, integration improvements, release-candidate merges and production troubleshooting.

## 🛠️ Technical stack

### Languages

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Application development

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-009688?style=for-the-badge) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)

### Reporting

![JasperReports](https://img.shields.io/badge/JasperReports-DB2777?style=for-the-badge) ![iText](https://img.shields.io/badge/iText-D97706?style=for-the-badge)

### Program analysis

![Spoon](https://img.shields.io/badge/Spoon-0F766E?style=for-the-badge) ![JavaParser](https://img.shields.io/badge/JavaParser-2563EB?style=for-the-badge) ![SootUp](https://img.shields.io/badge/SootUp-7C3AED?style=for-the-badge) ![Jimple](https://img.shields.io/badge/Jimple-4F46E5?style=for-the-badge) ![ASM](https://img.shields.io/badge/ASM-475569?style=for-the-badge)

### Build & quality

![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white) ![Tomcat](https://img.shields.io/badge/Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)

Additional tools and concepts: JavaSymbolSolver, Java compiler API, database migrations, relational databases, transactional workflows and PDF generation.

## 🎯 Current interests

Java backend engineering · Developer tooling · AI-assisted software engineering · Static analysis · Program analysis · Research engineering

## 📈 GitHub activity

<div align="center">

<a href="https://github.com/mknasit">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=mknasit&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Mitul's GitHub activity statistics" />
</a>
<a href="https://github.com/mknasit">
  <img height="175" src="https://streak-stats.demolab.com?user=mknasit&theme=tokyonight&hide_border=true" alt="Mitul's GitHub contribution streak" />
</a>

</div>

