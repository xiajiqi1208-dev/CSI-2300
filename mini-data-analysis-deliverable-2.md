# Mini Data-Analysis: Deliverable 2
Jiqi Xia

Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)

#--- Add any other packages below this line ---#
library(moderndive)
library(here)
```

``` r
wildfire_tidy <- wildfire |>
  select(temperature, relative_humidity, fuel_type) |>
  filter(
    fuel_type != "Unknown",
    !is.na(temperature),
    !is.na(relative_humidity),
    !is.na(fuel_type)
  )

head(wildfire_tidy)
```

    # A tibble: 6 × 3
      temperature relative_humidity fuel_type
            <dbl>             <dbl> <chr>    
    1          18                10 O1a      
    2          12                22 O1a      
    3          12                22 O1a      
    4          12                22 O1b      
    5          11                32 O1b      
    6          11                25 O1b      

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between temperature and relative
humidity in the wildfire data?

Q2 (Secondary): Does this relationship differ across fuel types?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
fuel_summary <- wildfire_tidy |>
  group_by(fuel_type) |>
  summarise(
    mean_temperature = mean(temperature),
    mean_humidity = mean(relative_humidity),
    n = n()
  ) |>
  arrange(desc(mean_temperature))

fuel_summary
```

    # A tibble: 15 × 4
       fuel_type mean_temperature mean_humidity     n
       <chr>                <dbl>         <dbl> <int>
     1 C6                    25            40       2
     2 C1                    21.3          49.6   582
     3 C2                    21.2          49.3  6782
     4 M2                    20.6          48.2  2366
     5 M4                    20            50       1
     6 C3                    19.7          45.8   715
     7 C4                    19.6          46.6   146
     8 O1b                   16.5          42.1  2002
     9 S1                    15.8          43.5   508
    10 O1a                   15.4          37.7  4186
    11 D1                    15.1          40.3   469
    12 S2                    14.6          45.4   484
    13 M3                    13            37       3
    14 M1                    12.9          43.1   702
    15 C7                    12.0          47.1    21

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
# 2.2.1:
ggplot(wildfire_tidy, aes(x = temperature)) +
  geom_histogram(binwidth = 2, fill = "steelblue", color = "white") +
  labs(
    title = "Distribution of Temperature at Wildfire Reports",
    x = "Temperature (°C)",
    y = "Number of Wildfires"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
# 2.2.2:
fuel_props <- wildfire_tidy |>
  group_by(fuel_type) |>
  summarise(count = n()) |>
  mutate(prop = count / sum(count))

ggplot(fuel_props, aes(x = fuel_type, y = prop)) +
  geom_col(fill = "darkorange") +
  labs(
    title = "Proportion of Wildfires by Fuel Type",
    x = "Fuel Type",
    y = "Proportion of Wildfires"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task: G3 (a graph with two geom layers: `geom_point()` and
`geom_smooth()`)

``` r
# Plot 1
ggplot(wildfire_tidy, aes(x = temperature, y = relative_humidity)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, color = "red") +
  labs(
    title = "Relative Humidity vs. Temperature at Wildfire Reports",
    x = "Temperature (°C)",
    y = "Relative Humidity (%)"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-1.png)

Discussion: The red regression line slopes downward, which suggests that
when temperature is higher, relative humidity tends to be lower. The
points are spread out a lot around the line, so the relationship is not
very tight, but there is a clear overall negative trend. This helps
answer the primary question, and the model in Task 3.2 estimates the
slope (how much humidity changes per degree of temperature) and tests
whether it differs from zero.

**Secondary Question:**

Task: G6 (a plot with facets, one panel per fuel type)

``` r
# Plot 2
ggplot(wildfire_tidy, aes(x = temperature, y = relative_humidity)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, color = "red") +
  facet_wrap(~ fuel_type) +
  labs(
    title = "Relative Humidity vs. Temperature by Fuel Type",
    x = "Temperature (°C)",
    y = "Relative Humidity (%)"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-7-1.png)

Discussion: In most fuel types the line still slopes downward, so the
negative relationship between temperature and humidity seems to show up
across fuel types. Some panels have very few points, so their lines are
less reliable. The slopes look slightly different between fuel types,
but this plot alone cannot tell us whether those differences are real or
just noise. Testing that formally (e.g., with a temperature-by-fuel-type
interaction) is beyond the scope of this deliverable, and the model in
Task 3.2 only addresses the overall temperature-humidity slope.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
# Linear model: does temperature predict relative humidity?
humidity_model <- lm(relative_humidity ~ temperature, data = wildfire_tidy)

humidity_model
```


    Call:
    lm(formula = relative_humidity ~ temperature, data = wildfire_tidy)

    Coefficients:
    (Intercept)  temperature  
        56.0620      -0.5995  

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

I chose to produce the regression coefficient (slope) for temperature
and its p-value. In the tibble below, look at the `temperature` row: the
`estimate` column is the slope, which is how much relative humidity
changes (in percentage points) for each 1 °C increase in temperature,
and the `p_value` column tells whether that slope is statistically
significant.

``` r
get_regression_table(humidity_model)
```

    # A tibble: 2 × 7
      term        estimate std_error statistic p_value lower_ci upper_ci
      <chr>          <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept       56.1     0.345     162.        0   55.4     56.7  
    2 temperature     -0.6     0.017     -34.6       0   -0.633   -0.566

<!----------------------------------------------------------------------------->

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
# Save the Task 2.1 table into the output folder
# (the output folder was created by hand at the top level of the project)
write_csv(fuel_summary, here("output", "fuel_summary.csv"))
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
# Save the model from Task 3.2, then read it back in
saveRDS(humidity_model, here("output", "humidity_model.rds"))

humidity_model_loaded <- readRDS(here("output", "humidity_model.rds"))
humidity_model_loaded
```


    Call:
    lm(formula = relative_humidity ~ temperature, data = wildfire_tidy)

    Coefficients:
    (Intercept)  temperature  
        56.0620      -0.5995  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
