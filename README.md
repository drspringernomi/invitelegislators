# Invite your legislators to see personalized learning

A one-page website for Michigan superintendents. Pick your school district to see the state senators and representatives who serve it, then fill in a few blanks to write each of them an invitation to visit your schools and see personalized learning at work. The site was built for districts in the [MiCoOp](https://mi-coop.com) network.

## Files

| File | What it is |
|---|---|
| `index.html` | The website: district picker, legislator list and letter generator |
| `data.js` | The data: 148 legislators and 540 school districts with their House and Senate districts |
| `school_district_legislators.csv` | The same district-to-legislator match as a spreadsheet, for reference |

## Put it on GitHub Pages

1. Sign in at github.com and click **New repository**. Give it a name, for example `invite-legislators`, set it to **Public**, and click **Create repository**.
2. On the new repository's page, click **uploading an existing file**. Drag in `index.html`, `data.js`, `README.md` and `school_district_legislators.csv`, then click **Commit changes**.
3. Go to **Settings** > **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
4. After a minute or two, your site will be live at `https://YOUR-USERNAME.github.io/invite-legislators/`. The Pages settings screen shows the exact link.

## How the district match works

- **School districts:** U.S. Census Bureau TIGER/Line 2026 boundaries. This covers 513 K–12 districts and 27 small township districts. Charter schools (public school academies) have no boundaries, so they aren't listed.
- **Legislative districts:** TIGER/Line 2026 Michigan House and Senate districts. These are the lines used in the November 2026 election, including the 2024 court-ordered Detroit-area redraws.
- **Weighting:** each populated 2020 census block is placed in a school district and a House and Senate district. A legislator is listed when their district includes at least 100 of the school district's residents. The district always keeps its largest House and Senate member, even if fewer.
- **Counties:** a district appears under every county holding at least 5% of its residents.

## Email addresses

Addresses come from `Michigan_Legislature_2027_Members.xlsx`. New members get official addresses after they take office in January 2027, so many addresses are best guesses. The site labels those "Estimated", shows a notice above the list and a warning on the letter, and shows an alternate to try when the spreadsheet has one. Check the addresses against [house.mi.gov](https://www.house.mi.gov) and [senate.michigan.gov](https://senate.michigan.gov) after January 1. Then update `data.js`: each legislator is one line with an `"email"` field you can edit directly on GitHub (open the file and click the pencil icon).

## Privacy

The site has no server and sends nothing anywhere. A superintendent's name, contact details and letter text are saved only in their own browser, so the form is filled in next time. No student information is collected or stored.
