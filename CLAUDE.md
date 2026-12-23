# m.ichae.la

Michaela's personal website. The domain read without its dots is her name.
It will become a portfolio of things she has made or worked on. For now it is a short introduction and links.

## Current state: version 1

The whole site is `index.html`. There is no build step, no dependencies and no tests.
To preview it, open the file in a browser.

## Rules for version 1

- Raw HTML only. No CSS, no `style` attributes, no JavaScript, no frameworks, no packages.
- The look is web brutalism: the browser's own defaults are the design. The more raw, the better.
- No `<hr>`. They looked too heavy.
- Choose elements for their meaning, never for how they look.
- If a request seems to need CSS, JavaScript or a dependency, ask first.

## Content

- Write in the first person, in short plain sentences, with British spelling.
- Do not invent facts, dates, handles or links. If something is missing, ask.
- The site is public. Do not add personal or work details Michaela has not asked to publish.
- There is no projects section yet. Don't add one until Michaela has chosen what to share.

## Working here

- Propose a direction and wait for a yes before a redesign, a new page or a structural change. Small requested edits can go straight in.
- Keep changes small. Do not add files or tooling that nobody asked for.
- Do not commit, push or publish unless asked.
- After editing, check that tags are closed, links work and no `TODO` is left before publishing.
- When a rule or fact in this file stops being true, update it in the same change.

## Plan

`PLAN.md` holds the versions, what is left to do and what is still undecided.
Read it before starting a new version. Do not build ahead of it, and tick items off as they are finished.

An earlier React, Vite and Three.js starter is saved at the git tag `3d-starter`.
Its `src/components/3D/DataCube.tsx` is a volume renderer that imports a shader, a store
and packages that were never in this repo, so it does not build as it is.
See it with `git show 3d-starter:src/components/3D/DataCube.tsx`.
