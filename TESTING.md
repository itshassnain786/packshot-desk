# Five-minute field test

Open the portable editor in a current desktop browser. If using the repository download, extract it and open docs/index.html. No GitHub account is needed to run the app.

| Try | Expected result |
| --- | --- |
| Export the default samples | The ZIP contains three square JPGs, three portrait JPGs and report.csv |
| Add a wide photo and a tall one | The samples are replaced. The source photos stay unchanged |
| Choose Story and Fill, then drag | The crop moves inside the frame. Switch photos and return to check that it stays in place |
| Switch to Fit and set padding to 10% | The full photo appears with space around it |
| Select WebP and a 200 KB target | The report flags outputs that still exceed 200,000 bytes |
| Add text, save settings, reset and load the JSON | The watermark and shared preferences return |
| Clear the list | Export is disabled until another photo is added |

## Share a finding

Use **Issues → New issue** on GitHub for a bug or improvement. You can also send these answers to the maintainer privately. Only include details you are comfortable sharing publicly.

- What were you trying to export?
- Which version, device and browser did you use?
- What was your input format and approximate image size?
- What settings and steps did you use?
- What did you expect and what happened?
- Can you repeat it with a sample image?

If everything works, tell the maintainer which task was useful and what slowed you down. No rating is required.
