# A Change of Scenery: DnD Wiki

The campaign wiki at [dndwiki.site](https://dndwiki.site), built with [Quartz](https://quartz.jzhao.xyz) v4.

## Layout

```
content/
  index.md            Home page
  Campaign/           Session notes, overview, festival, and plot hooks
  Locations/          Regions and towns (Ashgrove, Danaus, Celesion)
  Characters/         Party, player characters, NPCs, and the Sins
  Equipment/          Magic items and gear
  Hidden/             Hidden notes
  Maps/               Map and location images
```

Links use the shortest form, for example `[[Roth]]`, so notes can move between folders without breaking links.

## Preview locally

```
npm ci
npx quartz build --serve
```

The site deploys to GitHub Pages on each push to `master` (see `.github/workflows/deploy.yaml`).

## Credits

Built on Quartz by Jacky Zhao (MIT). See `LICENSE.txt`.
