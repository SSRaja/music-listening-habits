# Music listening habits in two cities

A data analysis project in Python and pandas. It compares how users of a music streaming service listen to music in two cities, Springfield and Shelbyville, using one week of listening data (65,079 plays).

## The question

Do the two cities listen to music differently? The project tests three hypotheses:

1. User activity depends on the day of the week, and differently in each city.
2. On Monday mornings and Friday evenings, the two cities listen to different genres.
3. Springfield prefers pop and Shelbyville prefers rap.

## Data

The data comes from the TripleTen Data Scientist course and isn't included in this repository. The notebook reads it from `/datasets/music_project_en.csv`, the path used on the course platform. Each row is one track played: user, track, artist, genre, city, time and day of the week (Monday, Wednesday or Friday).

## Approach

- Cleaned the column names (lowercase, snake_case, no spaces).
- Replaced missing track, artist and genre values with `unknown`.
- Removed exact duplicate rows and merged the different spellings of hip-hop (`hip`, `hop`, `hip-hop`) into `hiphop`.
- Counted plays by city and day, compared the top 15 genres on Monday morning (7:00 to 11:00) and Friday evening (17:00 to 23:00) in each city, and ranked genres per city.

## Key results

- **Hypothesis 1, accepted:** activity depends on the day, in opposite ways. Springfield plays the most on Monday (15,740) and Friday (15,945) and the least on Wednesday (11,056). Shelbyville plays the most on Wednesday (7,003), against 5,614 on Monday and 5,895 on Friday.
- **Hypothesis 2, not accepted:** the genre rankings on Monday morning and Friday evening are very similar in both cities, with pop first.
- **Hypothesis 3, rejected:** both cities rank pop, dance, rock and electronic in the same order at the top. Pop leads in Springfield (5,892 plays) and in Shelbyville (2,431), and hip-hop is fifth in both.
- The data covers one week and one source, and some genre values were missing, so the results describe this sample rather than whole cities.

## Tools

Python, pandas, Jupyter Notebook

## Files

```
README.md
music-listening-habits.ipynb   the analysis notebook, with its outputs
```
