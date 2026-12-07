# HEAL Volunteer Partner Directory

A searchable directory of the Center for the Common Good's volunteer partners (395 organizations, including the 36 HEAL healthcare partners) for University of St. Thomas students.

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles, filters and search. |
| `partners.json` | The list of organizations the page reads: name, type, website, email, phone, city and ZIP. |

## How to update the list

Edit `partners.json` (or ask Claude to regenerate it), commit, and the page picks up the change the next time it is published. No build step is needed.

## Viewing it

The page loads `partners.json` from the same folder, so open it through a web host (for example GitHub Pages or Vercel) rather than double-clicking the file on your computer.

## Data sources

- Center for the Common Good healthcare volunteer list (2026) and CCG volunteer partner list
- Contacts copied from each organization's own website, December 2026
- City, ZIP and street addresses from the Samaky nonprofit database (IRS exempt-organization records)
