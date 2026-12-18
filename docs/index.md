---
layout: default
title: SF 311 Service Requests and Census Tract Income
---

<style>
body {
  padding: 0 5%;
  font-family: Arial, sans-serif;
  font-size: 17px;
  line-height: 1.75;
}

.wrapper {
  width: 100%;
  max-width: 1100px;
  margin: auto;
}

.wrapper > header,
.wrapper > footer {
  display: none;
}

.wrapper > section {
  width: 100%;
  float: none;
  border: none;
  padding: 40px 0;
}

iframe {
  width: 100%;
  border: none;
  border-radius: 8px;
}

img {
  width: 100%;
}

.chart-scroll {
  width: 100%;
  overflow-x: auto;
}

h1, h2, h3 {
  color: #17365d;
}

h2 {
  margin-top: 40px;
}
</style>

# Do 311 requests take longer to close in San Francisco’s lower-income tracts?

**CYPLAN 101 | Group 5 | Fall 2026**

Shangrui Guo | Junhao Luo | Ryan Su

## 1. Introduction

San Francisco's 311 service system allows residents to report non-emergency problems, including street and sidewalk cleaning, graffiti, damaged public property, and parking violations. These services affect the cleanliness, accessibility, and overall quality of the urban environment.

We want to check whether the city (government departments and government contractors) treats lower and higher income census tracts equally when it handles these requests.

Different service requests require different amounts of time and resources. Removing litter from a sidewalk may take several hours, while tree maintenance may require an inspection and scheduling. Differences in the composition of service requests could therefore influence overall closure times across neighborhoods.

Our analysis aims to help San Francisco city departments, urban planners, and community organizations identify differences in municipal service performance and determine which services warrant further investigation.

### Research Question

> **From 2022 to 2025, does the time to close 311 requests handled by San Francisco City departments and contractors differ by census tract income, even when we compare requests of the same type and the same kind of closure?**

- **Area and unit:** City and County of San Francisco, census tracts.
- **Time frame:** January 2022 to December 2025.
- **Our hypothesis:** Lower-income tracts wait longer than higher-income tracts.

Our findings indicate that lower-income census tracts do not consistently experience longer closure times. The direction and magnitude of these differences vary across service categories, locations, and years.

## 2. Data Sources and Cleaning

### 2.1 Data Sources

We obtained data from three primary sources.

| Dataset | Source | Purpose |
|---|---|---|
| 311 Cases | DataSF | Service type, location, responsible agency, opening and closing dates |
| ACS 2020–2024 5-year estimates | IPUMS NHGIS | Median household income (B19013) and total population (B01003) |
| 2024 Census Tract Boundaries | IPUMS NHGIS | Assigning requests to census tracts |

The 311 dataset was downloaded month by month through the DataSF API. We verified that the number of downloaded records matched the API total for each month.

The original dataset contained 4,374,680 requests opened between 2020 and 2025. We restricted our analysis to the four most recent complete calendar years available, leaving 3,113,792 requests opened between 2022 and 2025.

### 2.2 Selection of Service Request Types

We selected 16 service request types involving identifiable geographic locations and actions performed by City departments or City contractors.

| | | |
|---|---|---|
| Abandoned Vehicle | Blocked Street or Sidewalk | Damaged Property |
| Encampments | Graffiti | Illegal Postings |
| Litter Receptacles | Parking Enforcement | Rec and Park |
| Sewer | Sidewalk and Curb | Sign Repair |
| Street Defects | Street and Sidewalk Cleaning | Streetlights |
| Tree Maintenance | | |

We excluded categories such as permit applications, general inquiries, payment status requests, and internal administrative records because their closure times do not represent comparable location-based municipal services.

Requests handled by external organizations such as PG&E, AT&T, and USPS were also excluded because their service procedures fall outside the City's direct responsibility.

### 2.3 Cleaning the 311 Dataset

We standardized service categories to account for the June 2024 category rename, interpreted dates in San Francisco time, and converted placeholder coordinates of (0,0) into missing values.

The following cleaning rules were applied sequentially. Each removed observation was counted under the first rule it violated to avoid double-counting.

| Cleaning Rule | Records Removed | Justification |
|---|---:|---|
| Test records | 546 | Artificial records used for testing |
| Request types outside scope | 300,264 | Outside selected service categories |
| Request subtypes outside scope | 32,354 | Different service procedures |
| Non-City handlers | 87,805 | External service providers |
| Duplicate or routing queues | 87,487 | Cases held or redirected |
| Closed as duplicate | 212,826 | Another request covers the same issue |
| Transferred | 25,723 | Responsibility transferred elsewhere |
| Administrative closure | 74,975 | Closed through administrative procedures |
| Not actionable | 45,879 | Invalid, cancelled or incomplete requests |
| Impossible dates | 5,008 | Invalid opening or closing timestamps |
| Missing coordinates | 130,697 | Cannot be mapped to a tract |
| Outside San Francisco | 22 | Outside the geographic study area |

These exclusions were important because a request marked as closed does not necessarily indicate that a service was performed.

For example, a duplicate request may be closed immediately because another case already exists. Similarly, a transferred request may be closed when another organization assumes responsibility. Including these cases could artificially reduce estimated closure times.

After cleaning, **2,110,206 service requests remained in our dataset.**

### 2.4 Cleaning Census Data

The ACS 2020–2024 5-year estimates contained 244 San Francisco census tracts.

- 10 missing-income codes set to missing, not zero.
- 10 tracts top-coded at $250,001, flagged.
- 29 tracts with CV above 0.30 (CV = MOE ÷ 1.645 ÷ estimate), considered unreliable.
- 3 tracts with zero population.
- 205 tracts have a reliable income.

The coefficient of variation measures the uncertainty of an estimate relative to its value. We excluded unreliable income estimates because they could result in incorrectly classifying census tracts into income groups.

We also required a minimum population of 500 residents to reduce the influence of sparsely populated tracts.

After matching eligible tracts to the geographic boundary dataset, 203 census tracts were included in our income classification.

## 3. Methods

### 3.1 Spatial Join

After performing data cleaning, we converted each request's longitude and latitude into a geographic point using GeoPandas.

We projected both the request points and census tract boundaries to **EPSG:2227 (NAD83 / California zone 3, feet)**. This projected coordinate system covers San Francisco and provides a consistent spatial reference for both datasets.

We then used GeoPandas’ spatial join with the within predicate to identify the census tract containing each request. For unmatched points, we performed an additional intersection check to identify points located directly on tract boundaries.

| Spatial Join Result | Requests |
|---|---:|
| Cleaned requests | 2,110,206 |
| Successfully assigned to census tracts | 2,109,643 |
| Unmatched requests | 563 |
| Requests with an eligible income group | 1,754,417 |

We preserved unmatched observations in the cleaned dataset and excluded them from tract-level summaries. Unlike the nearest-tract assignment proposed initially, this approach avoids assigning uncertain locations to potentially incorrect tracts.

### 3.2 Income Classification

We used each tract’s median household income from the ACS 2020–2024 5-year estimates.

We ranked the 203 eligible census tracts by income and divided them into four approximately equal groups using quantile classification.

| Income Group | Median Household Income | Tracts | Requests |
|---|---:|---:|---:|
| Q1 — Lowest | $18,217–$113,920 | 51 | 430,195 |
| Q2 | $115,125–$156,156 | 51 | 522,978 |
| Q3 | $156,713–$189,875 | 50 | 445,818 |
| Q4 — Highest | $190,625–$250,000+ | 51 | 355,426 |

Quantile classification allows comparisons between groups containing approximately the same number of census tracts despite the uneven distribution of household income across San Francisco.

We gave each request the income group of the tract it falls in, using the census tract ID (GEOID) from the spatial join.

### 3.3 Measuring Closure Time

For each request, we calculated the time between its opening and closing timestamps.

> **Time to Close = Closed Date − Opened Date**

We used the median because a few requests stay open for months and pull the average up.

Of the 2,110,206 cleaned requests, 62,888 (3.0%) remained open at the time of download. We retained these requests when calculating service volume and the percentage of open cases but excluded them from median closure time calculations because their final durations were unknown.

Requests closed in a later calendar year were assigned to the year in which they were originally opened.

### 3.4 Comparing Similar Service Requests

The meaning of a closed request varies across service categories. We classified requests into four closure kinds.

| Closure Kind | Meaning | Example |
|---|---|---|
| Work done | Cleaning, repair or removal performed | Street Cleaning |
| Officer visit | An officer or outreach team visits the location | Parking Enforcement |
| Owner notified | The City inspects or notifies the property owner | Private-property graffiti |
| Inspected and scheduled | The issue is scheduled for future work | Tree Maintenance |

For example, graffiti on public property may be removed by a City department, while graffiti on private property may result in the property owner receiving a notice. Combining these cases would compare two different administrative processes.

Separating the 16 request types by closure kind produced 20 distinct comparison groups.

We required at least 30 closed requests for each income-group median and 10 closed requests for each individual tract median to reduce the influence of small samples.

## 4. Results and Analysis

### 4.1 Geographic Distribution of 311 Service Requests

We first examined where service requests were concentrated across San Francisco and how these locations corresponded with census tract income.

Plotting more than two million individual requests would create substantial overplotting. We therefore aggregated requests into 150-meter grid cells using EPSG:26910 (UTM Zone 10N), which allows distances to be measured in meters.

**Figure 1. Where the requests were filed, by request type and tract income**

<iframe
  src="charts/fig1_requests_income_map.html"
  height="750"
  loading="lazy"
  title="Figure 1 — Geographic distribution of 311 requests">
</iframe>

*Figure 1. Census tract colors represent median household income quartiles, while darker grid cells represent higher concentrations of service requests. Sources include DataSF, ACS 2020–2024 and Esri.*

[Open interactive map in a separate page](charts/fig1_requests_income_map.html)

The map shows a concentration of service requests in the northeastern and eastern portions of San Francisco, particularly around Downtown, the Tenderloin, South of Market, and the Mission District.

The map includes 2,078,162 requests. Individual encampment outreach visits were excluded from the grid to protect privacy.

In the default view, only grid cells containing more than 300 requests are displayed. This allows areas with high concentrations of requests to remain visible without obscuring the underlying income classification.

Higher concentrations of requests may reflect population density, commercial activity, pedestrian traffic, or differences in reporting behavior.

### 4.2 Changes in Median Closure Time Over Time

We used an interactive line chart to examine whether differences in closure times between income groups remained consistent throughout the study period.

The dropdown menu allows users to compare each service category separately.

**Figure 2. Median time to close by year and request type**

<div class="chart-scroll">
  <div id="fig2" style="min-width:900px;height:580px;">
    Loading interactive chart...
  </div>
</div>

*Figure 2. Median closure time of closed service requests by income quartile and opening year, 2022–2025. Sources include DataSF and ACS 2020–2024.*

For Street and Sidewalk Cleaning, median closure times declined across all four income groups between 2022 and 2025.

| Year | Q1 | Q2 | Q3 | Q4 |
|---|---:|---:|---:|---:|
| 2022 | 20.9 hrs | 21.3 hrs | 21.1 hrs | 21.9 hrs |
| 2023 | 18.6 hrs | 15.9 hrs | 15.9 hrs | 17.0 hrs |
| 2024 | 5.2 hrs | 4.3 hrs | 3.3 hrs | 3.9 hrs |
| 2025 | 6.7 hrs | 4.6 hrs | 4.6 hrs | 5.5 hrs |

In 2022, requests in Q1 were closed approximately one hour faster than those in Q4. By 2025, this relationship had reversed, with Q1 experiencing a median closure time approximately 1.2 hours longer than Q4.

The most noticeable change occurred between 2023 and 2024, when closure times declined substantially across all four income groups.

The simultaneous decline suggests that citywide operational or administrative changes may have influenced closure times. Further investigation into service procedures and recordkeeping would be necessary to explain this pattern.

### 4.3 Distribution of Service Request Types

We examined the composition of service requests to determine whether certain categories disproportionately influenced our overall results.

A ranked horizontal bar chart was selected because it allows direct comparisons between service frequencies while accommodating long category names.

**Figure 3. Share of requests by request type**

![Figure 3 — Distribution of 311 service requests](charts/fig3_requests_by_type.png)

*Figure 3. Number and percentage of the 2,110,206 cleaned service requests by request type and closure kind. Source is DataSF 311 Cases, 2022–2025.*

Street and Sidewalk Cleaning accounted for 1,147,283 requests (54.4%), followed by Parking Enforcement with 386,456 requests (18.3%). Together, these two categories represented approximately 73% of all cleaned requests.

The composition of requests also differed between income groups. Street and Sidewalk Cleaning represented approximately 61.6% of requests in Q1 compared with 43.2% in Q4.

Combining all service categories could therefore make lower-income tracts appear to experience shorter closure times simply because they contain a larger proportion of faster services.

This finding supports our decision to compare requests within the same service type and closure kind.

### 4.4 Spatial Variation in Median Closure Times

We used a proportional symbol map to examine whether differences in closure times followed a consistent geographic pattern across census tracts.

Census tract colors indicate income quartiles, while bubble sizes represent each tract's median closure time.

**Figure 4. Median time to close in each tract**

<iframe
  src="charts/fig4_median_time_bubble_map.html"
  height="800"
  loading="lazy"
  title="Figure 4 — Median closure time by census tract">
</iframe>

*Figure 4. Larger bubbles represent longer median closure times. Only tracts with at least 10 closed requests in the selected group are displayed. Sources include DataSF, ACS 2020–2024 and Esri.*

[Open interactive map in a separate page](charts/fig4_median_time_bubble_map.html)

For Street and Sidewalk Cleaning, the median closure times across the four income groups were as follows.

| Income Group | Median Closure Time |
|---|---:|
| Q1 — Lowest | 13.0 hours |
| Q2 | 11.8 hours |
| Q3 | 10.7 hours |
| Q4 — Highest | 11.8 hours |

Although Q1 experienced the longest median closure time, closure times did not consistently decrease as income increased. Q3 recorded the shortest median closure time.

We also observed considerable variation within individual income groups. For street cleaning, tract-level median closure times ranged from approximately 3.6 to 23.1 hours in Q1 and 4.5 to 21.3 hours in Q4.

The considerable overlap between these ranges suggests that census tract income alone cannot explain geographic differences in closure times. Other factors, such as service demand, accessibility, staffing, and the location of maintenance facilities, may contribute to these differences.

### 4.5 Comparing the Lowest- and Highest-Income Census Tracts

To directly address our research question, we compared median closure times between Q1 and Q4 across all 20 service and closure groups.

We used a diverging horizontal bar chart to display both the direction and magnitude of closure time differences.

**Figure 5. Q1 vs. Q4 differences in median time to close**

<div class="chart-scroll">
  <div id="fig5" style="min-width:950px;height:760px;">
    Loading interactive chart...
  </div>
</div>

*Figure 5. Orange bars indicate longer closure times in Q1, while blue bars indicate longer closure times in Q4. Gray bars indicate differences below 10%. The percentage difference is calculated relative to the shorter median. Sources include DataSF and ACS 2020–2024.*

Across the 20 comparison groups, we observed the following results.

<div class="stats">
  <div class="stat" style="border-top-color:#e08a3c;">
    <strong style="color:#b4621f;">4</strong>
    Groups where Q1 waits at least 10% longer
  </div>
  <div class="stat" style="border-top-color:#1f4e79;">
    <strong>7</strong>
    Groups where Q4 waits at least 10% longer
  </div>
  <div class="stat" style="border-top-color:#888888;">
    <strong style="color:#666666;">9</strong>
    Groups within 10% of each other
  </div>
</div>

We used 10% as a descriptive threshold to distinguish smaller differences from larger ones. This threshold does not establish statistical significance.

Tree Maintenance showed the largest relative difference, with a median closure time of 25.1 days in Q1 compared with 12.0 days in Q4.

However, approximately 40.5% of tree maintenance requests in Q1 and 42.4% in Q4 remained open at the time of download. Consequently, these medians may underestimate the eventual time required to close requests.

The opposite pattern appeared in graffiti cases involving owner notification. These requests recorded a median closure time of 7.1 days in Q1 compared with 14.1 days in Q4.

Our initial hypothesis was supported for some service categories but was inconsistent across the full range of municipal services.

## 5. Dark Data and Limitations

Following David Hand's discussion of *Dark Data*, we identified several forms of missing or unobserved information that may influence our findings.

### 5.1 Data We Know Are Missing — DD Type 1

A total of 130,697 requests were removed because they lacked valid geographic coordinates.

Missing locations were unevenly distributed across years. For example, 57,111 requests were excluded for missing coordinates in 2023, compared with 5,211 requests in 2025.

If missing coordinates are concentrated among certain neighborhoods or submission channels, these communities may be underrepresented in our spatial analysis.

Additionally, 355,226 cleaned requests were located in census tracts without an eligible income classification. These observations were retained for citywide service counts but excluded from income comparisons.

### 5.2 Choosing Just Some Cases — DD Type 3

Our closure time calculations include only requests that were closed at the time of download.

Requests that take longer to resolve are more likely to remain open, potentially causing median closure times to underestimate actual waiting periods.

To address this limitation, we retained open requests in our dataset and reported their proportions alongside closure time estimates.

Future research could use survival analysis to incorporate incomplete waiting times.

### 5.3 Self-Selection — DD Type 4

The 311 dataset includes problems that individuals choose to report.

Residents may differ in their awareness of municipal services, access to technology, language proficiency, and willingness to contact government agencies.

Neighborhoods with fewer recorded requests may still experience substantial unmet service needs. Our analysis cannot establish the complete distribution of urban maintenance needs.

### 5.4 Missing What Matters — DD Type 5

The dataset records when a request is opened and officially closed. However, it does not consistently record when a worker first arrives or when the underlying problem is physically resolved.

For instance, a tree maintenance request may be closed after an inspection and scheduling decision while the actual maintenance occurs later.

We therefore interpret our findings as differences in administrative closure time.

### 5.5 Spatial and Analytical Limitations

Our analysis is affected by the **Modifiable Areal Unit Problem (MAUP)**. Using census block groups, neighborhoods, or different geographic boundaries could change the observed relationship between income and closure time.

The **ecological fallacy** is another limitation. Median household income describes the socioeconomic characteristics of a census tract and cannot establish the individual income of a person submitting a request.

Finally, our analysis is descriptive. Although comparing similar request types improves comparability, we cannot establish a causal relationship between neighborhood income and municipal service performance.

## 6. Conclusion and Future Research

> **Lower-income census tracts do not consistently experience longer 311 closure times across San Francisco.**

Our initial hypothesis was that lower-income census tracts would experience longer closure times than higher-income census tracts.

Across the 20 service and closure groups, four experienced closure times at least 10% longer in lower-income tracts, while seven experienced closure times at least 10% longer in higher-income tracts. The remaining nine groups recorded differences below 10%.

We also found that the longest median closure times occurred across all four income quartiles, depending on the service category.

These findings suggest that evaluating municipal service equity requires examining individual services, geographic conditions, and changes over time. A single citywide closure time measure can conceal important differences in service delivery.

We recommend that San Francisco city departments investigate service-specific disparities, particularly in tree maintenance, street defects, and street cleaning. Departments could also monitor unresolved requests alongside median closure times to identify potential backlogs.

Future research could incorporate staffing levels, geographic proximity to service facilities, request urgency, and neighborhood-level characteristics. Applying survival analysis and comparing census tracts within similar geographic areas could further clarify the relationship between income, location, and service closure times.


<script src="https://cdn.plot.ly/plotly-4.1.1.min.js"></script>

<script>
async function loadFigure2() {
  const el = document.getElementById("fig2");

  try {
    const response = await fetch("charts/fig2.json");

    if (!response.ok) throw new Error("Missing figure data");

    const fig = await response.json();

    el.innerHTML = "";

    await Plotly.newPlot(
      el,
      fig.data,
      Object.assign({}, fig.layout, {
        height: 560,
        autosize: true,
        width: undefined
      }),
      {
        responsive: true,
        displaylogo: false
      }
    );

  } catch (error) {
    el.innerHTML =
      '<a href="charts/#year">Open Figure 2 here</a>';
  }
}

async function loadFigure5() {
  const el = document.getElementById("fig5");

  try {
    const response = await fetch("charts/index.html");

    if (!response.ok) throw new Error("Missing chart page");

    const html = await response.text();

    const match = html.match(
      /const\s+GAP\s*=\s*(\[[\s\S]*?\])\s*;/
    );

    if (!match) throw new Error("Chart data unavailable");

    const rows = JSON.parse(match[1]);

    const data = rows.map(r => ({
      ...r,
      gap: r.q1 >= r.q4
        ? (r.q1 / r.q4 - 1) * 100
        : -(r.q4 / r.q1 - 1) * 100,
      open: Math.max(r.o1, r.o4) >= 20
    })).sort((a,b) => a.gap - b.gap);

    const labels = data.map(r =>
      r.type + " — " + r.kind + (r.open ? " *" : "")
    );

    const colors = data.map(r =>
      Math.abs(r.gap) < 10
        ? "#a7a7ad"
        : r.gap > 0
          ? "#e08a3c"
          : "#1f4e79"
    );

    function formatTime(d) {
      if (d < 2/24) return (d * 1440).toFixed(0) + " min";
      if (d < 2) return (d * 24).toFixed(1) + " hours";
      return d.toFixed(1) + " days";
    }

    const bars = {
      type: "bar",
      orientation: "h",
      x: data.map(r => r.gap),
      y: labels,

      marker: {
        color: colors,
        opacity: data.map(r => r.open ? 0.55 : 1)
      },

      text: data.map(r =>
        Math.abs(r.gap).toFixed(1) + "%"
      ),

      textposition: "outside",
      cliponaxis: false,

      hovertemplate: data.map(r =>
        "<b>" + r.type + "</b><br>" +
        r.kind + "<br>" +
        "Q1 median: " + formatTime(r.q1) + "<br>" +
        "Q4 median: " + formatTime(r.q4) + "<br>" +
        "Q1 still open: " + r.o1 + "%<br>" +
        "Q4 still open: " + r.o4 + "%<br>" +
        "Q1 closed: " + r.n1.toLocaleString() + "<br>" +
        "Q4 closed: " + r.n4.toLocaleString() +
        "<extra></extra>"
      )
    };

    const layout = {
      height: 750,

      margin: {
        l: 320,
        r: 50,
        t: 70,
        b: 90
      },

      font: {
        family: "Arial",
        size: 13
      },

      paper_bgcolor: "#ffffff",
      plot_bgcolor: "#ffffff",
      showlegend: false,

      xaxis: {
        range: [-140,140],
        tickvals: [-100,-50,0,50,100],
        ticktext: ["100%","50%","0%","50%","100%"],
        title: {
          text: "Difference relative to the shorter median (%)"
        },
        gridcolor: "#eaeaea",
        zeroline: true,
        zerolinecolor: "#444444",
        fixedrange: true
      },

      yaxis: {
        fixedrange: true,
        automargin: true
      },

      shapes: [{
        type: "rect",
        xref: "x",
        yref: "paper",
        x0: -10,
        x1: 10,
        y0: 0,
        y1: 1,
        fillcolor: "#eeeeee",
        line: {width: 0},
        layer: "below"
      }],

      annotations: [
        {
          x: 0.2,
          y: 1.07,
          xref: "paper",
          yref: "paper",
          text: "<b>← Q4 waits longer</b>",
          font: {
            color: "#1f4e79",
            size: 15
          },
          showarrow: false
        },
        {
          x: 0.8,
          y: 1.07,
          xref: "paper",
          yref: "paper",
          text: "<b>Q1 waits longer →</b>",
          font: {
            color: "#b4621f",
            size: 15
          },
          showarrow: false
        },
        {
          x: 0.5,
          y: -0.13,
          xref: "paper",
          yref: "paper",
          text: "* At least 20% of requests still open in Q1 or Q4",
          font: {
            size: 12,
            color: "#666666"
          },
          showarrow: false
        }
      ]
    };

    el.innerHTML = "";

    await Plotly.newPlot(el, [bars], layout, {
      responsive: true,
      displaylogo: false
    });

  } catch (error) {
    el.innerHTML =
      '<a href="charts/#gap">Open Figure 5 here</a>';
  }
}

loadFigure2();
loadFigure5();
</script>
