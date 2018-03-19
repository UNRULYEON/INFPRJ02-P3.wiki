#
Team Omega

---

## Index

1. [Subteams](#subteams)
2. [Database](#database)
3. [Datasets](#datasets)
4. [ASP.NET](#aspnet)
5. [Chart.js](#chartjs)
6. [Bootstrap](#chartjs)

## Subteams

| Subteam | Teamleden |
| :--- | :--- |
| o-subteam-1 | Amar & Abdukarim |
| o-subteam-2 | Abdullah & Erik |
| o-subteam-3 | Erwin & Jordy |

## Database

| mysql-s-2vcpu-4gb-ams3-01 | |
| :--- | :--- |
| IP | 159.65.194.90 |

| PHPMyAdmin | |
| :--- | :--- |
| URL | [http://159.65.194.90/phpmyadmin](http://159.65.194.90/phpmyadmin) |
| Username | root |
| Password: | hogeschoolR1 |

| DataGrip | |
| :--- | :--- |
| Driver | MySQL |
| Host | 159.65.194.90 |
| Port | 3306 |
| Database | 159.65.194.90 |
| User | \[VOORNAAM\] |
| Password | hogeschoolR1 |

### Tables

* **knmi**

| Columns | |
| :--- | :--- |
| YYYYMMDD | Date, _**Primary Key**_|
| Gem_Temp | Average temperature of the day in _°C_ |
| Min_Temp| Minimum temperature of the day in _°C_ |
| Duur_Neer | Total duration of precipitation in _minutes?_ |
| Tot_Neer| Total precipitation of the day in _mm?_ |

* **file**

**THIS DATA HAS BEEN RANDOMLY GENERATED**

| Columns | |
| :--- | :--- |
| Datum| Date, _**Primary Key**_|
| Gemiddelde| Total _minutes_ of traffic jam of the average in The Netherlands |

## Datasets

* Files in Nederland

**NDW (XML)**

[http://opendata.ndw.nu/](http://opendata.ndw.nu/)

How to:
[https://www.hackdeoverheid.nl/ontwijk-de-file-met-ndw-data/](https://www.hackdeoverheid.nl/ontwijk-de-file-met-ndw-data/)

[https://demo-geoservices.rijkswaterstaat.nl/applicaties/wegbeheerders/?zoom=3&lat=490301.85622&lon=162887.57837&layers=0TTB](https://demo-geoservices.rijkswaterstaat.nl/applicaties/wegbeheerders/?zoom=3&lat=490301.85622&lon=162887.57837&layers=0TTB)

[https://data.amsterdam.nl/#?dte=catalogus%2Fapi%2F3%2Faction%2Fpackage_show%3Fid%3D5690ebef-094e-4022-b3d0-7eba92208b10&dtfs=T&dsf=groups::verkeer-infrastructuur&mpb=topografie&mpz=11&mpv=52.3731081:4.8932945](https://data.amsterdam.nl/#?dte=catalogus%2Fapi%2F3%2Faction%2Fpackage_show%3Fid%3D5690ebef-094e-4022-b3d0-7eba92208b10&dtfs=T&dsf=groups::verkeer-infrastructuur&mpb=topografie&mpz=11&mpv=52.3731081:4.8932945)

* NS Data 

**NS API (API)**

[https://www.ns.nl/reisinformatie/ns-api](https://www.ns.nl/reisinformatie/ns-api)

* Weer

**KNMI dataset (TXT)**

[http://projects.knmi.nl/klimatologie/daggegevens/selectie.cgi](http://projects.knmi.nl/klimatologie/daggegevens/selectie.cgi)

* Werkloosheid

[https://data.overheid.nl/data/dataset/arbeidsdeelname-en-werkloosheid-per-maand-](https://data.overheid.nl/data/dataset/arbeidsdeelname-en-werkloosheid-per-maand-)

* CBS Statline (CSV/JSON)

Voorbeelden van datavisualisaties, uitlegvideo’s voor gebruik van hun data en raw datasets
CSV/JSON voor eigen implementatie.

[https://opendata.cbs.nl/statline/#/CBS/nl/](https://opendata.cbs.nl/statline/#/CBS/nl/)
[https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS](https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS)

* Maatwerk en Microdata CBS

[https://www.cbs.nl/nl-nl/onze-diensten/maatwerk-en-microdata](https://www.cbs.nl/nl-nl/onze-diensten/maatwerk-en-microdata)


## ASP.NET

Use this tutorial if you're using VS Code: [https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app-xplat/](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app-xplat/)

* You can skip the controller part, we're using the HomeController.
* It's also not unnecessary to add a view, the views for all the subteam have already been added to origin/omega.

We use the package [EF Core](https://docs.microsoft.com/en-us/ef/core/) for the connection to the database. **The package has already been added.** 

* [Here](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro#add-code-to-initialize-the-database-with-test-data) you'll find a tutorial to get started with the EF Core.
* [Here](https://docs.microsoft.com/en-us/ef/core/modeling/) you'll find information about creating models for the EF Core.

## Chart.js

We're using Chart.js to visualize the data. PHP is used to access the database and get data. This is an example gist **for getting the data from the database**: [data.php](https://gist.github.com/UNRULYEON/d9a354ae75af0a254474f1a90b4a9bb5). This code returns the data in **json markup**.

* [Chart.js Docs](http://www.chartjs.org/docs/latest/)
* [How to get data from the database](https://www.dyclassroom.com/chartjs/chartjs-how-to-draw-bar-graph-using-data-from-mysql-table-and-php)

## Bootstrap

ASP.NET uses [Bootstrap](http://getbootstrap.com/docs/4.0/getting-started/introduction/) as their framework. Use the docs as a reference. **Remember, the style should match the whole application!**