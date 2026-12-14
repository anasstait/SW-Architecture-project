# PetPortal UI prototype (CSE4203 Milestone 3, team ASA)

A clickable UI prototype of the Pet Adoption & Shelter Management Portal. It has no backend: every pet, shelter, person and record is sample data, and nothing is saved to a server.

## Run it

Open `index.html` in a browser (double-click it). An internet connection is needed for the pet photos and the OpenStreetMap tiles.

To serve it instead: `npx serve .` and open the address it prints.

## Demo roles

There is no login screen. Use **Signed in as** in the top bar to switch role:

| Role | What you can do |
|---|---|
| Adopter (public) | Browse and filter pets, apply to adopt, send an SOS report |
| Shelter staff | Everything above, plus add or hide species fields |
| Vet | Everything above, plus read and add medical records |

You can also set the role in the link: `index.html#/medical/nour?role=vet`.

## Screens

| Link | Use case | Service it stands for (M2) |
|---|---|---|
| `#/pets` | Browse and filter adoptable pets | Adoption & Core |
| `#/pet/nour` | Pet profile and adoption application | Adoption & Core |
| `#/staff/fields` | Staff add a species field (QAS-1) | Adoption & Core |
| `#/medical/nour` | Medical records, 403 for non-vets (QAS-3) | Medical Records |
| `#/sos` | Emergency report with a map pin (QAS-5) | Rescue & Geo |

## Tests

```
node tests/ui-smoke.mjs
```

Needs Node 22+ and Edge or Chrome (set `BROWSER=<path>` if it is not found). It opens the prototype headless and checks 16 steps across all five screens.

## Files

- `index.html`, `styles.css`, `app.js`: the prototype
- `tests/ui-smoke.mjs`: the UI test
- `shots/`: screenshots used in the Milestone 3/4 report
- `assets/fonts/`: Public Sans (SIL Open Font License)

Photos load from the Dog CEO API (images.dog.ceo) and The Cat API (cdn2.thecatapi.com); map tiles come from OpenStreetMap.
