# Lab Checkpoints

Online companions to General College Physics lab assignments. Students enter data and calculations from their paper work, get feedback on precision, significant figures and arithmetic, and create a PDF report to submit in Canvas.

    lab-checkpoints/
    ├── index.html                      catalog page students land on
    ├── README.md
    └── sims/
        └── ch01-measurement-lab/
            └── index.html              one complete lab checkpoint

## First-time setup

1. On GitHub, click **+ > New repository**. Name it `lab-checkpoints`, choose **Public**, tick **Add a README file**, and click **Create repository**.
2. Click **Add file > Upload files**. Drag in `index.html`, `README.md` and the whole `sims` folder (the contents of this folder, not the folder itself). Click **Commit changes**.
3. Go to **Settings > Pages**. Set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Click **Save**.
4. Open the catalog `index.html` on GitHub, click the pencil, and replace `Your Name` and both `YOUR-USERNAME` entries. Commit.
5. After a minute or two, open `https://YOUR-USERNAME.github.io/lab-checkpoints/` and try the Measurement Lab.

## Adding a lab checkpoint

Upload its folder into `sims`, then paste its card into the catalog below the line `ADD NEW LAB CHECKPOINT CARDS`.

## Settings in the Measurement Lab

Near the top of the script in `sims/ch01-measurement-lab/index.html`:

- `BPM`: the metronome setting, typed with its significant figures, such as `"42.00"`. The page text and answer checking both follow it.
- `PD_DEC`: the preferred number of decimal places in a percent difference (1).
- `PD_DEC_MAX`: the most decimal places accepted (4). Between the two, the answer counts as correct and the student sees a note about the preference.
- `BALL`: the expected table tennis ball diameter and circumference in meters. Used only to spot wrong units and unusual readings; measurements are never graded against it.
- `DEVICES`: the minimum increment of each measuring device, in mm (lengths) or s (time). Used to assess the increments and readings that students enter; the page never shows these values.
- `HELP`: how much help each measurement table gives. `"full"` is general guidance first, then specific entries; `"general"` is general guidance only; `"minimal"` says only that something in the table needs another look.

Student work, including names, is saved only in the student's own browser (localStorage) until they select **Erase my work**. Nothing is sent to this site.

Each PDF report ends with a verification code that carries the name, values and check results. The instructor keeps a separate checker file on their own computer; it is not part of this repository.

## Setting up the Canvas assignment

1. Create an assignment. Set Submission Type to **Online** and tick **File Uploads**.
2. To limit file types, tick **Restrict Upload File Types** and enter `pdf,xlsx,jpg,jpeg,png`.
3. Tell students to attach all three files to one submission: the PDF report, the scan of raw data and handwritten work, and the Excel or Sheets graph.

Everything in this repository is public. Don't add answer keys, grades or student names.
