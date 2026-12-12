# MegaLinter Custom Flavor: All

![version](https://ghcr-badge.egpl.dev/liblaf/megalinter-custom-flavor-all/megalinter-custom-flavor/latest_tag)
![image size](https://ghcr-badge.egpl.dev/liblaf/megalinter-custom-flavor-all/megalinter-custom-flavor/size)

This custom MegaLinter aims to have an optimized Docker image size.

It is built from official MegaLinter images, but is maintained on [liblaf/megalinter-custom-flavor-all](https://github.com/liblaf/megalinter-custom-flavor-all) by liblaf

## Embedded linters

- [ACTION_ACTIONLINT](https://megalinter.io/latest/descriptors/action_actionlint/)
- [ACTION_ZIZMOR](https://megalinter.io/latest/descriptors/action_zizmor/)
- [BASH_SHELLCHECK](https://megalinter.io/latest/descriptors/bash_shellcheck/)
- [BASH_SHFMT](https://megalinter.io/latest/descriptors/bash_shfmt/)
- [COPYPASTE_JSCPD](https://megalinter.io/latest/descriptors/copypaste_jscpd/)
- [CPP_CLANG_FORMAT](https://megalinter.io/latest/descriptors/cpp_clang_format/)
- [CPP_CPPCHECK](https://megalinter.io/latest/descriptors/cpp_cppcheck/)
- [CPP_CPPLINT](https://megalinter.io/latest/descriptors/cpp_cpplint/)
- [CSS_BIOME](https://megalinter.io/latest/descriptors/css_biome/)
- [C_CLANG_FORMAT](https://megalinter.io/latest/descriptors/c_clang_format/)
- [C_CPPCHECK](https://megalinter.io/latest/descriptors/c_cppcheck/)
- [C_CPPLINT](https://megalinter.io/latest/descriptors/c_cpplint/)
- [EDITORCONFIG_EDITORCONFIG_CHECKER](https://megalinter.io/latest/descriptors/editorconfig_editorconfig_checker/)
- [ENV_DOTENV_LINTER](https://megalinter.io/latest/descriptors/env_dotenv_linter/)
- [GO_GOLANGCI_LINT](https://megalinter.io/latest/descriptors/go_golangci_lint/)
- [JAVASCRIPT_BIOME](https://megalinter.io/latest/descriptors/javascript_biome/)
- [JSON_JSONLINT](https://megalinter.io/latest/descriptors/json_jsonlint/)
- [JSON_NPM_PACKAGE_JSON_LINT](https://megalinter.io/latest/descriptors/json_npm_package_json_lint/)
- [JSON_PRETTIER](https://megalinter.io/latest/descriptors/json_prettier/)
- [JSON_V8R](https://megalinter.io/latest/descriptors/json_v8r/)
- [JSX_BIOME](https://megalinter.io/latest/descriptors/jsx_biome/)
- [LATEX_CHKTEX](https://megalinter.io/latest/descriptors/latex_chktex/)
- [LUA_LUACHECK](https://megalinter.io/latest/descriptors/lua_luacheck/)
- [LUA_STYLUA](https://megalinter.io/latest/descriptors/lua_stylua/)
- [MARKDOWN_RUMDL](https://megalinter.io/latest/descriptors/markdown_rumdl/)
- [PYTHON_RUFF](https://megalinter.io/latest/descriptors/python_ruff/)
- [PYTHON_RUFF_FORMAT](https://megalinter.io/latest/descriptors/python_ruff_format/)
- [REPOSITORY_GIT_DIFF](https://megalinter.io/latest/descriptors/repository_git_diff/)
- [SPELL_CSPELL](https://megalinter.io/latest/descriptors/spell_cspell/)
- [TSX_BIOME](https://megalinter.io/latest/descriptors/tsx_biome/)
- [TYPESCRIPT_BIOME](https://megalinter.io/latest/descriptors/typescript_biome/)
- [XML_XMLLINT](https://megalinter.io/latest/descriptors/xml_xmllint/)
- [YAML_PRETTIER](https://megalinter.io/latest/descriptors/yaml_prettier/)
- [YAML_V8R](https://megalinter.io/latest/descriptors/yaml_v8r/)
- [YAML_YAMLLINT](https://megalinter.io/latest/descriptors/yaml_yamllint/)

## How to use the custom flavor

Follow [MegaLinter installation guide](https://megalinter.io/latest/install-assisted/), and replace related elements in the workflow.

- **GitHub Action**: On MegaLinter step in `.github/workflows/mega-linter.yml`, define `uses: liblaf/megalinter-custom-flavor-all@main`
- **Docker image**: Replace official MegaLinter image with `ghcr.io/liblaf/megalinter-custom-flavor-all/megalinter-custom-flavor:latest`

## How the flavor is generated and updated

This custom flavor is automatically kept up to date with MegaLinter releases:

1. **Automatic version sync**: The `check-new-megalinter-version` workflow runs daily, checks for new MegaLinter releases, and automatically creates matching releases in this repository.

2. **Automated builds**: Each release triggers the `megalinter-custom-flavor-builder` workflow, which:
   - Builds a Docker image with only the selected linters
   - Publishes to GitHub Container Registry (ghcr.io)
   - Optionally publishes to Docker Hub (if credentials are configured)

3. **Available image tags**:
   - Release tags (e.g., `v9.0.0`): Built from MegaLinter releases
   - `beta` tag: Built from non-main branch pushes for testing
   - `latest` tag: Points to the most recent release

## Configuration requirements

### Optional: Personal Access Token (use with care)

> **Security warning**: Using a Personal Access Token (PAT) is **not recommended**. Open-source projects have been heavily targeted by supply-chain attacks in recent months, and a leaked or compromised PAT can give attackers broad write access to your repository — better safe than sorry!
> If you do not need fully automatic daily version sync, you can skip the PAT entirely and trigger the `check-new-megalinter-version` workflow manually whenever you want to upgrade.

If you decide automatic daily releases are worth the trade-off, configure a `PAT_TOKEN` secret as a **repository-scoped fine-grained token** with:

- **Repository access**: Only select repositories (select this repository)
- **Repository permissions**:
  - Contents: Read and write
  - Actions: Read and write

Rotate the token regularly.

See the [Custom Flavors documentation](https://megalinter.io/beta/custom-flavors/) for detailed setup instructions.

### Optional: Docker Hub publishing

To publish to Docker Hub in addition to ghcr.io, configure:

- `DOCKERHUB_REPO` variable (e.g., your Docker Hub username)
- `DOCKERHUB_USERNAME` secret
- `DOCKERHUB_PASSWORD` secret

## How to generate the flavor manually

If you need to manually trigger a build:

1. **Create a GitHub release**: Creates a versioned build matching the tag name (e.g., `v9.0.0`)
2. **Push to any branch** (except main): Builds a `beta` tagged image for testing
3. **Manually run the workflow**: Go to Actions > Build & Push MegaLinter Custom Flavor > Run workflow

See [full Custom Flavors documentation](https://megalinter.io/beta/custom-flavors/).

## License

A MegaLinter custom flavor is still MegaLinter: this repository and the Docker image it publishes are covered by the [AGPL-3.0 license](https://github.com/oxsecurity/megalinter/blob/main/LICENSE).

The published image is built from the official MegaLinter image and bundles MegaLinter, whose source is available at [oxsecurity/megalinter](https://github.com/oxsecurity/megalinter).

[![MegaLinter is provided by OX Security](https://raw.githubusercontent.com/oxsecurity/megalinter/main/docs/assets/images/ox-banner.png)](https://www.ox.security/?ref=megalinter)
