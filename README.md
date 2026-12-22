# Ice, Wind, and Wide Right
### Does Orchard Park weather really rattle NFL kickers?

**Weather costs kickers real odds - but once you account for distance, the kicker, and the fact that kickers keep getting better, we found no clear sign that Orchard Park is any tougher than other cold-weather stadiums.**

![Make rate by distance, indoor vs. cold outdoor stadiums](figures/fig1_make_rate_by_distance.png)

## Key results

Based on 28,587 NFL field goal attempts (1999 through December 7, 2026), trained on 1999-2020 and tested on 2021-2025.

| Question | Answer |
| --- | --- |
| Do cold, wind, and surface lower the odds? | **Yes.** A 15 mph wind means about 28% lower odds on kicks under 45 yards (about 19% on longer ones - no evidence wind is harder on long kicks). Also 23% lower at 30°F, 26% lower in rain, and 19% lower on grass than on turf. |
| Does a weather-aware model predict better? | **Barely.** It beats a distance-only model, but nearly all of that comes from knowing kickers improve every year. |
| Is Orchard Park tougher than other cold stadiums? | **Not measurably.** Odds ratio 0.95 (95% CI 0.75-1.20) - mid-pack among 12 cold, outdoor stadiums. |
| Did the new Highmark Stadium's wind-proofing work? | **Too early to tell.** 21-for-25 (84%) vs. 82% expected at the old stadium, with one windy game. |

## Try it yourself: KickLab

[![KickLab field goal simulator](figures/kicklab_simulator.png)](https://jeremyhunt-dsml.github.io/nfl-field-goal-weather/demo/KickLab.html)

**[Open KickLab in your browser](https://jeremyhunt-dsml.github.io/nfl-field-goal-weather/demo/KickLab.html)**, or download [`demo/KickLab.html`](demo/KickLab.html) and double-click it (no installs, no login, no internet needed).

KickLab puts our four models side by side on one sideline-friendly dashboard. Pick a scenario, drag the sliders for distance, temperature, and wind, and watch every make probability move at once. Try this: pick the Orchard Park scenario (a 48-yarder at 30°F), then slide the wind from 15 mph down to zero. The weather-aware model climbs about 4 points, the distance-only models don't budge, and XGBoost jumps like a Bills fan who just spotted a folding table. And if you dream up a kick the data never saw (say, a 61-yarder in a 27 mph snowstorm), KickLab will tell you how many 1999-2020 kicks looked anything like it. (The warning cutoffs are rules of thumb for spotting thin data, not statistically validated confidence levels.)

The notebook is still the source of record. KickLab refits the same models on the same 1999-2020 training kicks (the three logistic models match the notebook's test scores to four decimals, and the XGBoost refit lands within 0.0003 on the full test set), so its numbers are estimates for hypothetical kicks - not new findings.

*Simulator built with an assist from ChatGPT.*

## Data

- **Field goals:** [nflverse](https://github.com/nflverse/nflverse-data) play-by-play data, 1999-2026
- **Hourly weather:** NOAA [Global Historical Climatology Network hourly (GHCNh)](https://www.ncei.noaa.gov/products/global-historical-climatology-network-hourly) from each cold stadium's main airport station, matched to 97% of eligible kicks

> **Split the old and new Highmark Stadium by season, not by name or ID.** Both are called Highmark Stadium, the old one went by four other names over the years, and the new one kept the old stadium ID (`BUF00`). Kicks from 2026 on are the new building.

## Methods

- **Models:** a distance-only logistic regression, distance + league trend, a weather-aware logistic regression (cold, wind, rain, snow, surface, indoor, altitude, game pressure, kicker form), and XGBoost
- **Validation:** trained on 1999-2020, tested on 2021-2025, scored with Brier score, log loss, ROC AUC, and calibration curves, with a bootstrap by game
- **Kicker form:** each kicker's makes above expectation, using only his earlier kicks, so the model never peeks at the future
- **Stadium tests:** an Orchard Park indicator against the other cold, outdoor stadiums, and a comparison of new-stadium kicks to what the old stadium would have given them in the same conditions

## Run it

```
pip install -r requirements.txt
jupyter notebook fg_weather_orchard_park.ipynb   # Run All
```

The first run downloads the nflverse play-by-play files (about 650 MB, cached down to about 5 MB) and the NOAA hourly weather for the cold, outdoor stadiums. Later runs read the cache and finish in under a minute. The data is frozen at games through December 7, 2026 (`DATA_CUTOFF`), so reruns give the same results as the season goes on. Settings at the top of the notebook switch the test seasons, the treatment of blocked kicks, and the hourly weather on or off.

## Repo contents

| Path | What's there |
| --- | --- |
| `fg_weather_orchard_park.ipynb` | Data prep, exploration, models, and results |
| `figures/` | Charts produced by the notebook |
| `outputs/` | Model scores, stadium results, and the data dictionary |
| `requirements.txt` | Python packages |
| `demo/KickLab.html` | Interactive field goal simulator (a single file that runs offline) |

## Image credits

The KickLab stadium background was AI-generated using ChatGPT (OpenAI) specifically for this project. It does not depict an actual NFL stadium.
