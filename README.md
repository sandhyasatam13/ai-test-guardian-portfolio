# AI Test Guardian
### AI-Powered Unit Test Generation for .NET Applications

AI Test Guardian is a developer-focused tool designed to analyse C# source code and assist in generating unit tests using locally hosted Large Language Models (LLMs).

The project explores how AI can improve unit testing productivity, code quality and regression testing in .NET applications while keeping AI processing local.

## Key Features

- **C# Code Analysis:** Uses Roslyn to inspect source code and identify production methods.
- **AI-Assisted Test Generation:** Integrates Ollama with Qwen 2.5 Coder to generate unit test suggestions.
- **Existing Test Mapping:** Identifies existing unit tests and maps them to production methods.
- **Git Change Analysis:** Analyses code changes to identify potentially impacted methods.
- **Test Generation:** Supports generating xUnit-based unit tests with Arrange, Act and Assert structure.
- **Local AI Execution:** Uses locally hosted models rather than requiring paid AI API services.

## Technology Stack

| Area | Technology |
|---|---|
| Language | C# |
| Framework | .NET 10 |
| Code Analysis | Roslyn |
| AI Integration | Ollama |
| LLM | Qwen 2.5 Coder |
| Unit Testing | xUnit |
| Mocking | Moq |
| Version Control | Git |

## Architecture

```text
       .NET Application
              |
              v
       C# Code Analyzer
           (Roslyn)
              |
              v
       Method Identification
              |
        +-----+------+
        |            |
        v            v
  Existing Test   Git Change
    Mapping        Analysis
        |            |
        +-----+------+
              |
              v
       Ollama Service
              |
              v
       Qwen 2.5 Coder
              |
              v
       AI Test Generation
              |
              v
        xUnit Test Output
```

## Project Structure

```text
AI.TestGuardian/
|
+-- EmployeeManagement.API/
+-- EmployeeManagement.Core/
+-- EmployeeManagement.Infrastructure/
+-- EmployeeManagement.Tests/
|
+-- AI.TestGuardian.Agent/
    |
    +-- Analyzers/
    |   +-- CSharpCodeAnalyzer.cs
    |   +-- GitChangeAnalyzer.cs
    |   +-- ChangedMethodInfo.cs
    |
    +-- Services/
    |   +-- OllamaService.cs
    |
    +-- Program.cs
```

## What I Learned

- Working with Roslyn APIs for C# source-code analysis.
- Integrating locally hosted LLMs into .NET applications.
- Designing AI-assisted developer productivity tools.
- Understanding test discovery and production-method-to-test mapping.
- Exploring Git-based impact analysis for regression testing.

## Project Status

Actively under development. Features and capabilities are being incrementally implemented and validated.

## Source Code

The implementation repository is maintained privately. This public portfolio provides an overview of the architecture, technologies and project capabilities.

## Author

.NET Full Stack Technical Lead | C# | ASP.NET Core | Angular | Azure | AI Engineering
