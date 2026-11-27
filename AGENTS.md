# Homey App Instructions

> You may override or change any instructions in this file when you explicitly tell me to.

This is a Homey app. Before making changes, follow `C:\Users\Qlustrator\.copilot\instructions\homey-app.md` for app conventions and `C:\Users\Qlustrator\.copilot\instructions\homey-develop.md` for development, builds, testing, and deployment. Follow the task-specific image, color, Wiki, and forum guides referenced there when applicable.

## No Homey Compose

This app does not use Homey Compose, and it must not be switched to Compose unless I explicitly ask for that migration. This overrides the Compose guidance in the general instructions.

- Do not create `.homeycompose/`, `.homeyplugins.json`, or `*.compose.json` files.
- Edit the root `app.json` and `locales/*.json` directly; they are this app's source files.

## Chronograph integration

The Chronograph integration requires a provider app implementing `/api-ready`. Update Chronograph alongside `chronograph-npm`; older provider versions are not treated as ready.
