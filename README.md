> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# New Macau Mark Six Prediction System V4.1 | Direct Import Edition

This ZIP has been fixed so that the project files sit directly in the root directory.

After extracting it, you should see the following directly:

```text
app/
package.json
next.config.js
README.md
```

Do not upload the outer folder as an extra nested layer again.

## Features
- Latest 100 draw results for New Macau Mark Six
- Up to 160 draws of backtest context
- 9 zodiac signs and 10 optimized formulas
- Head numbers and 10 optimized formulas
- Tail numbers and 10 optimized formulas
- Rolling backtests over 20 / 30 / 50 / 100 draws
- Plans automatically freeze before the next draw
- After the draw, hit / miss is fixed
- If there is no frozen record in the history, backfill once using the data before that draw and then permanently lock it

## API
- Latest draw: macaumarksix.com/api/macaujc2.com
- Annual history: history.macaumarksix.com/history/macaujc2/y/{year}
- Backup by period number: history.macaumarksix.com/history/macaujc2/expect/{expect}

## GitHub Upload
Extract this ZIP and upload everything inside it to the repository root directory.

## Vercel
Framework Preset: Next.js
Root Directory: leave blank / root directory
Build Command: default
Install Command: default

After the deployment succeeds, first visit:
`/api/history`

Confirm that it returns:
`"ok": true`

## Freeze Notes
Freezing uses browser localStorage.
Refreshing in the same browser or opening it the next day will not change it.
Clearing site data / switching browsers / switching computers will lose the local freeze record.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
