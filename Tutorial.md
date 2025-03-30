## Getting started

This tutorial assumes you've have experience using npm and UI frameworks like React. This project uses [SvelteKit](https://svelte.dev/docs/kit/introduction), but it really isn't that difficult to get into, and easier if you only want to edit the displayed data (character name, bio, stats, etc.) and not the layout.

## Perquisites 
Node v20^, Node Package Manager

## Stack
SveleteKit 2, Svelte 4, TypeScript, SCSS.

## Get the repository

- [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) or [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) the repo.  
- Open in your favourite code editor.

## Developing

Once you've installed dependencies with `npm install`, start a development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

### Data
Non-layout data are stored in these files. Open them and start editing to make this template all about your character.

```[root directory]/src/lib/components/
└── Data/
    ├── Biography.svelte
    ├── CharacterInfo.ts 
    ├── FeaturesData.ts
    ├── GalleryData.ts
    ├── InventoryData.ts
    ├── RelationData.ts
    ├── SkillsData.ts 
    ├── StatsData.ts
    ├── SummaryData.ts
    └── Weapons.ts
```


## Building

### GitHub Pages
- If your repo is public, by default, the [Deploy to GitHub Pages](https://github.com/bloodpraxis/rogue-trader-character-sheet/actions/workflows/deploy.yml) action should run every time you make a commit and pushed to the `main` branch. No further action required.

You can then view your deployed site at `[yourusername].github.io/[thisrepositoryname]`. 

- If you don't want every single commit to be automatically deployed to GitHub Pages, [disable the workflow](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow#disabling-a-workflow) above^, and instead use [Manual Build and Deploy](https://github.com/bloodpraxis/rogue-trader-character-sheet/actions/workflows/build.yml) by clicking the "Run Workflow" button.

- If you have not commit and pushed to the `main` branch, yet still wants to deploy to GitHub Pages, use:
```bash
npm run build-deploy
```
## Neocities and other static site hosting platforms

1. Determine the subdirectory that the build will be on

For example: You want it to be on the `/my-rogue-trader-character` subdirectory of your website. 

`yourwebsite.domain.com/my-rogue-trader-character` <- like this

Open `svelte.config.js`

Change paths.base value to the your desired subdirectory.

```typescript
paths: {
	base: "\my-rogue-trader-character",
}
```

2. Run build:

```bash
npm run build
```

You can preview the production build with `npm run preview`. 

3. Upload

Depends on your hosting service of choosing, the instructions might be different. 

For Neocities:

  1. Create a folder using the name of the subdirectory that you've specified in `paths.base` in step 1 on Neocities' file manager.

  2. Open that folder and upload the build output found in `[root directory]\build`
 
  3. Profit.
