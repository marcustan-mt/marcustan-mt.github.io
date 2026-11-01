---
title: "Unveiling Matplotlib: Visualizing Betting Strategies and Monte Carlo Simulations"
subtitle: "Exploring Matplotlib's visualization capabilities through the Martingale strategy"
category: "Data & Analytics"
tags: [python, matplotlib, monte-carlo, visualization]
order: 1
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Using MonteCarlo simulations to generate data, I explored the potential of Matplotlib in visualizing data and also shed light on the risks and mechanics of such betting strategies. Along the way, I discovered key Matplotlib functions, making plotting and illustrating data a breeze. It's been an eye-opening adventure, revealing how Matplotlib transforms data into vivid stories that engage and educate.

</div>

#### <mark class="hl-orange" markdown="span">Why Matplotlib?</mark>

I’ve recently started exploring Matplotlib for schoolwork and realized that this is a fantastic tool in the Python data visualization sphere. It's like the artist's canvas, allowing you to craft stunning visualizations and tell compelling stories with your data. Matplotlib is a must-have in any Python data enthusiast's toolkit, working hand in hand with other cool libraries like Seaborn and Plotly.

#### <mark class="hl-orange" markdown="span">How did I generate data for the visualization?</mark>

As part of the school work, I was exploring Monte Carlo simulations and how they relate to the American roulette game. I wanted to visualize the outcomes of a betting strategy called the Martingale Strategy. This strategy involves doubling bets after each loss, aiming to recover initial stakes and rake in some profit.

#### <mark class="hl-orange" markdown="span">Summary to the betting strategy</mark>

Here's the summary on this strategy: players up the ante after every loss, hoping for that lucky win to reset their bet size. Sounds promising, right? Well, in theory, it does promise profits, but there are some risks. Think limited bankrolls, table limits, and the optimistic assumption that losing streaks don't last forever.

#### <mark class="hl-orange" markdown="span">Matplotlib capabilities</mark>

Using Matplotlib's awesome plotting magic, I painted a picture (well, plotted a chart!) of what infinite wins and losses would look like under the Martingale Strategy. For all you beginners out there, Matplotlib's got some neat tricks up its sleeve. From setting limits on axes to labeling and saving charts, it has many capabilities in visualizing data stories.

But wait, here's the twist: after all the simulations, it's clear that unless you've got pockets as deep as the ocean, outsmarting casinos with strategies like these is almost impossible.

#### <mark class="hl-orange" markdown="span">Functions</mark>

Now onto some actual codes that you can use - I’ve personally hated when people simply redirect me to resources, so I’m going to share what are the more popular functions that I used throughout my project:

```python
plt.xlim(0,300)
```

- Setting limits on the X axis

```python
plt.ylim(0,300) 
```

- Setting limits on the Y axis

```python
plt.xlabel('a')
```

- X-axis labels

```python
plt.ylabel('b')
```

- Y-axis labels

```python
plt.clf()
```

- Clear plot

```python
plt.title('a')
```

- Setting titles of the chart

```python
plt.plot(list_x, list_mean, label = 'Mean', color = 'green') 
```

- Plotting a chart for the mean

```python
plt.savefig('image/figure1.png')
```

- Saving the image as a png file to your directory

```python
plt.axvline(x=dt.datetime(2008, 9, 19), color='r', linestyle='--', label='Sell signal on Sep 19, 2008')
```

- plotting a vertical line

```python
plt.axvline(x=dt.datetime(2008, 9, 19), color='r', linestyle='--', label='Sell signal on Sep 19, 2008')
```

- plotting a horizontal line

```python
plt.legend(loc='lower left')
```

- including legend into the matplotlib chart.

#### <mark class="hl-orange" markdown="span">Results</mark>

Using those functions, I was able to generate the following charts:<br>

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/matplotlib-betting-strategies/03.png)

</div>

<div class="column" markdown="1">

<br>**Figure 1:**  Displaying 10 episodes of 1000 consecutive bet under the assumption of unlimited cash.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/matplotlib-betting-strategies/04.png)

</div>

<div class="column" markdown="1">

**Figure 2:** Displaying the mean and standard deviations lines of 1000 episodes of 1000 consecutive bet under the assumption of unlimited cash.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/matplotlib-betting-strategies/05.png)

</div>

<div class="column" markdown="1">

**Figure 3:** Displaying the median and standard deviations lines of 1000 episodes of 1000 consecutive bet under the assumption of unlimited cash.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/matplotlib-betting-strategies/06.png)

</div>

<div class="column" markdown="1">

**Figure 4:** Displaying the mean and standard deviations lines of 1000 episodes of 1000 consecutive bet under the realistic scenario of $256 on hand.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/matplotlib-betting-strategies/07.png)

</div>

<div class="column" markdown="1">

**Figure 5**: Displaying the median and standard deviation within the realistic scenario.

</div>

</div>

<mark class="hl-orange" markdown="span">**Resources**</mark>

That said, I do have to redirect you in case there’s something you’re doing something more advance - Check out these nifty resources:

- Matplotlib Cheat Sheets: [https://matplotlib.org/cheatsheets/](https://matplotlib.org/cheatsheets/)
- Matplotlib Reference: [https://matplotlib.org/stable/api/index](https://matplotlib.org/stable/api/index)
- GitHub Repository: [https://github.com/marcustan-mt/python/blob/main/ex.%20matplotlib.py](https://github.com/marcustan-mt/python/blob/main/ex.%20matplotlib.py)

Thanks for reading,

😊Marcus
