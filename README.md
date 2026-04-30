   ---
title: "Lesson 01: Basics of Animal Nutrition"
subtitle: "Farmwise Academy | Science Series"
author: "Your Name"
date: last-modified
format:
  html:
    theme: cosmo
    toc: true
    code-fold: true
  pdf:
    documentclass: article
    margin-left: 20mm
    margin-right: 20mm
---

## Introduction
In this lesson, we will explore the core principles of fodder production and its impact on livestock health.

::: {.callout-note}
### Learning Objective
By the end of this session, students will be able to calculate basic Dry Matter (DM) requirements.
:::

## Data Analysis Example
Using R, we can visualize the growth rate of goats based on different feed types.

```{r}
#| label: growth-plot
#| warning: false

library(ggplot2)

# Sample Data
data <- data.frame(
  Day = 1:10,
  Weight = c(10, 11, 12.5, 13, 15, 16.5, 18, 19, 21, 22)
)

# Plotting
ggplot(data, aes(x = Day, y = Weight)) +
  geom_line(color = "darkgreen", size = 1) +
  geom_point() +
  labs(title = "Projected Goat Growth", x = "Days on Feed", y = "Weight (kg)") +
  theme_minimal()
