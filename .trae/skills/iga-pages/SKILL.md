---
name: "iga-pages"
description: "Deploys web applications to IGA Pages (Volcengine). Invoke when user asks to deploy to IGA Pages or wants to publish their app online."
---

# IGA Pages Deployment

Deploy web applications to IGA Pages, a Volcengine-powered static hosting platform with global CDN acceleration.

## Prerequisites

1. IGA Pages CLI installed: `npm install -g @iga-pages/cli`
2. Volcengine account logged in: `iga login`

## Deployment Commands

### Deploy current project (interactive)
```bash
iga pages deploy
```

### Deploy with project name
```bash
iga pages deploy --name <project-name>
```

### Check deployment status
```bash
iga pages list
```

### View project in console
```bash
iga pages open
```

## Workflow

1. **Check login status**: `iga whoami`
2. **Deploy**: `iga pages deploy --name <project-name>`
3. **Get preview URL** from output
4. **Update**: Modify code → run deploy again

## Use Skill Triggers

- "部署到 IGA Pages"
- "Deploy to IGA Pages"
- "发布到 IGA Pages"
- "部署这个应用"