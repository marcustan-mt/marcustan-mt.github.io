---
title: "Gathering Data You Don’t Have - How to effectively webscrape anything?"
subtitle: "External data collection strategies for analysts, engineers, and scientists"
category: "Data & Analytics"
tags: [python, webscraping, selenium, beautifulsoup, data-collection]
order: 2
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Webscrape is an essential tool for analysts, engineers and scientist because more often than not, internal data is insufficient. Webscraping is especially useful for companies that are new and have no internal data for decision making. There are many ways to gather data externally which are namely, API, network console and python libraries. Each have their pros and cons, read on to find out more! 😊

</div>

#### <mark class="hl-orange" markdown="span">What is Webscraping?</mark>

In making data-driven decisions, the quest for knowledge extends beyond internal datasets. As I started learning more about datasets and delved deeper into the data world, a revelation struck me: often, the data needed for informed decisions isn't readily available within organizations. External data plays a pivotal role in filling these knowledge gaps, driving strategies and steering businesses toward success. Learning how to effectively and scalably collect external data is just as important as querying data within a database.

Webscraping is particularly useful for new companies (without much data), but can also prove to be helpful for tenured companies to track competitor movements, identify emerging trends, and enhance customer experiences.

During my tenure at a previous company, we encountered fierce competition and a significant scarcity of essential data. Within an industry dominated by established players, our company faced a crucial lack of insights, especially concerning sales acquisition prioritization. To address this challenge, I initiated web scraping activities across various platforms such as food review and ordering sites, which aimed to furnish our company with critical data necessary for informed decision-making in an environment plagued by data scarcity.

<div class="callout" markdown="1">

<span class="callout-icon">🔥</span> However, this practice comes with ethical considerations, emphasizing the importance of respecting website terms of service and privacy policies. To identify webscraping policies, make sure you check out each website’s webscraping policies by adding a “/robots.txt” behind the website that you’re scraping. An ex: [https://www.amazon.com/robots.txt](https://www.amazon.com/robots.txt).

</div>

#### <mark class="hl-orange" markdown="span">Some of the key Webscraping Libraries</mark>

For me, webscraping typically consists of 3 types (1) using python libraries such as BeautifulSoup, Selenium to do webscraping, (2) API, (3) Scraping Network Console. Most people would use the first 2, but I noticed that #3 tend to produce very reliable/results and are less affected by UI changes.

#### <mark class="hl-orange" markdown="span">Example: Scraping supermarkets in Singapore</mark>

In my startup journey focused on streamlining checkout experiences for supermarkets, our primary goal was to engage with these retailers effectively. To showcase our product's capabilities, we initiated a demo with some of these supermarkets which require us to access and display their actual product data. As a temporary solution, I utilized Selenium to perform web scraping from two major supermarket chains, enabling us to gather and incorporate their product information seamlessly into our demo, offering a tailored presentation of our solution. My webscraped file allows me to juxtapose the prices of apples side-by-side, and display the value proposition of our product 🙂

Read more about my scrape and the key functions used there ([Giant](https://github.com/marcustan-mt/python/blob/main/ex.%20Webscrape%20-%20Scrape%20of%20Giant.ipynb), [Sheng Shiong](https://github.com/marcustan-mt/python/blob/main/ex.%20Webscrape%20-%20Scrape%20of%20Sheng%20Shiong.ipynb)).

Low Effort ———————————————————————————————> Large Effort

<div class="columns" markdown="1">

<div class="column" markdown="1">

#### API

- Data extraction via pre-built interface for users
- Pros: Highly structured - data typically arrives in a format that is easily manipulated
- Cons: Typically involves trottling (imagine google’s APIs).

</div>

<div class="column" markdown="1">

#### Network Console

- Instead of scraping through a dedicated funnel, often times, data that is presented on the UI is processed through an “unpublished” funnel, which allows room for people to do webscraping.
- Pros: Highly structured - data arrives in a format that is easily processed
- Cons: Does not always exist for all websites. Data could also be hashed.

</div>

<div class="column" markdown="1">

#### Python Libraries - BeautifulSoup/ Selenium

- Web UI based scraping (i.e. scraping via HTML tags/ codes/ RPA tools)
- Pros: Highly customizable, you can literally scrape any page that you want.
- Cons: Highly dependent on webUI syntax, unsustainable for long term.

</div>

</div>

#### <mark class="hl-orange" markdown="span">Challenges in Webscraping</mark>

Before you go off webscraping every single site that you see, you should know that:

- Not all sites can be scraped. Big Tech’s sites such as Facebook/Google search engines have high security and prevent scraping through the above methods. I’ve heard BluePrism/UIPath to be able to get around security issues from these companies, but have yet to try them.
- Ensure compliance by checking /robots.txt files listed under the website to ensure you’re compliant
- Do not overload the server with requests; this might result in a synthetic-DDOS attack.

#### <mark class="hl-orange" markdown="span">Resources</mark>

As always, I’d like to redirect you to more resources for you to continue your learning. Check out these nifty resources below:

- Selenium: [https://pypi.org/project/selenium/](https://pypi.org/project/selenium/)
- BeautifulSoup: [https://pypi.org/project/beautifulsoup4/](https://pypi.org/project/beautifulsoup4/); courses to learn [BeautifulSoup](https://www.codecademy.com/learn/learn-web-scraping?utm_id=t_kwd-79027988765513:loc-4132:ag_1264438993811060:cp_370314525:n_o:d_c&msclkid=5cc9cae0448d1de5e27eaf6b0b530ca0&utm_source=bing&utm_medium=cpc&utm_campaign=US%20Language%3A%20Pro%20-%20Broad&utm_term=beautiful%20soup%20python&utm_content=beautiful%20soup)
- Other RPA tools include [Blueprism](https://www.blueprism.com/) and [UIPath](https://www.uipath.com/)

Note: I’m not affiliated to any of these companies/packages

Thanks for reading,

😊Marcus
