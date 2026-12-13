# What to set aside for your equipment

A free, single-file calculator for a one-person business: list the equipment you cannot run without, what each piece costs to replace, how long it lasts and how old it is now, and get the amount to put aside each month.

- Add and remove items on a phone; the list is kept in your browser, so a refresh does not lose it.
- Every row shows when the item needs replacing and the sum behind its monthly figure.
- The schedule prints, saves as a PDF, or copies as plain text, so the answer leaves the page with you.

No signup, no email, no cookies, no analytics, no backend. The page is one HTML file with no external requests.

## How the sum works

Each item's replacement cost is divided by the months it has left, and the rows are added:

    monthly = cost / ((life - age) * 12)

An item already past its life has nothing left to spread, so its cost is shown as needed now rather than as a monthly figure. The page also shows what the same kit costs once everything has been replaced once, which is `cost / (life * 12)`, so you can see what the fund settles down to.

Cost divided by full life is the simpler formula, and it is right for something you buy new today. It is wrong for equipment you already own: a 22,000 van four years into an eight-year life needs replacing in four years, not eight, so the simple version puts aside half of what the replacement actually asks for.

## Run it

Open `index.html`. That is the whole thing.

Live at https://coldstartkits.github.io/replacement-fund/

MIT licensed.
