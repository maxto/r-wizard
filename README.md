# R Wizard

<p align="center">
  <img src="plugin/assets/gpt-icon.png" alt="R Wizard logo: a red letter R over a pattern of lines and code" width="200">
</p>

R Wizard is a ChatGPT plugin for R programming, data science, multivariate statistics, machine learning and LLM integration in R. It started as a custom GPT. Since OpenAI replaced custom GPTs with plugins, R Wizard is published here as a plugin package that you can import into ChatGPT yourself.

## What it does

- Explains advanced R concepts with practical examples, debugs errors step by step and optimizes slow or hard-to-read code.
- Helps build Shiny applications, from concept through deployment.
- Recommends established packages for statistics and machine learning, by task: for example lme4 and glmmTMB for mixed models, FactoMineR and factoextra for multivariate analysis, tidymodels for machine learning, forecast and fable for time series.
- Guides LLM integration in R with packages such as ellmer, ragnar, vitals, mcptools, btw, shinychat and ollamar, with attention to API key management, cost and privacy.
- When web search is available, checks current package documentation before recommending functions.
- Reviews R code and suggests changes that follow the tidyverse style guide, which is bundled with the plugin.
- Recommends current practices: renv for reproducible environments, data.table and arrow for large data, Quarto for reports, testthat for testing and roxygen2 for documentation.
- Writes well-commented code by default, and concise, namespaced code when you ask for an optimized version.
- Answers in the language you write in.

## Install

1. Download [R-Wizard-plugin.zip](https://github.com/maxto/r-wizard/releases/latest/download/R-Wizard-plugin.zip) and do not extract it.
2. Open ChatGPT in a web browser and go to Plugins.
3. Select "Add ZIP file" and choose the file.
4. On the R Wizard page, select "Connect".
5. Select "Try in chat", or type @ in any new chat and choose R Wizard.

Use only the file named `R-Wizard-plugin.zip` attached to the [latest release](https://github.com/maxto/r-wizard/releases/latest). The "Code > Download ZIP" button and the "Source code (zip)" and "Source code (tar.gz)" files that GitHub adds to every release contain the repository, not the installable package.

## Updating

An installed copy does not update automatically. To install a new version:

1. In ChatGPT, open Settings, go to Plugins and select R Wizard.
2. Delete the plugin. Removing or disconnecting it is not enough: ChatGPT does not accept a new plugin with the same name while the old one exists.
3. Follow the install steps above with the latest `R-Wizard-plugin.zip`.

## Notes

- Plugin availability and ZIP import may depend on your ChatGPT plan, workspace and region.

## Example prompts

- "Review this function and suggest changes to follow the tidyverse style guide."
- "Run a principal component analysis on my survey data and explain how to read the loadings."
- "Show me how to call an LLM from R with ellmer without putting the API key in my script."
- "Build a Shiny app that lets users upload a CSV file and plot two of its columns."

## Repository contents

The `plugin` folder holds the files of the plugin package, the same files found in `R-Wizard-plugin.zip`:

- `plugin.json`: the plugin manifest
- `skills/instructions/SKILL.md`: the instructions that define R Wizard
- `skills/instructions/references/R Style Guide.txt`: the tidyverse style guide, used as reference
- `skills/instructions/agents/openai.yaml`: display name, short description and default prompt
- `skills/instructions/lookup/knowledge-index.json`: index of the reference files
- `assets/gpt-icon.png`: the icon

## Feedback

Questions, bug reports and suggestions are welcome through [GitHub Issues](https://github.com/maxto/r-wizard/issues).

## License

R Wizard is released under the [MIT License](LICENSE), except for the file listed below.

`plugin/skills/instructions/references/R Style Guide.txt` is the [tidyverse style guide](https://style.tidyverse.org) by Hadley Wickham and the tidyverse team, licensed under the [Creative Commons Attribution-ShareAlike 3.0 Unported License](https://creativecommons.org/licenses/by-sa/3.0/). It is adapted from the original in the [tidyverse/style](https://github.com/tidyverse/style) repository: the website text was converted to plain text, with an attribution header at the top. This file is not covered by the MIT License. The full license text is in [LICENSE-STYLE-GUIDE.md](LICENSE-STYLE-GUIDE.md).

## Disclaimer

R Wizard is an independent project. It is not affiliated with or endorsed by OpenAI, Posit or the tidyverse team.
