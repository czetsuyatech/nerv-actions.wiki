# 🚀 Getting Started

## Prerequisites

* Java 17+
* Maven
* GitHub Actions enabled

---

## 1. Add Workflow

```yaml
jobs:
  cd:
    uses: czetsuyatech/nerv-actions/.github/workflows/cd.yml@main
    with:
      javaVersion: '25'
    secrets:
      githubAppId: ${{ secrets.NERV_RELEASE_APP_ID }}
      githubAppPrivateKey: ${{ secrets.NERV_RELEASE_APP_PRIVATE_KEY }}
      githubToken: ${{ secrets.GH_PKG_TOKEN }}
```

---

## 2. Configure Secrets

Required secrets:

* `NERV_RELEASE_APP_ID`
* `NERV_RELEASE_APP_PRIVATE_KEY`
* `GH_PKG_TOKEN`

---

## 3. Push to main

Once pushed, the workflow will:

* Analyze commits
* Determine version
* Build and test
* Publish artifacts
* Create a GitHub release

---

## ✅ Expected Result

* Version tag created (e.g. `1.0.0`)
* GitHub Release published
* Maven artifacts uploaded
