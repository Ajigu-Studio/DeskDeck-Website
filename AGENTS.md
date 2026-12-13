# DeskDeck Website Agent Guide

## Project Scope

This is the DeskDeck website, separate from the app checkout. Use the [README](README.md) for local development and the download contract.

## Required Constraints

- Preserve the published download contract and product links. Deployment and changes to remote artifacts require explicit authorization.
- Keep private environment values out of commits and logs.

## Verification

- Run `npm run lint` for app changes and `npm run build` for route, runtime, or delivery changes. Validate the affected page in a local preview for UI changes.

## Read for This Task

- Download metadata, links or delivery → the download contract in the README.
- Frontend layout → inspect the affected route and shared components before changing presentation.

## Git 分支与推送 / Git branches and pushes

- 日常开发默认在 `dev`；开始前核对当前分支及远端状态。用 Jujutsu 时，使用 `dev` 书签及该项目既有的 JJ 同步流程。
- 日常改动通过项目要求的检查后，仅提交本任务范围内的文件，默认推送到项目自有远端的 `dev`，无需逐次确认；不推其他人的改动、不强推。
- `main`（尚用 `master` 的项目则为 `master`）是正式发布分支。到正式打包或发布时，才由用户决定是否将对应版本合入并推送；打包请求本身不等于推送、部署或发布授权。保留现有 CI、签名、发布和上游边界。
