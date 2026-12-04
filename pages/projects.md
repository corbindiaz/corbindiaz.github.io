---
id: projects-page
layout: default
---

# Projects

<div class="tabs">
  <button class="tablink active" onclick="openTab(event, 'Visuals')">Visuals</button>
  <button class="tablink" onclick="openTab(event, 'Models')">Models</button>
  <button class="tablink" onclick="openTab(event, 'Apps')">Apps</button>
  <button class="tablink" onclick="openTab(event, 'Reports')">Reports</button>
</div>


<div id="Visuals" class="tabcontent" markdown="1">


## 2022 Storm Events Interactive (*R & Shiny*)
#### Developed August 2023

<img src="/assets/img/storm_events_gif.gif" alt="Preview of developed Interactive showcasing U.S. storm events">

### *1st Place 2025 CoDEx Winner*

As part of a class project, I wanted to create a visualization that could help educate the public on the effects of climate change in the U.S., especially in my homestate, Florida. While storm events are highly documented, no widely accessible tool exists to make them easily digestible. This interactive visualization enables users to explore the distribution of significant weather events in the United States, nationally and regionally. They can also see damage statistics and can filter across any metric and weather type. The data, sourced from the NOAA, includes major weather reports across states, territories, and marine regions for 2022.  However, it can be adapted to view data from any year or multiple years.

I later submitted this project to Northwestern's 2025 CoDEx Research Symposium, earning 1st place in the interactive visualization category.

This visualization tool is built using Shiny and R and incorporates many packages such as ggplot, leaflet, and interactive tables.

<div class="button-container">
    <a href="https://corbinstone.shinyapps.io/2022_Storm_Events_App/">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-desktop"></i> Interactive
        </button>
    </a>
    <a href="https://github.com/corbindiaz/Storm_Events_Interactive">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>

<hr class="divider-line">

## Data Dashboards for Project SYNCERE (*Domo.com & Python Streamlit*)
#### Developed Summer 2024

<img src="/assets/img/streamlit_preview.png" alt="Preview of External Dash for Project Syncere">

As part of my 2024 summer data sciene internship, I worked with a team to design data dashboards for the chicago non-profit Project SYNCERE. Project SYNCERE is an afterschool STEM education program aimed towards underrerpesented communities, and requested better ways to visualize how their program was doing. With their help, I developed two dashboards: and internal one that allowed their team to view demographics, attendance, and financies to see their strengths and where they needed to improve, and an external one that showcased their program to potential new families and sponsors.

The internal dashboard was made with Domo.com, an data interactive tool similar to Tableau, while the external dashboard was made with Python Streamlit, a python alternative similar to an R Shiny app. Out of Project SYNCERE's wishes, I have hid most of their sensitive data and code from the public, but my dashboards can still be viewed below.

**Note:** Domo.com and Streamlit frequently change some of their functionality overtime. Therefore, the above dashboards may not display or be spaced correctly. Please notify me of any major disturbances or errors.

<div class="button-container">
    <a href="https://embed.domo.com/embed/pages/oV2yB">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-desktop"></i> Internal (Domo.com)
        </button>
    </a>
    <a href="https://externaldash-vzxlgese4ww26ulwxvbb39.streamlit.app/">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-desktop"></i> External (Streamlit)
        </button>
    </a>
</div>

<hr class="divider-line">

## Airport Takeoff Data EDA (*Python*)
#### Developed Fall 2023

<img src="/assets/img/airline_eda.png" alt="Slide from Airport Takeoff Data EDA Presentation">

This is an EDA project I helped create during my first data science class at Northwestern. The graphs were built in Python, and my task (slides 25 - 31) was to explore whether plane size across different airlines had an effect on whether the flight would be delayed. The presentation can be viewed below.

<div class="button-container">
    <a href="../assets/files/Increasing_Profitability.pdf">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-chalkboard"></i> Presentation
        </button>
    </a>
</div>
</div>







<div id="Models" class="tabcontent" markdown="1" style="display:none;">


## Manhattan Leasing Prediction Model: 2025 DataFest Entry (*Python & Tableau*)
#### Developed April 2025

<img src="/assets/img/manhattan_leasing_model.png" alt="Heatmap of Predictions based on Manhattan Leasing Prediction Model">

The 2025 Northwestern DataFest competition involved using leasing data from major cities to determine advice for businesses looking to rellocate. Our solution was a leasing prediction model, which allows businesses to enter in attributes they cared about (businesses type, square footage, job opportunity, crime rates, etc.) and get predictions on where it is best to lease. Despite my other team members having no data science experience, I helped manage and strategize our strengths evenly, developing a final model with 96% test accuracy. We restricted ourselves to Manhattan, as that is where most data was available, but could be extended to other major cities as well.

Our model was built in python and used a CatBoost classifier. We also used Tableau for EDA analysis.

<div class="button-container">
    <a href="../assets/files/Datafest_MDR.pdf">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-chalkboard"></i> Presentation
        </button>
    </a>
    <a href="https://github.com/corbindiaz/datafest-2025-manhattan-leasing-model">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>

<hr class="divider-line">

## Airbnb Models (*Python*)
#### Developed Winter & Spring 2024

### *3rd Place in Error (Regression)* , *5th Place in Accuracy (Classification)*

As part of a project in the Northwestern data science sequence, I programed models based on AirBnB data. The first model from Winter 2024 was a linear regression model that predicted the price of AirBnB's and placed 3rd place overall for lowest test RMSE, although this Kaggle leaderboard is now gone. The second model from Spring 2025 was a classifer that could predict whether a given Airbnb was from a host or a superhost. The model placed 5th in my class overall, and it's leaderboard can still be viewed below. This final model was built using CatBoost in python.

<div class="button-container">
    <a href="https://www.kaggle.com/competitions/classification-sp24-sec22-airbnb-host-status">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-people-group"></i> Kaggle Leaderboard
        </button>
    </a>
    <a href="https://github.com/corbindiaz/airbnb_kaggle_problem">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>
</div>






<div id="Apps" class="tabcontent" markdown="1" style="display:none;">

## WildCards: 2026 WildHacks Entry (*Python, React, Supabase*)
#### Launched Spring 2026

As part of the 2026 Northwestern Hackathon, I was part of a team that developed a sports trading card game with the object of bring the trading card experience to the digital world. Users could collect team cards by going to stadiums, trade with friends, and engage in battles using their collections.

The project was built using React, Vercel, and Supabase. My contribution involved created python data crawlers that scraped information about sports players, photos, and team information to use to build an extensive database of trading cards.

**Note:** this app is continuing to be expanded upon, and updates are made to appearance everynow and then.

<div class="button-container">
    <a href="https://stadium-card-collector.vercel.app/login">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-desktop"></i> App
        </button>
    </a>
    <a href="https://devpost.com/software/wildcards?ref_content=my-projects-tab&ref_feature=my_projects">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-people-group"></i> Devpost Submission
        </button>
    </a>
    <a href="https://github.com/fsalmons/wildCards">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>

<hr class="divider-line">

## CanvAssist: 2024 WildHacks Entry (*Python*)
#### Developed April 2024

As part of a 2024 Hackathon entry at Northwestern, I helped build CanvAssist, a scheduler that connected to user's Canvas profiles to automatically determine a suitable order to complete their tasks in. My contribution was creating a simple algorithm that organized assignment data based on its points, data, and how long it was expected to take to determine an overall ranking.

<div class="button-container">
    <a href="https://devpost.com/software/canvassist-1ebvso">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-people-group"></i> Devpost Submission
        </button>
    </a>
    <a href="https://github.com/corbindiaz/wildhacks-2024-canvassist">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>

<hr class="divider-line">

## Single Player Poker (*Python*)
#### Developed Fall 2022

This is command line poker game built in jupyter notebook that I created during my first class in python at Northwestern. It allows users to bet, call, and raise against the computer, and determines who wins automatically.

<div class="button-container">
    <a href="https://github.com/corbindiaz/poker" method="get" target="_blank">
        <button type="submit" class="custom-button github-button">
            <i class="fa-brands fa-github"></i> GitHub
        </button>
    </a>
</div>

</div>






<div id="Reports" class="tabcontent" markdown="1" style="display:none;">

This tab includes reports unconnected to a particular research project. To see my research reports, please see the research page.

## Gated Recurrent Neural Networks Report
### Written Spring 2026

The following is a report I wrote for my machine learning for data science class I took in the last quarter of my senior year at Northwestern. It goes over what I referred to as "gated recurrent neural networks", which encompasses LSTMs, GRUs and MGUs: all modern RNN achitectures that include "gated" units to control information flow. The report goes into how these models are structured and trained and the mathematical theory behind them, as well as an example of their performance comapred to regular RNNs on a motor-imagery prediction problem using EEG data.

<div class="button-container">
    <a href="../assets/files/Gated_Recurrent_Neural_Networks_Report_v2.html">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-file-lines"></i> Report
        </button>
    </a>
</div>

<hr class="divider-line">

## The Expressibility of Neural Networks for Regression and Classification Problems
### Written Winter 2026

The following is a summary of notes taken from the Mathematical Approaches to Neural Networks class at Northwestern during my senior year. The report gives details of theorems that showcase how neural networks are capable of modeling regression and classification problems in machine learning through various universal approximation theorems and results on VC dimension.

<div class="button-container">
    <a href="../assets/files/neural_networks_report.pdf">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-file-lines"></i> Report
        </button>
    </a>
</div>

<hr class="divider-line">

## Music Networks Report: Mapping Genre Preferences Onto A Social Network (*Python*)
### Written Winter 2025

<img src="/assets/img/social_music_network.png" alt="Graph of social network colored by music preferences">

During a Music and Algorithms class at Northwestern, I created a report that mapped music genre prefences onto a social network. The report aimed to see how social connections may influence music profiles. I first gathered data from my own friend group on social connections and music tastes, then used a KNN clustering algorithm to categorize music profiles into music genres. The genres were then mapped onto graphs showcasing social connections. I also used other mathematical tools such as Markov Chains to understand how music may "spread" throughout the network.

The complete report and code used can be viewed below.

<div class="button-container">
    <a href="../assets/files/Mapping_Genre_Preferences_Onto_A_Social_Network.pdf">
        <button type="submit" class="custom-button project-button">
            <i class="fa-solid fa-file-lines"></i> Report
        </button>
    </a>
</div>

</div>

<script>
function openTab(evt, tabName) {
  var i, tabcontent, tabs;
  tabcontent = document.getElementsByClassName("tabcontent");
  for (i = 0; i < tabcontent.length; i++) {
    tabcontent[i].style.display = "none";
  }
  tabs = document.getElementsByTagName("button");
  for (i = 0; i < tabs.length; i++) {
    tabs[i].className = tabs[i].className.replace(" active", "");
  }
  document.getElementById(tabName).style.display = "block";
  evt.currentTarget.className += " active";
}
</script>




