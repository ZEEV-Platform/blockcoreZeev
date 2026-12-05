# Release Process

This document describes the release process for ZEEV.

## Version Numbering

ZEEV follows [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH
```

- **MAJOR** — Breaking changes
- **MINOR** — New features (backward compatible)
- **PATCH** — Bug fixes (backward compatible)

Pre-release versions use suffixes:
- `2.0.0-alpha.1` — Alpha release
- `2.0.0-beta.1` — Beta release
- `2.0.0-rc.1` — Release candidate
- `2.0.0` — Final release

## Release Workflow

### 1. Preparation

#### Create Release Branch

```bash
git checkout -b release/2.0.0
```

#### Update Version

Edit `src/Directory.Build.props`:

```xml
<Version>2.0.0</Version>
```

#### Update CHANGELOG

Update `CHANGELOG.md` with all changes since the last release:

```markdown
## (2026-12-05)

* New feature description
* Bug fix description
* Breaking change description
```

#### Commit Changes

```bash
git add .
git commit -m "Bump version to 2.0.0"
```

### 2. Testing

#### Run Full Test Suite

```bash
cd src
dotnet test --configuration Release
```

#### Manual Testing

- [ ] Sync mainnet from genesis
- [ ] Sync testnet from genesis
- [ ] Create and broadcast transactions
- [ ] Mine blocks
- [ ] Test wallet operations
- [ ] Verify API endpoints
- [ ] Test RPC commands

### 3. Build Release

#### Build for All Platforms

```bash
# Windows
dotnet publish src/Node/Blockcore.Node/Blockcore.Node.csproj \
  -c Release -r win-x64 --self-contained

# Linux
dotnet publish src/Node/Blockcore.Node/Blockcore.Node.csproj \
  -c Release -r linux-x64 --self-contained

# macOS
dotnet publish src/Node/Blockcore.Node/Blockcore.Node.csproj \
  -c Release -r osx-x64 --self-contained
```

#### Create NuGet Packages

```bash
dotnet pack src/Blockcore.sln --configuration Release
```

### 4. Create Release

#### Tag the Release

```bash
git tag -a v2.0.0 -m "Release 2.0.0"
git push origin v2.0.0
```

#### Create GitHub Release

1. Go to GitHub → Releases → Draft a new release
2. Select the tag
3. Set title: `ZEEV v2.0.0`
4. Copy CHANGELOG content to description
5. Upload build artifacts:
   - `ZEEV-2.0.0-win-x64.zip`
   - `ZEEV-2.0.0-linux-x64.tar.gz`
   - `ZEEV-2.0.0-osx-x64.tar.gz`
   - NuGet packages (`.nupkg`)
6. Check "Pre-release" if applicable
7. Publish release

### 5. Publish Packages

#### NuGet

```bash
dotnet nuget push **/*.nupkg \
  --api-key YOUR_API_KEY \
  --source https://api.nuget.org/v3/index.json
```

### 6. Post-Release

#### Merge Release Branch

```bash
git checkout master
git merge release/2.0.0
git push origin master
```

#### Announce Release

- Update website
- Post on social media
- Notify community channels

## Hotfix Process

For critical bugs in a released version:

### 1. Create Hotfix Branch

```bash
git checkout -b hotfix/2.0.1 v2.0.0
```

### 2. Fix the Bug

```bash
# Make fixes
git add .
git commit -m "Fix critical bug description"
```

### 3. Update Version

```xml
<Version>2.0.1</Version>
```

### 4. Follow Release Process

Follow the same steps as a regular release, but:
- Bump PATCH version only
- Focus testing on the fix
- Expedite the process

## Pre-Release Versions

### Alpha

- Early development builds
- May be unstable
- Feature incomplete
- For internal testing

### Beta

- Feature complete
- May have known bugs
- For external testing
- Collect feedback

### Release Candidate (RC)

- No known critical bugs
- Ready for release if no issues found
- Final testing phase

## Automated Releases

GitHub Actions can automate parts of the release process:

### Build Workflow (`.github/workflows/build.yml`)

Triggered on push to `master`:
- Builds the project
- Runs tests
- Creates artifacts

### Release Workflow (`.github/workflows/release.yml`)

Triggered on release publish:
- Builds release packages
- Publishes to NuGet

### Pre-Release Workflow (`.github/workflows/publish-pre-release.yml`)

Triggered on push to `develop`/`preview`:
- Creates pre-release packages
- Publishes with timestamp version

## Checklist

### Before Release

- [ ] All tests pass
- [ ] CHANGELOG updated
- [ ] Version bumped
- [ ] Documentation updated
- [ ] Manual testing completed
- [ ] Performance testing completed
- [ ] Security review completed (if applicable)

### During Release

- [ ] Release branch created
- [ ] Tag created
- [ ] GitHub release created
- [ ] Artifacts uploaded
- [ ] NuGet packages published

### After Release

- [ ] Release branch merged to master
- [ ] Announcement published
- [ ] Community notified
- [ ] Issues monitored

## Rollback Procedure

If a critical issue is discovered after release:

### 1. Identify the Issue

Determine if the issue requires:
- A hotfix (new patch version)
- A rollback to previous version

### 2. Rollback (if necessary)

```bash
# Tag the previous version
git checkout v1.9.0
git tag -a v1.9.1-rollback -m "Rollback to 1.9.0 due to critical issue"
```

### 3. Communicate

- Update release notes
- Notify users
- Provide migration instructions

## Related Documentation

- [Contributing](./contributing.md) — How to contribute
- [Getting Started](./getting-started.md) — Build instructions
