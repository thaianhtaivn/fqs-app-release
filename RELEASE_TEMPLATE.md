# Release Template

Use this template when creating a new release.

## Release Checklist

### Pre-Release
- [ ] All tests passing
- [ ] Documentation updated
- [ ] CHANGELOG.md updated with new version
- [ ] Version number bumped in all necessary files
- [ ] Release notes drafted
- [ ] Build artifacts generated for all platforms
- [ ] Security scan completed

### Release Artifacts
- [ ] Windows installer (.exe/.msi)
- [ ] macOS package (.dmg)
- [ ] Linux packages (.deb, .rpm, .AppImage)
- [ ] Source archive (.tar.gz)
- [ ] Checksums file (SHA256)
- [ ] Digital signatures (if applicable)

### Post-Release
- [ ] Git tag created (vX.Y.Z)
- [ ] Release published on GitHub
- [ ] Release notes published
- [ ] Download links verified
- [ ] Social media announcement
- [ ] Documentation site updated
- [ ] Update notifications sent

---

## Release Notes Template

```markdown
# FQS v[X.Y.Z] - [Release Name]

Released on [Date]

## 🎉 Highlights

[Brief overview of the most important changes]

## ✨ New Features

- Feature 1 description
- Feature 2 description

## 🐛 Bug Fixes

- Fix 1 description
- Fix 2 description

## 🔧 Improvements

- Improvement 1
- Improvement 2

## ⚠️ Breaking Changes

[If any breaking changes exist, list them here]

## 📦 Downloads

| Platform | Download | Size | SHA256 |
|----------|----------|------|--------|
| Windows 64-bit | [FQS-vX.Y.Z-win64.exe](link) | XXX MB | `hash` |
| macOS Universal | [FQS-vX.Y.Z-mac.dmg](link) | XXX MB | `hash` |
| Linux AppImage | [FQS-vX.Y.Z.AppImage](link) | XXX MB | `hash` |
| Debian/Ubuntu | [fqs_X.Y.Z_amd64.deb](link) | XXX MB | `hash` |

## 📋 System Requirements

- Windows 10 or later
- macOS 10.14 or later
- Linux: Ubuntu 18.04+, Fedora 30+, or equivalent

## 🔄 Upgrade Instructions

[Specific instructions for upgrading from previous versions]

## 🐛 Known Issues

- Issue 1 and workaround
- Issue 2 and workaround

## 📚 Documentation

- [Installation Guide](INSTALLATION.md)
- [User Manual](link)
- [API Documentation](link)

## 💬 Feedback

We'd love to hear from you! Please report issues or provide feedback through:
- [GitHub Issues](../../issues)
- Email: support@fqs.example.com

---

**Full Changelog**: https://github.com/username/fqs-app-release/compare/vX.Y.Z-1...vX.Y.Z
```

---

## Version Numbering

Follow Semantic Versioning (SemVer):

- **MAJOR** (X.0.0): Incompatible API changes
- **MINOR** (0.X.0): New functionality, backwards compatible
- **PATCH** (0.0.X): Backwards compatible bug fixes

### Pre-release versions:
- Alpha: `X.Y.Z-alpha.N`
- Beta: `X.Y.Z-beta.N`
- Release Candidate: `X.Y.Z-rc.N`

---

## Creating a Release

1. **Update version numbers** in all relevant files
2. **Update CHANGELOG.md** with changes for this version
3. **Create builds** for all platforms
4. **Test each build** thoroughly
5. **Generate checksums**:
   ```bash
   sha256sum FQS-* > checksums.txt
   ```
6. **Create git tag**:
   ```bash
   git tag -a vX.Y.Z -m "Release version X.Y.Z"
   git push origin vX.Y.Z
   ```
7. **Create GitHub release** using the web interface or CLI
8. **Upload all artifacts** to the release
9. **Publish release notes**
10. **Announce the release**

---

## Release File Naming Convention

- Windows: `FQS-vX.Y.Z-win64.exe`
- macOS: `FQS-vX.Y.Z-mac.dmg`
- Linux AppImage: `FQS-vX.Y.Z-x86_64.AppImage`
- Debian: `fqs_X.Y.Z_amd64.deb`
- RPM: `fqs-X.Y.Z-1.x86_64.rpm`
- Source: `fqs-X.Y.Z-source.tar.gz`

