# Deployment and EXE Packaging Guide

## Summary

This workspace now includes a Vercel-ready static web entry at root:

- `index.html`
- `vercel.json`
- `.vercelignore`

The OfficeCLI native build remains in `OfficeCLI/` using .NET (`net10.0`) and is already configured for self-contained single-file publish in:

- `OfficeCLI/src/officecli/officecli.csproj`
- `OfficeCLI/.github/workflows/build.yml`

## 1. Deploy on Vercel

### Prerequisites

- Node.js >= 18
- A valid Vercel account/token

### Commands

```bash
cd /workspaces/OFFICE-CLI
npx vercel --version
npx vercel login
npx vercel --prod --yes
```

If using token-based auth:

```bash
export VERCEL_TOKEN="<your-token>"
npx vercel --prod --yes --token "$VERCEL_TOKEN"
```

### What is deployed

- Root `index.html` is served for all routes via rewrite in `vercel.json`.
- Security headers are set in `vercel.json`.
- Heavy local build artifacts are excluded via `.vercelignore`.

### Validate after deploy

1. Open returned production URL in browser.
2. Verify page loads without blank screen.
3. Verify no JavaScript errors in browser console.
4. Verify responsive rendering on mobile width.
5. Verify action button works (Copy Quick Start).

## 2. Build Windows EXE

### Local build (Windows/Linux/macOS with .NET SDK 10)

```bash
cd /workspaces/OFFICE-CLI/OfficeCLI
dotnet restore src/officecli/officecli.csproj
dotnet publish src/officecli/officecli.csproj \
  -c Release \
  -r win-x64 \
  -o publish/win-x64 \
  --self-contained true \
  --nologo
```

Expected output binary:

- `OfficeCLI/publish/win-x64/officecli.exe`

### Validate EXE on Windows

```powershell
.\publish\win-x64\officecli.exe --version
.\publish\win-x64\officecli.exe create smoke.docx
.\publish\win-x64\officecli.exe add smoke.docx /body --type paragraph --prop text="Hello"
.\publish\win-x64\officecli.exe get smoke.docx /body/p[1]
.\publish\win-x64\officecli.exe close smoke.docx
```

## 3. CI-based cross-platform packaging (recommended)

Use the existing workflow:

- `OfficeCLI/.github/workflows/build.yml`

It already publishes artifacts for:

- `win-x64` (`officecli-win-x64.exe`)
- `win-arm64` (`officecli-win-arm64.exe`)
- `linux-x64`, `linux-arm64`, `linux-musl-*`
- `osx-arm64`, `osx-x64`

Trigger:

- Push a version tag like `v1.0.999`, or
- Run workflow manually (`workflow_dispatch`).

## 4. Notes about this execution environment

During this coding session:

- Vercel deploy command reached CLI successfully but failed with invalid token.
- `dotnet publish -r win-x64` was repeatedly auto-cancelled by the remote execution harness before completion, so EXE generation could not be completed inside this container session.

The project configuration itself supports both objectives; run the commands above with valid Vercel auth and a non-interrupted build runner to complete end-to-end.
