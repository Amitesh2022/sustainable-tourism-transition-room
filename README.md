# Sustainable Tourism Transition Room

## One-sentence benefit

Helps destinations balance visitor growth, local benefits, skills and lower-impact travel.

## Live demo

[Watch the short product demo](docs/demo.webm).

## Screenshots

![Sustainable tourism workspace](docs/screenshot.png)

## Main features

- View destination transition plans and blockers.
- Search by destination, programme, owner or status.
- Add a new tourism plan.
- Move plans through review to approval.
- Show ownership and progress clearly.

## Technology used

Angular runs the browser experience. Java and Spring Boot provide the shared service and data.

## Installation instructions

Install Node.js 22 and Java 21. Run `npm ci`, then `npm start`. In another terminal, open `backend` and run `mvn spring-boot:run`.

## Commercial licensing/contact

For commercial use or collaboration, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

Destinations need tourism that supports residents, local businesses and the environment. Tourism offices, transport partners and hospitality groups use this product to coordinate transition plans.

## Key workflows

Review destination plans, find urgent work, add a plan, assign its owner and follow it to approval.

## Angular highlights

Angular provides fast updates, clear application sections and a stable server-rendered starting page. Automated checks confirm that the workspace loads correctly.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates tourism plans. It checks incoming information, returns clear errors, provides a health check and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks requests and keeps the shared plan list. Saved changes return immediately.

## Accessibility and responsive behaviour

The product uses keyboard-friendly controls, readable progress information and layouts that adapt to phones and larger screens.

## Verification commands

Run `npm test`, `npm run build`, and `mvn test package` inside `backend`.

## Structure

The `src/app` folder contains the Angular workspace. `backend` contains the Java service. `docs` contains the screenshot and demo.

## Tradeoffs

The sample keeps plans in memory. A production service would connect to destination data, booking trends and permanent reporting.

## Roadmap

Add visitor-flow maps, resident feedback, skills planning, transport indicators and destination reports.
