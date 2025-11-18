# CLAUDE.md - AI Assistant Guide for Wflow.jl

This document provides comprehensive guidance for AI assistants working with the Wflow.jl codebase. It covers the repository structure, development workflows, coding conventions, and key architectural patterns.

## Table of Contents

- [Repository Overview](#repository-overview)
- [Project Structure](#project-structure)
- [Development Environment Setup](#development-environment-setup)
- [Code Organization](#code-organization)
- [Development Workflow](#development-workflow)
- [Testing Guidelines](#testing-guidelines)
- [Code Style and Conventions](#code-style-and-conventions)
- [Common Development Tasks](#common-development-tasks)
- [Key Architectural Patterns](#key-architectural-patterns)
- [Documentation](#documentation)
- [CI/CD Pipeline](#cicd-pipeline)
- [Important Files and Their Purposes](#important-files-and-their-purposes)

---

## Repository Overview

**Wflow.jl** is a Julia package that provides a hydrological modeling framework with several vertical and lateral concepts for running hydrological simulations. It is developed and maintained by Deltares and contributors.

- **Language**: Julia (≥ 1.10)
- **License**: See LICENSE file
- **Main Branch**: `master`
- **Version**: 1.0.0-rc3 (as of latest commit)
- **Documentation**: https://deltares.github.io/Wflow.jl/
- **Repository**: https://github.com/Deltares/Wflow.jl

### Key Features

- Multiple hydrological model concepts (SBM, SBM+Groundwater flow, Sediment)
- NetCDF-based input/output
- Basic Model Interface (BMI) support
- Multi-threading support
- Quarto-based documentation
- Pixi-based development environment

---

## Project Structure

```
Wflow.jl/
├── .github/              # GitHub workflows and configuration
│   └── workflows/        # CI/CD pipelines
├── Wflow/                # Main Julia package
│   ├── src/              # Source code
│   ├── test/             # Test suite
│   ├── Project.toml      # Package dependencies
│   └── Manifest.toml     # Locked dependency versions
├── docs/                 # Quarto-based documentation
│   ├── _quarto.yml       # Quarto configuration
│   ├── getting_started/  # Getting started guides
│   ├── user_guide/       # User documentation
│   ├── model_docs/       # Model documentation
│   └── developments/     # Developer guides
├── build/                # Build scripts for CLI executables
│   ├── create_binaries/  # Binary creation scripts
│   └── wflow_cli/        # CLI application
├── server/               # WflowServer implementation
├── utils/                # Utility scripts
│   └── sbom/             # Software Bill of Materials generation
├── pixi.toml             # Pixi environment configuration
├── pixi.lock             # Locked Pixi dependencies
├── .JuliaFormatter.toml  # Code formatting rules
└── .pre-commit-config.yaml # Pre-commit hooks
```

### Source Code Organization (`Wflow/src/`)

The source code is organized into domain-specific modules:

```
src/
├── Wflow.jl              # Main module entry point
├── bmi.jl                # Basic Model Interface implementation
├── config_*.jl           # Configuration handling
├── io.jl                 # Input/output operations
├── logging.jl            # Logging utilities
├── domain.jl             # Domain/grid definitions
├── network.jl            # Network/graph operations
├── states.jl             # Model state management
├── forcing.jl            # Forcing data handling
├── mass_balance.jl       # Mass balance calculations
├── sbm.jl                # SBM model components
├── sbm_model.jl          # SBM model initialization
├── sbm_gwf_model.jl      # SBM + Groundwater flow model
├── sediment_flux.jl      # Sediment flux calculations
├── erosion.jl            # Erosion processes
├── surfacewater/         # Surface water processes
├── glacier/              # Glacier processes
├── soil/                 # Soil processes
├── snow/                 # Snow processes
├── groundwater/          # Groundwater processes
├── vegetation/           # Vegetation processes
├── routing/              # Water routing algorithms
├── sediment/             # Sediment transport
│   ├── sediment_transport/
│   └── erosion/
└── demand/               # Water demand modeling
```

---

## Development Environment Setup

### Prerequisites

- **Pixi**: Package and environment manager (recommended)
- **Julia**: Version 1.10 or higher (installed via Juliaup through Pixi)
- **Pre-commit**: For running pre-commit hooks

### Initial Setup

```bash
# Install Julia and pre-commit hooks
pixi run install

# Initialize Julia environment
pixi run initialize-julia

# Download test data
pixi run download-test-data
```

### Manual Julia Setup (without Pixi)

If not using Pixi:

1. Install Julia 1.10+ using [Juliaup](https://github.com/JuliaLang/juliaup)
2. Navigate to `Wflow/` directory
3. Start Julia and enter package mode (`]`):
   ```julia
   pkg> activate .
   pkg> instantiate
   ```

---

## Code Organization

### Module Structure

The main module `Wflow` is defined in `Wflow/src/Wflow.jl` and imports all necessary dependencies. Key patterns:

1. **Using statements**: Imports are explicit and specify what is imported
2. **Mutable structs**: Used for model state (e.g., `Clock`)
3. **Immutable structs**: Used for parameters and configuration
4. **Type parameters**: Generic types used where appropriate (e.g., `Clock{T}`)

### Key Components

1. **Config System** (`config_*.jl`):
   - `Config`: Main configuration struct using PropertyDicts
   - Supports TOML-based configuration files
   - Nested configuration access with dot notation

2. **Model Types**:
   - `SbmModel`: Soil-based moisture model
   - `SbmGwfModel`: SBM with groundwater flow
   - `SedimentModel`: Sediment transport model

3. **Clock**: Time management system
   - Handles model time stepping
   - Supports different calendar types (via CFTime)
   - Manages iteration counting

4. **BMI Interface** (`bmi.jl`):
   - Implements Basic Model Interface standard
   - Allows coupling with other models
   - Key functions: `initialize`, `update`, `finalize`, `get_value`, `set_value`

### Data Flow

```
Config (TOML) → Model(config, type) → Initialize Components → Run Loop → Output (NetCDF)
```

---

## Development Workflow

### Making Changes

1. **Create a feature branch** from `master`
2. **Make changes** following the code style guidelines
3. **Run tests** to ensure nothing breaks
4. **Format code** using JuliaFormatter
5. **Commit changes** with clear commit messages
6. **Push and create a pull request**

### Running Tests

```bash
# Run all tests with coverage
pixi run test-wflow-cov

# Run CLI tests
pixi run test-wflow-cli

# Run server tests
pixi run test-wflow-server

# Run tests manually (from Wflow directory)
julia --project --eval 'using Pkg; Pkg.test()'
```

### Building Documentation

```bash
# Check Quarto setup
pixi run quarto-check

# Render documentation
pixi run quarto-render

# Preview documentation locally
pixi run quarto-preview
```

### Building Executables

```bash
# Build wflow CLI application
pixi run build-wflow-cli
```

---

## Testing Guidelines

### Test Structure

- Tests use **TestItemRunner** framework
- Each test file uses `@testitem` macro
- Tests are located in `Wflow/test/`
- Test data is downloaded separately (not in repo)

### Test Pattern Example

```julia
@testitem "Feature name" begin
    using Test
    using Wflow
    # Additional imports as needed

    # Test implementation
    @test condition
end
```

### Key Test Files

- `runtests.jl`: Main test runner
- `run.jl`: Model run tests (restart, state management)
- `run_sbm.jl`: SBM model integration tests
- `run_sbm_gwf.jl`: SBM+GWF model tests
- `run_sediment.jl`: Sediment model tests
- `io.jl`: I/O functionality tests
- `groundwater.jl`: Groundwater process tests
- `bmi.jl`: BMI interface tests

### Testing Configuration

Test configurations are TOML files in `Wflow/test/`:
- `sbm_config.toml`: Basic SBM configuration
- `sbm_gwf_config.toml`: SBM with groundwater
- `sediment_config.toml`: Sediment model configuration
- Various scenario-specific configs

---

## Code Style and Conventions

### Julia Formatter

Code formatting is enforced using **JuliaFormatter** with settings in `.JuliaFormatter.toml`:

```toml
whitespace_ops_in_indices = true
remove_extra_newlines = true
always_for_in = true
whitespace_typedefs = true
separate_kwargs_with_semicolon = true
```

Run formatter before committing:
```bash
# From Julia REPL in project root
using JuliaFormatter
format("Wflow/src")
format("Wflow/test")
```

### Naming Conventions

1. **No non-ASCII characters**: Variable names, structs, functions, and macros must use ASCII only
   - Exception: Built-in operators (∇, ∈, etc.) are allowed
   - Example: Use `theta` instead of `θ`

2. **Function names**: Use lowercase with underscores for word separation
   - Example: `update_boundary_conditions!`, `get_value`

3. **Type names**: Use CamelCase
   - Example: `SbmModel`, `Clock`, `NCReader`

4. **Constant names**: Use UPPERCASE with underscores
   - Example: `VERSION`, `CFDataset`

5. **Mutating functions**: End with `!`
   - Example: `run!`, `update!`, `advance!`

### Code Style Decisions

1. **Explicit over implicit**: Prefer explicit imports over `using Module`
2. **Type stability**: Strive for type-stable code for performance
3. **Meaningful names**: Use descriptive variable and function names
4. **Comments**: Document complex algorithms and non-obvious decisions
5. **Docstrings**: Document all public functions and types

### Common Patterns

**Using `@with_kw` for structs with defaults:**
```julia
@with_kw struct MyStruct
    param1::Float64 = 1.0
    param2::Int = 10
end
```

**Parallel loops with Polyester:**
```julia
@batch for i in 1:n
    # computation
end
```

**Configuration access:**
```julia
config.model.snow__flag
config.input.path_static
```

---

## Common Development Tasks

### Adding a New Process Component

1. Create a new file in appropriate subdirectory (e.g., `src/soil/new_process.jl`)
2. Define necessary structs (parameters, state, etc.)
3. Implement the process function
4. Add to the relevant model file (e.g., `sbm_model.jl`)
5. Update documentation
6. Add tests

### Modifying Configuration Options

1. Update config parsing in `config_structure.jl` or `config_init.jl`
2. Update the model initialization to use new config options
3. Update documentation in `docs/model_docs/model_settings.qmd`
4. Add tests with new configuration

### Adding New Model Output Variables

1. Define output variable in model initialization
2. Add to output writer configuration
3. Update output calls in the time loop
4. Document in parameter documentation

### Working with NetCDF Data

Wflow uses **NCDatasets.jl** for NetCDF I/O:

```julia
# Reading
dataset = NCDataset(path)
var = dataset["variable_name"][:]
close(dataset)

# Writing
ds = NCDataset(path, "c")  # create mode
defDim(ds, "time", length(times))
defVar(ds, "variable", Float64, ("time",))
ds["variable"][:] = data
close(ds)
```

---

## Key Architectural Patterns

### Model Initialization Pattern

```julia
function Model(config::Config, type::ModelType)
    # 1. Read input data
    static_path = input_path(config, config.input.path_static)
    dataset = NCDataset(static_path)

    # 2. Initialize reader and clock
    reader = NCReader(config)
    clock = Clock(config, reader)

    # 3. Set up components
    # ... component initialization

    # 4. Create and return model
    return Model(components...)
end
```

### Time Loop Pattern

```julia
function run!(model)
    while model.clock.iteration < model.config.time.niterations
        # 1. Read forcing data
        # 2. Update model components
        # 3. Write output
        # 4. Advance clock
        advance!(model.clock)
    end
end
```

### Component Update Pattern

Components typically have an `update!` or process-specific function:

```julia
function update_component!(component, forcing, dt)
    # Update component state based on forcing and timestep
    # Modify component fields in-place
end
```

### Multi-threading

Spatial loops often use `@batch` for parallelization:

```julia
@batch for i in 1:n
    # Computation on grid cell i
end
```

---

## Documentation

### Documentation System

- **Framework**: Quarto (quarto.org)
- **Format**: QMD (Quarto Markdown) files
- **Location**: `docs/` directory
- **Configuration**: `docs/_quarto.yml`

### Documentation Structure

1. **Getting Started**: Installation, examples, building models
2. **User Guide**: Running models, configuration, outputs
3. **Model Documentation**: Model concepts, parameters, processes
4. **Developments**: Developer guides, API reference

### Building Locally

```bash
# Preview with live reload
pixi run quarto-preview

# Render to HTML
pixi run quarto-render
```

### Writing Documentation

- Use QMD format with YAML frontmatter
- Include code examples where helpful
- Link to API documentation for functions
- Use mathematical notation with LaTeX where needed
- Include diagrams for complex concepts

---

## CI/CD Pipeline

### GitHub Actions Workflows

Located in `.github/workflows/`:

1. **CI.yml**: Main continuous integration
   - Runs on: push to master/v1, pull requests
   - Tests: Multiple OS (Ubuntu, Windows), Julia threads (1, 2)
   - Coverage: Uploads to Codecov

2. **CIWflowServer.yml**: Server component tests

3. **docs.yml**: Documentation building and deployment
   - Builds and deploys to GitHub Pages
   - Runs on push to master and pull requests

4. **pre-commit_check.yml**: Pre-commit hook validation

5. **update-sbom.yml**: Software Bill of Materials generation

6. **CompatHelper.yml**: Automated dependency updates

7. **TagBot.yml**: Automated GitHub releases

8. **julia-auto-update.yml**: Julia version updates

### Pre-commit Hooks

Configured in `.pre-commit-config.yaml`:

- Check for large files
- Check for merge conflicts
- Validate JSON, TOML, YAML
- Fix end-of-file issues
- Remove trailing whitespace

Install with: `pixi run install-pre-commit`

---

## Important Files and Their Purposes

### Configuration Files

| File | Purpose |
|------|---------|
| `pixi.toml` | Pixi environment and task definitions |
| `pixi.lock` | Locked Pixi dependencies |
| `Wflow/Project.toml` | Julia package dependencies and metadata |
| `Wflow/Manifest.toml` | Locked Julia dependencies |
| `.JuliaFormatter.toml` | Code formatting configuration |
| `.pre-commit-config.yaml` | Pre-commit hook configuration |
| `docs/_quarto.yml` | Documentation site configuration |

### Key Source Files

| File | Purpose |
|------|---------|
| `Wflow/src/Wflow.jl` | Main module definition, imports |
| `Wflow/src/sbm_model.jl` | SBM model initialization |
| `Wflow/src/sbm_gwf_model.jl` | SBM+GWF model initialization |
| `Wflow/src/config_*.jl` | Configuration parsing and handling |
| `Wflow/src/io.jl` | Input/output operations |
| `Wflow/src/bmi.jl` | Basic Model Interface |
| `Wflow/src/domain.jl` | Spatial domain definitions |
| `Wflow/src/network.jl` | Network topology and routing |

### Documentation Entry Points

| File | Purpose |
|------|---------|
| `README.md` | Repository overview and quick start |
| `docs/index.qmd` | Documentation home page |
| `docs/getting_started/install.qmd` | Installation instructions |
| `docs/developments/guide.qmd` | Developer guide |

---

## Tips for AI Assistants

### When Making Changes

1. **Read first**: Always read relevant files before making changes
2. **Follow patterns**: Match existing code style and patterns
3. **Test thoroughly**: Run tests after changes
4. **Update docs**: Keep documentation in sync with code changes
5. **Check types**: Ensure type stability for performance-critical code

### Common Pitfalls to Avoid

1. **Non-ASCII characters**: Don't use θ, α, etc. in code (use theta, alpha)
2. **Missing `!` on mutating functions**: Add `!` suffix to functions that modify arguments
3. **Inconsistent formatting**: Always format code with JuliaFormatter
4. **Breaking changes**: Be cautious with public API changes
5. **Missing tests**: Add tests for new functionality

### Understanding the Codebase

1. **Start with**: `Wflow/src/Wflow.jl` for overall structure
2. **Model initialization**: Look at `*_model.jl` files
3. **Process details**: Check subdirectories like `soil/`, `routing/`, etc.
4. **Configuration**: See `config_structure.jl` for available options
5. **Examples**: Test files show usage patterns

### Performance Considerations

1. **Type stability**: Julia performance depends on type-stable code
2. **Allocations**: Minimize allocations in hot loops
3. **Broadcasting**: Use `.` for element-wise operations
4. **Multi-threading**: Spatial loops can benefit from `@batch`
5. **NetCDF I/O**: Can be a bottleneck; read/write efficiently

### Getting Help

- **Documentation**: https://deltares.github.io/Wflow.jl/
- **Issues**: https://github.com/Deltares/Wflow.jl/issues
- **ColPrac Guide**: https://github.com/SciML/ColPrac (contribution guidelines)
- **Julia Docs**: https://docs.julialang.org/

---

## Collaborative Practices

Wflow.jl follows the [ColPrac guide for collaborative practices](https://github.com/SciML/ColPrac). Key points:

1. **Semantic versioning**: Follow SemVer for releases
2. **Breaking changes**: Deprecate before removing
3. **Pull requests**: All changes via PR, require review
4. **Issues**: Use issue templates for bug reports and feature requests
5. **Communication**: Be respectful and constructive

---

## Quick Reference

### Common Pixi Commands

```bash
pixi run install              # Install Julia and pre-commit
pixi run initialize-julia     # Set up Julia environment
pixi run download-test-data   # Download test data
pixi run test-wflow-cov       # Run tests with coverage
pixi run build-wflow-cli      # Build CLI executable
pixi run quarto-preview       # Preview documentation
```

### Julia Package Commands

```julia
# From Wflow/ directory
] activate .                  # Activate environment
] instantiate                 # Install dependencies
] test                        # Run tests
] update                      # Update dependencies
```

### Git Workflow

```bash
git checkout -b feature/my-feature
# Make changes
git add .
git commit -m "descriptive message"
git push origin feature/my-feature
# Create pull request on GitHub
```

---

**Last Updated**: 2025-11-18
**Wflow.jl Version**: 1.0.0-rc3
**Maintainer**: Deltares and contributors
