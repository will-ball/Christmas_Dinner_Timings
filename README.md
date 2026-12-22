# Christmas Dinner Timings

A Quarto document (.qmd) that works out when to start cooking each part of Christmas dinner so that it's all ready at the same time. You give it a meal time, a turkey weight and a list of dishes. It gives you:

- a table of start and finish times, in order
- a list of clashes, where the oven or hob is too full or dishes need different oven temperatures
- a one-page A4 chart (PDF) to print and stick on the fridge

![Example chart showing when each dish goes in the oven or on the hob for a 14:30 meal](example_chart.png)

## Getting started

You'll need [R](https://cran.r-project.org/), [RStudio](https://posit.co/download/rstudio-desktop/) and two packages (tidyverse 2.0.0 or later):

```r
install.packages(c("tidyverse", "rmarkdown"))
```

`rmarkdown` is needed for Quarto to run R code. Quarto itself comes with recent versions of RStudio, or you can [install it separately](https://quarto.org/docs/get-started/).

1. Download or clone this repository.
2. Open `Christmas_Dinner.qmd` in RStudio.
3. Edit the values under **Your inputs**.
4. Choose **Run All** or **Render**. The chart is saved as `christmas_dinner_chart.pdf` in the same folder.

## Changing the inputs

| Input | What it means |
|---|---|
| `turkey_weight` | Weight in kg, after stuffing |
| `turkey_rest` | Resting time in minutes |
| `meal_time` | Date and time you want to eat |
| `oven_space` | Oven shelves available, across all ovens |
| `hob_space` | Hob rings available |
| `temp_unit` | `"C"` or `"F"`, used for every temperature you enter and see |
| `temp_gap` | Largest difference in oven temperature you'll accept (20C or 50F unless you change it) |

The time zone is set to `Europe/London`. If you change it in `meal_time`, change it in the chart code too.

The `dishes` table has one row per dish. Add, edit or delete rows to match your menu:

| Column | What it means |
|---|---|
| `item` | Name of the dish |
| `mins` | Cooking time in minutes |
| `ready_before` | Minutes before the meal that it should be finished (usually 0) |
| `where` | `"oven"`, `"hob"` or `"worktop"` |
| `temp` | Fan oven temperature in your chosen unit, or `NA` if it isn't in the oven |
| `space` | Oven shelves or hob rings it uses (0.5 means half a shelf) |

For example, to add red cabbage on the hob, ready 10 minutes early:

```r
"Red cabbage", 60, 10, "hob", NA, 1,
```

Every row except the last needs a comma at the end.

### Using Fahrenheit

The example dishes are in Celsius. To switch, set `temp_unit` to `"F"` and change the `temp` column to match:

| Celsius | Fahrenheit |
|---|---|
| 160 | 325 |
| 180 | 350 |
| 200 | 400 |
| 220 | 425 |

The planner stops with a message if any temperatures look like they're still in the other unit.

## Dealing with clashes

The planner points out clashes but doesn't move anything for you. Some things to try:

- Rest the turkey for longer, which frees up the oven sooner.
- Give a dish that keeps well a higher `ready_before` value.
- Use a second oven, air fryer or microwave. Set `where` to `"worktop"` for those dishes to leave them out of the check.

## Assumptions

- Preparation is already done. Defrosting, peeling, parboiling and preheating aren't included.
- Turkey cooking time follows the British Turkey Information Service rule: 20 minutes per kg, plus 70 minutes for birds under 4 kg or 90 minutes for larger ones.
- The other cooking times, temperatures and shelf space are only starting points. Check them against your own recipes and oven.

**Food safety:** follow the instructions on your turkey's packaging if they differ from the times here, and check that it's cooked through before serving. Food Standards Scotland has a [turkey cooking guide](https://www.foodstandards.gov.scot/consumer-advice/food-safety/food-safety-in-the-kitchen/parties-and-events/christmas-food-safety/turkey-cooking-guide), which gives longer cooking times for some weights.

## Licence

[CC0 1.0](LICENSE). Use it however you like.
