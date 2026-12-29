![Timileyin — Python and backend development](assets/profile-header.svg)

## About

I’m a Computer Science student at Covenant University. I also work with data: [AgriLink Analytics](https://github.com/timileyin-swe/agrilink-analytics) validates synthetic delivery records and loads them into PostgreSQL, with a Power BI report planned. I build tools around questions I actually ask: where did my money go this month, and which internship applications have reached the interview stage?

<table>
<tr><th align="left">Focus</th><td>Python backend development and cloud software engineering</td></tr>
<tr><th align="left">Current build</th><td><a href="https://github.com/timileyin-swe/job-application-api">Job Application API</a> · FastAPI, SQLite or PostgreSQL, and automated tests</td></tr>
<tr><th align="left">Learning</th><td>PostgreSQL, then deploying an API with persistent data</td></tr>
<tr><th align="left">Open to</th><td>My first software engineering internship</td></tr>
</table>

## Tech stack

<p align="center"><b>Business intelligence</b></p>
<p align="center"><img src="https://img.shields.io/badge/Microsoft%20Power%20BI-F2C811?style=for-the-badge&amp;labelColor=F2C811" alt="Microsoft Power BI" /></p>

<p align="center"><b>Backend &amp; databases</b></p>
<p align="center"><img src="https://skillicons.dev/icons?i=py,fastapi,sqlite&amp;theme=dark" alt="Python, FastAPI and SQLite" /></p>

<p align="center"><b>Development &amp; automation</b></p>
<p align="center"><img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode&amp;theme=dark" alt="Git, GitHub, GitHub Actions and VS Code" /></p>

## Activity

<p align="center"><a href="https://github.com/timileyin-swe?tab=overview"><img width="510" src="https://streak-stats.demolab.com/?user=timileyin-swe&amp;background=0C1729&amp;hide_border=true&amp;ring=56E6BE&amp;fire=56E6BE&amp;currStreakLabel=91F4D6&amp;sideLabels=A6C5D6&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;dates=A6C5D6&amp;stroke=39526A" alt="Timileyin’s GitHub contributions and streak" /></a></p>

<p align="center"><a href="https://github.com/pulls?q=is%3Apr+author%3Atimileyin-swe+is%3Amerged+sort%3Aupdated-desc">Merged pull requests</a> · <a href="https://github.com/timileyin-swe/job-application-api/actions/workflows/api-tests.yml">API test runs</a> · <a href="https://github.com/timileyin-swe/job-application-api/pull/6">Company filter walkthrough</a></p>

## Selected projects

### [Uptime Monitor](https://github.com/timileyin-swe/uptime-monitor)

A service that checks websites on a schedule and records outages, with a built-in status page. A FastAPI API and a separate background worker share a PostgreSQL database, and GitHub Actions tests the code and the Docker setup. [How it works](https://github.com/timileyin-swe/uptime-monitor#how-it-works) · [Test runs](https://github.com/timileyin-swe/uptime-monitor/actions/workflows/ci.yml)

### [Customer Retention and Revenue (Power BI)](https://github.com/timileyin-swe/customer-retention-power-bi)

A four-page Power BI report on about 1 million real retail sales records. It shows how revenue is growing, how many new customers come back, and which valuable customers are slipping away. The cleaning steps are tested, and one of them removes 22,523 rows that were repeated across two yearly sheets. [Findings](https://github.com/timileyin-swe/customer-retention-power-bi#what-it-found) · [Data model](https://github.com/timileyin-swe/customer-retention-power-bi#data-model)

### [Job Application API](https://github.com/timileyin-swe/job-application-api)

A FastAPI service for recording applications and following them from application to offer. It uses SQLite locally and PostgreSQL when hosted, and GitHub Actions runs the API tests on pull requests.

**Try it locally:** Open `/docs`, add two applications, and move one to `interview`. Then call `GET /reports/status-counts` to see how the totals change. [Setup and examples](https://github.com/timileyin-swe/job-application-api#readme) · [Test runs](https://github.com/timileyin-swe/job-application-api/actions/workflows/api-tests.yml)

### [Python Expense Tracker](https://github.com/timileyin-swe/python-expense-tracker)

A command-line tool for recording expenses, reviewing monthly spending, and exporting records to CSV. It stores amounts as whole kobo so spending totals stay exact.

### [AgriLink Analytics](https://github.com/timileyin-swe/agrilink-analytics)

A Python and PostgreSQL pipeline that checks synthetic tomato and pepper delivery records before loading them. A SQL view calculates spoilage for each delivery; the Power BI report comes next.
