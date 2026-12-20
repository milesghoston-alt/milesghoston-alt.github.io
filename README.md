# The Standout - demo sites

Free website previews for small Sacramento-area businesses with no website.
A Moon Buff business.

- `seed_leads.py` writes `leads.csv` (57 verified leads, no website on their Yelp listing).
- `build_demos.py` turns each lead into `<slug>/index.html` plus `styles.css`.
- `gen_outreach.py` writes `outreach-ready.md` (top 15 emails).
- GitHub Actions runs all three on each push and publishes the demo folders at `https://milesghoston-alt.github.io/<slug>/`.

- Pay page (all Moon Buff offers): `pay.html` -> https://milesghoston-alt.github.io/pay.html
- Payment link status: `PAY-LINKS.md`

Rebuild locally: `python3 seed_leads.py && python3 build_demos.py --out . && python3 gen_outreach.py`

Moon Buff, 3476 Loggerhead Way, Sacramento, CA 95834. Reply STOP to opt out.
