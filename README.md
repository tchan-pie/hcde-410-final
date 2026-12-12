# Data: Seattle Dance Class Schedules
This project looks at where and when dance classes are offered at nine Seattle studios, and when beginner-friendly classes are offered. It uses schedules I collected by hand for the week of December 13th to 19th of 2026.

## Files
- 'proposal.ipynb': the full report, with code and results
- 'data/classes.csv': the class data
- 'data/README.md': what each column means and how I collected the data

## How the data was collected
I copied class schedules by hand from the public websites of 9 Seattle dance studios.
The schedules cover December 13th to the 19th, of 2026. I collected them on December
8th, 2026. Each row is one class on one day, and the file contains 189 rows. I did not
collect the instructor names, and checked each site's terms of use to ensure I could
collect data. I found terms for two studios. American Dance Institute's terms cover 
class enrollment, payment, and photo release but do not mention using schedule
information. Seattle Dance Hub's terms of use say that the site's content is the studio's
property. They do not mention recording schedule information. I recorded only facts like
class name, day, time, level, and link to each source. I did not copy descriptions or 
photos. I found no terms of use for the other seven studios. I am not a lawyer, and did
not ask any studio for permission. 

## How to run it
1. Download or clone the repo
2. Open 'proposal.ipynb' in VS Code or Jupyter.
3. Run all cells from top to bottom. You need Python with 'pandas' and 'matplotlib'.

## AI use
I used Claude for planning, code help, and fixing errors in text. See full AI use statement at the end of 'proposal.ipynb'.
