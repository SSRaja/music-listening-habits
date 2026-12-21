# Music listening habits in two cities

A first data analysis project in Python and pandas: one week of plays from a music streaming service (65,079 rows), compared between two cities, Springfield and Shelbyville.

It is the Sprint 1 project (Working with Data in Python) of TripleTen's Data Scientist program. The notebook follows the course's guided template, so the task instructions between the code cells are the course's.

**Notebook:** [music-listening-habits.ipynb](music-listening-habits.ipynb)

## What it looks at

Three statements about the two cities, checked by counting plays. The notebook speaks of accepting and rejecting hypotheses, in the sense of the counts pointing one way or the other. These are descriptive comparisons of one week of data and no statistical test is involved, as the notebook's closing note says. "Supported" below means the counts in this sample point that way.

1. **Activity depends on the day of the week, differently in each city.** Supported. Springfield plays the most on Monday (15,740) and Friday (15,945) and the least on Wednesday (11,056). Shelbyville is the other way round: 7,003 on Wednesday against 5,614 on Monday and 5,895 on Friday.
2. **On Monday mornings and Friday evenings the two cities listen to different genres.** Not supported. The top genres at both times are much the same in both cities, with pop first.
3. **Springfield prefers pop and Shelbyville prefers rap.** Not supported. Pop leads in both cities (5,892 plays in Springfield, 2,431 in Shelbyville), followed by dance, rock and electronic in the same order. Hip-hop is fifth in both.

## Approach

- Cleaned the column names (lowercase, snake_case, no stray spaces).
- Replaced missing track, artist and genre values with `unknown`.
- Removed exact duplicate rows and merged the different spellings of hip-hop (`hip`, `hop`, `hip-hop`) into `hiphop`.
- Counted plays by city and day, compared the top genres on Monday morning (7:00 to 11:00) and Friday evening (17:00 to 23:00), and ranked genres per city.

## Limits

- One week, three days of it (Monday, Wednesday, Friday), from one service. The results describe this sample, not the cities.
- Missing genres were replaced with `unknown`, which could shift the genre rankings.
- The 65,079 rows are the raw file. The counts above come after duplicate rows were removed.

## Data

`music_project_en.csv`: one row per track played, with user id, track, artist, genre, city, time and day. The file is only available on the TripleTen platform (the notebook reads it from `/datasets/`), so the notebook can't be rerun from this repository. Its saved outputs are from the run on the course platform.

## Tools

Python, pandas, Jupyter
